> **Status: proposal, not implemented upstream.** OpenTelemetry (OTel) metrics exist only as a prototype on `feature/otel` branches in contributor forks of [trapperkeeper-metrics](https://github.com/corporate-gadfly/trapperkeeper-metrics/tree/feature/otel), [trapperkeeper-comidi-metrics](https://github.com/corporate-gadfly/trapperkeeper-comidi-metrics/tree/feature/otel) and [openvox-server](https://github.com/corporate-gadfly/openvox-server/tree/feature/otel). There is no tracing anywhere yet. OpenVox 10 tracking issue: [planning#87](https://github.com/OpenVoxProject/planning/issues/87). See also [[Metrics and tracing overhaul]] and [[OpenVox Server Metrics Dependency Architecture]].
>
> The code samples below are **illustrative sketches**: they show the shape of the OTel Java API calls from Clojure, but they have not been compiled or run against openvox-server.

## Current setup

**Upstream (`main`, released):**

- **Logging:** SLF4J 2.0 → Logback 1.6, with `logstash-logback-encoder` 8.1 bundled so logs can be written as JSON.
- **Metrics:** Dropwizard Metrics 3.2.6 through `trapperkeeper-metrics` 2.3.3 and `trapperkeeper-comidi-metrics` 1.1.1, exposed on `/metrics/v1` (MBeans) and `/metrics/v2` (Jolokia), plus an optional Graphite reporter.
- **Tracing:** none.
- **Infrastructure:** Trapperkeeper, Ring, Jetty 12, Comidi routes. Catalog compilation runs in Ruby inside a pool of JRuby instances.

**Prototype (`feature/otel` fork branches):**

- OTel API, SDK and OTLP exporter 1.64.0 in `trapperkeeper-metrics` (`otel_core.clj`).
- `wrap-with-otel-metrics` in `trapperkeeper-comidi-metrics`, recording an `http_server_request_duration` histogram per Comidi route.
- A `/metrics/v3` endpoint serving those metrics in Prometheus text format.

That prototype would be the foundation for adding OTel **traces** and bridging **SLF4J logs** into OTel.

### Versions

OTel Java ships two version lines. Don't mix them up:

| Artifacts | Version line | Current release (2026-12) |
| --- | --- | --- |
| Core: `io.opentelemetry/opentelemetry-api`, `-sdk`, `-exporter-otlp` | 1.x | 1.68.0 (prototype pins 1.64.0) |
| Instrumentation: `io.opentelemetry.javaagent/opentelemetry-javaagent` | 2.x | 2.34.0 |
| Library instrumentation: `io.opentelemetry.instrumentation/opentelemetry-logback-appender-1.0`, `opentelemetry-logback-mdc-1.0`, `opentelemetry-runtime-telemetry` | 2.x, `-alpha` | 2.34.0-alpha |

`opentelemetry-runtime-metrics` was renamed to `opentelemetry-runtime-telemetry` (JVM memory, GC, thread and CPU metrics).

---

## 1. Tracing options

### Option A: Manual instrumentation

Create spans explicitly around the operations that matter. A small helper keeps the boilerplate in one place:

```clojure
(ns puppetlabs.services.tracing          ; hypothetical namespace
  (:import (io.opentelemetry.api.trace StatusCode Tracer)))

(defn call-with-span
  "Runs f inside a new span that is a child of the current span (if any)."
  [^Tracer tracer span-name attributes f]
  (let [span (.startSpan (.spanBuilder tracer span-name))]
    (doseq [[k v] attributes]
      (.setAttribute span ^String k ^String v))
    (with-open [_scope (.makeCurrent span)]   ; children started inside f use this span as parent
      (try
        (f)
        (catch Throwable t
          (.recordException span t)
          (.setStatus span StatusCode/ERROR)
          (throw t))
        (finally
          (.end span))))))
```

Used around the expensive parts of a catalog request:

```clojure
(call-with-span tracer "jruby.borrow" {} #(borrow-jruby-instance ...))
(call-with-span tracer "catalog.compile" {"openvox.environment" env} #(compile-catalog ...))
```

Notes:

- Get the tracer from the `OpenTelemetry` instance (`(.getTracer otel "openvox-server")`). When the Java agent is used (Option B), get it from `(io.opentelemetry.api.GlobalOpenTelemetry/getTracer "openvox-server")`. `trapperkeeper-metrics` would need to expose the `OpenTelemetry` instance or a tracer. The prototype only exposes the meter provider.
- Don't put the certname on spans (see [section 4](#4-cardinality-safe-attributes)). Log it.
- The compiler itself runs in Ruby. Clojure spans can only wrap the whole JRuby call. Spans *inside* compilation (per class, per function, per terminus call) would need Ruby code calling the OTel Java API through JRuby interop.

**Pros:**

- Full control over what is traced and which attributes are recorded.
- Sensitive data can be kept out of spans.
- Little overhead.

**Cons:**

- Manual work for each operation.
- Boilerplate code.

### Option B: Automatic instrumentation with the Java agent

Attach the OTel Java agent when the JVM starts (for example through `JAVA_ARGS` in `/etc/default/openvox-server` or `/etc/sysconfig/openvox-server`):

```bash
-javaagent:/path/to/opentelemetry-javaagent.jar
-Dotel.service.name=openvox-server
-Dotel.exporter.otlp.endpoint=http://localhost:4317
-Dotel.resource.attributes=deployment.environment.name=production
```

The agent is a JAR attached at startup, not a library dependency in `project.clj`. Relevant built-in instrumentations:

- **Jetty / Servlet:** a server span for every incoming HTTP request, with W3C trace-context extraction.
- **Apache HttpAsyncClient:** client spans for outbound calls made through `clj-http-client`, which is built on it. Whether this also covers the server's Ruby `Puppet::Server::HttpClient` (used by the PuppetDB termini) needs testing; see [section 7](#7-context-propagation-w3c-trace-context).
- **JDBC:** query spans. This matters for OpenVoxDB, not for openvox-server.
- **Logback MDC:** adds `trace_id` and `span_id` to the MDC automatically.

There is **no JRuby instrumentation**, so Ruby-level work (compilation, functions, termini) shows up only as time inside the enclosing HTTP span.

**Pros:**

- No code changes.
- Context propagation through supported libraries works automatically.

**Cons:**

- Less control over what is captured.
- Startup and runtime overhead.
- Another JAR that has to be shipped or installed.
- Agent behavior can change between releases.

### Option C: Hybrid (recommended)

- Use the **agent** for HTTP server and client spans and MDC injection.
- Add **manual spans** for high-value operations (JRuby borrow, catalog compilation) through the agent's `GlobalOpenTelemetry`.
- Bridge **SLF4J logs** for correlation (section 2).

---

## 2. Logging options

### Option A: JSON logs on stdout or file, with trace IDs (recommended)

openvox-server already bundles the Logstash encoder. It includes MDC entries in every JSON log event, so once `trace_id` and `span_id` are in the MDC (from the agent's Logback MDC instrumentation, or from the middleware in step 3), every log line can be correlated with its trace.

```xml
<!-- logback.xml -->
<appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
  <encoder class="net.logstash.logback.encoder.LogstashEncoder">
    <includeMdcKeyName>trace_id</includeMdcKeyName>
    <includeMdcKeyName>span_id</includeMdcKeyName>
    <includeMdcKeyName>certname</includeMdcKeyName>
  </encoder>
</appender>
```

To get structured fields such as the certname into log events, put them in the MDC. Passing a map to `clojure.tools.logging/info` only logs the map's string form inside the message:

```clojure
(import '(org.slf4j MDC))

(with-open [_ (MDC/putCloseable "certname" certname)]
  (log/info "Processing catalog request"))
```

A log shipper (Grafana Alloy, Fluent Bit, the OTel Collector's `filelog` receiver) then sends the JSON to the backend.

### Option B: Export logs over OTLP

Add the Logback appender (`io.opentelemetry.instrumentation/opentelemetry-logback-appender-1.0`, version `2.34.0-alpha` or later) and configure it:

```xml
<appender name="OTEL"
          class="io.opentelemetry.instrumentation.logback.appender.v1_0.OpenTelemetryAppender">
  <captureMdcAttributes>*</captureMdcAttributes>
</appender>

<root level="INFO">
  <appender-ref ref="JSON" />
  <appender-ref ref="OTEL" />
</root>
```

The appender does nothing until it is connected to an SDK that has a log exporter. Without the Java agent, that means building an `SdkLoggerProvider` with an `OtlpGrpcLogRecordExporter`, then calling `(OpenTelemetryAppender/install otel)` at startup. The Java agent does this for you. The OTLP log record carries the trace and span IDs directly.

Option A is simpler and fits existing log pipelines. Option B makes sense when an OTel Collector is already the single entry point for telemetry.

---

## 3. Recommended stack

### Metrics + logs + traces

```
┌──────────────────────────────────────────────────┐
│               openvox-server (JVM)               │
│                                                  │
│  • Metrics: OTel meter provider → /metrics/v3    │
│  • Traces:  Java agent + manual spans → OTLP     │
│  • Logs:    Logback → JSON (trace_id, span_id)   │
└──────────────────────────────────────────────────┘
      │ scrape            │ OTLP              │ files/stdout
      v                   v                   v
┌────────────┐   ┌─────────────────┐   ┌──────────────────┐
│ Prometheus │   │ OTel Collector  │   │ Alloy / shipper  │
└────────────┘   │  → Jaeger/Tempo │   │  → Loki          │
      │          └─────────────────┘   └──────────────────┘
      └──────────────────┬───────────────────────┘
                         v
                ┌─────────────────┐
                │ Grafana (query, │
                │ correlate)      │
                └─────────────────┘
```

### Implementation steps (without the Java agent)

These steps cover a pure-SDK setup. With the agent (Option B or C), steps 1 to 3 shrink to "attach the agent", and the agent provides the `OpenTelemetry` instance through `GlobalOpenTelemetry`.

#### Step 1: Add dependencies to `trapperkeeper-metrics`

```clojure
;; :managed-dependencies (the prototype already has api, sdk and exporter-otlp)
[io.opentelemetry/opentelemetry-api "1.68.0"]
[io.opentelemetry/opentelemetry-sdk "1.68.0"]
[io.opentelemetry/opentelemetry-exporter-otlp "1.68.0"]
[io.opentelemetry.instrumentation/opentelemetry-runtime-telemetry "2.34.0-alpha"]  ; optional: JVM metrics
```

#### Step 2: Build a tracer provider next to the meter provider

```clojure
(ns puppetlabs.trapperkeeper.services.metrics.otel-tracing   ; hypothetical
  (:import (io.opentelemetry.api.common Attributes)
           (io.opentelemetry.api.trace.propagation W3CTraceContextPropagator)
           (io.opentelemetry.context.propagation ContextPropagators)
           (io.opentelemetry.exporter.otlp.trace OtlpGrpcSpanExporter)
           (io.opentelemetry.sdk OpenTelemetrySdk)
           (io.opentelemetry.sdk.resources Resource)
           (io.opentelemetry.sdk.trace SdkTracerProvider)
           (io.opentelemetry.sdk.trace.export BatchSpanProcessor)
           (io.opentelemetry.sdk.trace.samplers Sampler)))

(defn build-resource [server-id]
  (.merge (Resource/getDefault)
          (Resource/create (-> (Attributes/builder)
                               (.put "service.name" "openvox-server")
                               (.put "service.instance.id" server-id)
                               (.build)))))

(defn build-tracer-provider [{:keys [endpoint sample-ratio]} resource]
  (let [exporter (-> (OtlpGrpcSpanExporter/builder)
                     (.setEndpoint endpoint)
                     (.build))]
    (-> (SdkTracerProvider/builder)
        (.setResource resource)
        (.setSampler (Sampler/parentBased (Sampler/traceIdRatioBased (double sample-ratio))))
        (.addSpanProcessor (.build (BatchSpanProcessor/builder exporter)))
        (.build))))

(defn build-open-telemetry [tracer-provider meter-provider]
  (-> (OpenTelemetrySdk/builder)
      (.setTracerProvider tracer-provider)
      (.setMeterProvider meter-provider)
      (.setPropagators (ContextPropagators/create (W3CTraceContextPropagator/getInstance)))
      (.build)))
```

Call `(.close tracer-provider)` in the service's `stop` so buffered spans are flushed.

The endpoint and sample ratio come from the metrics service's config section. Sample a fraction of requests: at thousands of agent runs per hour, tracing every request costs more than it tells you.

#### Step 3: Server-span middleware with context propagation

This is only needed without the Java agent, which creates server spans and fills the MDC by itself.

```clojure
(ns puppetlabs.services.tracing.ring          ; hypothetical
  (:require [clojure.string :as str])
  (:import (io.opentelemetry.api OpenTelemetry)
           (io.opentelemetry.api.trace SpanKind StatusCode)
           (io.opentelemetry.context Context)
           (io.opentelemetry.context.propagation TextMapGetter)
           (org.slf4j MDC)))

(def ^:private ring-headers
  ;; Ring lower-cases header names
  (reify TextMapGetter
    (keys [_ request] (clojure.core/keys (:headers request)))
    (get [_ request k] (clojure.core/get (:headers request) (str/lower-case k)))))

(defn wrap-otel-tracing
  [handler ^OpenTelemetry otel]
  (let [tracer     (.getTracer otel "openvox-server")
        propagator (.getTextMapPropagator (.getPropagators otel))]
    (fn [request]
      (let [parent (.extract propagator (Context/current) request ring-headers)
            route  (get-in request [:route-info :route-id] "unknown")
            span   (-> (.spanBuilder tracer (str (str/upper-case (name (:request-method request))) " " route))
                       (.setParent parent)
                       (.setSpanKind SpanKind/SERVER)
                       (.startSpan))
            ctx    (.getSpanContext span)]
        (.setAttribute span "http.route" ^String route)
        (with-open [_scope (.makeCurrent span)
                    _tid   (MDC/putCloseable "trace_id" (.getTraceId ctx))
                    _sid   (MDC/putCloseable "span_id" (.getSpanId ctx))]
          (try
            (let [response (handler request)
                  status   (long (get response :status 200))]
              (.setAttribute span "http.response.status_code" status)
              (when (>= status 500)
                (.setStatus span StatusCode/ERROR))
              response)
            (catch Throwable t
              (.recordException span t)
              (.setStatus span StatusCode/ERROR)
              (throw t))
            (finally
              (.end span))))))))
```

This middleware has to run **inside** Comidi's `wrap-with-route-metadata`, so that `:route-info` is already on the request. It assumes synchronous handlers, because the MDC is thread-local.

#### Step 4: Run a backend

**Local development** (Jaeger, Prometheus, Loki, Grafana). Pin image versions in real use:

```yaml
# compose.yaml
services:
  jaeger:
    image: jaegertracing/jaeger:latest
    ports:
      - "16686:16686"  # UI
      - "4317:4317"    # OTLP gRPC
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"
  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"
  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
```

openvox-server serves its metrics endpoints over HTTPS on port 8140, protected by `auth.conf`. Prometheus therefore needs a client certificate, or an `auth.conf` rule that allows the scraper, before it can scrape `/metrics/v3`. Logs reach Loki through a shipper such as Grafana Alloy, which is not shown here.

**Production:** send OTLP to an [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) and let it handle sampling, batching, and forwarding to the backend (Tempo, Jaeger, Elastic, or a commercial vendor). Vendor OTLP endpoints and authentication differ, so use each vendor's documentation rather than hard-coding one into openvox-server.

#### Step 5: Correlate in Grafana

**Trace → logs** (LogQL, assuming JSON logs labeled `service_name="openvox-server"`):

```
{service_name="openvox-server"} | json | trace_id="<trace id>"
```

Grafana's Tempo and Jaeger data sources can turn this into a one-click link with "trace to logs".

**Average catalog request latency** (PromQL; use the same label filter in the numerator and the denominator):

```
sum(rate(http_server_request_duration_sum{http_route="puppet-v3-catalog-/*/"}[5m]))
/
sum(rate(http_server_request_duration_count{http_route="puppet-v3-catalog-/*/"}[5m]))
```

Metric names follow the prototype's `/metrics/v3` output. The OTel Prometheus exporter may add a unit suffix (`_seconds`), depending on how the histogram's unit is declared. Check the real output before you build dashboards.

**Metrics → traces:** enable exemplars on the latency histogram, so a slow bucket in Grafana links straight to an example trace. Otherwise, alert on latency and search Jaeger or Tempo for that route and time window.

---

## 4. Cardinality-safe attributes

Span and metric attributes should take a bounded set of values. Use the current [HTTP semantic convention](https://opentelemetry.io/docs/specs/semconv/http/http-spans/) names:

```clojure
;; OK: low cardinality
(.setAttribute span "http.request.method" "POST")            ; a handful of values
(.setAttribute span "http.response.status_code" (long 200))  ; a few dozen values
(.setAttribute span "http.route" "puppet-v3-catalog-/*/")    ; ~50 Comidi routes

;; Careful: environment count is bounded only if environments are.
;; r10k/g10k deployments with one environment per Git branch can have hundreds.
(.setAttribute span "openvox.environment" "production")

;; NOT OK: unbounded. One value per node.
;; (.setAttribute span "openvox.certname" "node.example.com")
```

Put certnames in **logs** (through the MDC, section 2), where the `trace_id` links them back to the trace.

Strictly speaking, trace backends cope with high-cardinality span attributes much better than metric backends do. The real risk is metrics generated from spans (span-metrics connectors, exemplar labels). Keeping the certname off spans by default is the safe choice, and it also keeps node names out of a system that may be shared more widely than the logs.

---

## 5. Implementation checklist

- [ ] Agree on the target stack in [planning#87](https://github.com/OpenVoxProject/planning/issues/87): OTel only, or OTel alongside Dropwizard during a transition.
- [ ] Upstream the `feature/otel` metrics prototype (trapperkeeper-metrics, trapperkeeper-comidi-metrics, openvox-server) as PRs.
- [ ] Decide between agent, SDK-only, and hybrid (section 1). Decide how the agent JAR would be shipped (in the package, or user-supplied).
- [ ] Add a tracer provider and propagators next to the meter provider, configurable endpoint and sample ratio, flushed on shutdown.
- [ ] Add server spans with context extraction (agent, or the step 3 middleware).
- [ ] Add manual spans for JRuby borrow and catalog compilation.
- [ ] Put `trace_id` and `span_id` (and `certname`) in the MDC, and include them in the JSON Logback config.
- [ ] Propagate `traceparent` on calls to OpenVoxDB, and extract it there (section 7).
- [ ] Document the `auth.conf` and TLS setup for scraping `/metrics/v3`.
- [ ] Test end to end: request → trace → logs → metrics.
- [ ] Apply the same work to OpenVoxDB.

---

## 6. Architecture decision

| Scenario | Recommendation |
|----------|---|
| **Node-level troubleshooting** | Logs, with the certname in the MDC. Not span attributes. |
| **Request flow visualization** | Server spans plus manual spans for key operations (JRuby borrow, compilation). |
| **Performance baseline** | Metrics: aggregated, low cardinality, from `/metrics/v3`. |
| **Debugging a specific client** | Find the request in the logs by certname, then follow its `trace_id` to the trace. |
| **Cost control** | Sample traces with a parent-based ratio sampler. Use tail sampling in the Collector to keep errors and slow requests. |

---

## 7. Context propagation (W3C Trace Context)

OTel propagates trace context between services in the `traceparent` header:

```
agent → openvox-server
  The agent sends no traceparent today, so the trace starts at the server.

openvox-server → OpenVoxDB (from a PuppetDB terminus during compilation)
  traceparent: 00-<trace_id>-<server span id>-01

OpenVoxDB continues the same trace, so both show up in one trace.
```

Propagation isn't automatic everywhere:

- **Incoming:** OpenVox agents (Ruby) don't send `traceparent`. Every trace starts at the server unless the agent learns to send one. That could be a later OpenVox agent feature.
- **Outgoing to OpenVoxDB:** the PuppetDB termini run as Ruby code inside JRuby and use `Puppet::Server::HttpClient`, which wraps `clj-http-client`'s Java client, built on Apache HttpAsyncClient. The Java agent's HttpAsyncClient instrumentation *may* inject `traceparent` there, because compilation runs on the request thread. This is **unverified**. Without the agent, `Puppet::Server::HttpClient` would need to inject the header itself, through the OTel propagator API.
- **OpenVoxDB:** needs the same server-span setup (agent or middleware) to continue the trace. Its JDBC calls are then covered by the agent's JDBC instrumentation.

---

## Next steps

1. **Metrics:** turn the `feature/otel` prototype into upstream PRs, and decide what happens to `/metrics/v1`, `/metrics/v2` and Graphite ([planning#87](https://github.com/OpenVoxProject/planning/issues/87)).
2. **Traces:** add server spans and 2 or 3 manual spans for the critical path (JRuby borrow, compilation). Sample them.
3. **Logs:** add `trace_id`, `span_id` and `certname` to the MDC, and make the JSON Logback config documented and supported.
4. **Propagation:** verify or implement `traceparent` from openvox-server to OpenVoxDB.
5. **Backend:** document a reference setup (Collector + Prometheus + Tempo/Jaeger + Loki + Grafana).
