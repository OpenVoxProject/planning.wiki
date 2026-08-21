## Current Setup Analysis

You already have:
- **Logging**: SLF4J + Logback + Logstash JSON encoder (v8.1)
- **Metrics**: OTEL API/SDK v1.64.0, Prometheus exporter
- **Infrastructure**: trapperkeeper, Ring, Comidi

This is a solid foundation for adding **OTEL Traces** and bridging **SLF4J logs into OTEL**.

---

## 1. OTEL Tracing Options

### Option A: Manual Instrumentation (Recommended for Clojure)
Record key operations explicitly in your code:

```clojure
(ns puppetlabs.services.master.master-service
  (:require [puppetlabs.trapperkeeper.services.protocols.metrics :as metrics]
            [clojure.tools.logging :as log]))

(defn process-catalog-request [request]
  (let [meter-provider (metrics/get-otel-meter-provider metrics-service)
        tracer (.get (.tracerProvider meter-provider) "puppetserver")]
    ;; Start a span for catalog processing
    (let [span (.startSpan tracer "catalog.request")]
      (try
        (.setAttribute span "certname" (get-in request [:certname]))
        (.setAttribute span "environment" (get-in request [:environment]))
        (.setAttribute span "http.method" (get-in request [:request-method]))

        ;; Child span for database query
        (let [db-span (.startSpan tracer "catalog.db.query")]
          (try
            ;; ... do database work ...
            (.setStatus db-span (io.opentelemetry.api.trace.StatusCode/OK))
            (finally
              (.end db-span))))

        ;; Child span for manifest compilation
        (let [compile-span (.startSpan tracer "catalog.compile")]
          (try
            ;; ... do compilation ...
            (finally
              (.end compile-span))))

        (.setStatus span (io.opentelemetry.api.trace.StatusCode/OK))
        (catch Exception e
          (.recordException span e)
          (.setStatus span (io.opentelemetry.api.trace.StatusCode/ERROR))))
      (finally
        (.end span)))))
```

**Pros:**
- Full control, understand exactly what's traced
- No magic/overhead
- Can filter sensitive data

**Cons:**
- Manual work per operation
- Code instrumentation boilerplate

### Option B: Automatic Instrumentation (via Java Agent)

Add OTEL Java agent to your startup:

```bash
# In your JVM args
-javaagent:/path/to/opentelemetry-javaagent.jar
-Dotel.exporter.otlp.endpoint=http://localhost:4317
-Dotel.resource.attributes=service.name=openvoxserver,environment=production
```

Pre-built instrumentations:
- **Servlet**: Automatic HTTP request/response spans
- **JDBC**: Database query spans
- **HTTP client**: Outbound request spans
- **JRuby**: Ruby code execution

**Pros:**
- Zero-code instrumentation
- Automatic context propagation
- Works across libraries

**Cons:**
- Less control (can't filter sensitive data easily)
- Performance overhead (captures everything)
- Dependency on agent availability

### Option C: Hybrid (Recommended)
- Use **agent for automatic instrumentation** (HTTP, JDBC)
- Add **manual spans** for high-value operations (catalog processing, compilation)
- Bridge **SLF4J logs** into OTEL for correlation

---

## 2. OTEL Logging Options

### Option A: SLF4J → OTEL Bridge (Structured Log Export)

Your Logback setup already outputs JSON via Logstash encoder. You can:

```clojure
;; Send structured logs to OTEL Logs API
(ns puppetlabs.services.master.master-service
  (:require [clojure.tools.logging :as log]))

;; Simple logging with context
(defn handle-request [request]
  (log/info "Processing catalog request"
            {:certname (get-in request [:certname])
             :environment (get-in request [:environment])
             :duration_ms 523
             :status_code 200}))
```

Configure Logback to send logs to:

**1. Stdout (Docker/K8s friendly)**
```xml
<!-- logback.xml -->
<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
  <encoder class="net.logstash.logback.encoder.LogstashEncoder">
    <includeContext>true</includeContext>
    <includeMdcKeyName>trace_id</includeMdcKeyName>
    <includeMdcKeyName>span_id</includeMdcKeyName>
  </encoder>
</appender>
```

**2. OTEL Logs API via Exporter**

Add to `project.clj`:
```clojure
[io.opentelemetry.instrumentation/opentelemetry-logback-appender-1.0 "~1.64.0"]
```

Configure in Logback:
```xml
<appender name="OTEL" class="io.opentelemetry.instrumentation.logback.appender.OpenTelemetryAppender">
  <encoder class="ch.qos.logback.core.encoder.LayoutWrappingEncoder">
    <layout class="ch.qos.logback.classic.PatternLayout">
      <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
    </layout>
  </encoder>
</appender>

<root level="INFO">
  <appender-ref ref="STDOUT" />
  <appender-ref ref="OTEL" />
</root>
```

### Option B: Export Logs to Backend (Recommended)

Send structured logs to:

**Loki** (Grafana stack, free/open-source):
```clojure
;; Logback sends JSON to stdout
;; Promtail/Alloy scrapes logs and sends to Loki
;; Grafana queries Loki with same trace IDs as Prometheus/Jaeger
```

**Datadog / New Relic / Elastic** (commercial):
- Configure OTEL exporter to send logs + traces + metrics to their backend
- Unified dashboard correlating all three

---

## 3. Recommended Stack for OpenVox Server

### Metrics + Logs + Traces (Full Observability Trifecta)

```
┌─────────────────────────────────────────────────┐
│          OpenVox Server (openvox-server)        │
│                                                 │
│  ┌─────────────────────────────────────────┐    │
│  │ OTEL Instrumentation                    │    │
│  ├─────────────────────────────────────────┤    │
│  │ • Metrics: wrap-with-otel-metrics       │    │
│  │ • Traces: Manual spans + Java agent     │    │
│  │ • Logs: SLF4J → Logback → JSON stdout   │    │
│  │                                         │    │
│  │ All include: trace_id, span_id, context │    │
│  └─────────────────────────────────────────┘    │
└─────────────────────────────────────────────────┘
        │                   │                    │
        ├─────────┬─────────┼─────────┬──────────┤
        │         │         │         │          │
        v         v         v         v          v
   ┌────────┐ ┌──────┐ ┌──────┐ ┌──────────┐ ┌───────┐
   │Promtail│ │Jaeger│ │Loki  │ │Prometheus│ │Grafana│
   │(Alloy) │ │/     │ │      │ │          │ │(Query)│
   │        │ │Zipkin│ │      │ │          │ │       │
   └────────┘ └──────┘ └──────┘ └──────────┘ └───────┘
       │         │       │           │
       └─────────┼───────┼───────────┘
                 │       │
          ┌──────v───────v──────┐
          │ Observability Stack │
          │   (Grafana, Loki,   │
          │    Prometheus)      │
          └─────────────────────┘
```

### Implementation Steps

#### Step 1: Add OTEL Tracing Exporter to `project.clj`

```clojure
;; In :managed-dependencies
[io.opentelemetry/opentelemetry-exporter-otlp "1.64.0"]
[io.opentelemetry.instrumentation/opentelemetry-javaagent "1.64.0"]
[io.opentelemetry.instrumentation/opentelemetry-logback-appender-1.0 "1.64.0"]
[io.opentelemetry.instrumentation/opentelemetry-runtime-metrics "1.64.0-alpha"]

;; In :dependencies
[io.opentelemetry/opentelemetry-exporter-otlp]
```

#### Step 2: Configure OTEL in `trapperkeeper-metrics`

Extend `otel_core.clj` to include trace exporter:

```clojure
(defn create-otel-context :- OtelContext
  [config :- OtelConfig
   metrics-service :- (schema/maybe MetricsService)]

  (let [;; ... existing meter provider setup ...

        ;; NEW: Add trace exporter
        trace-exporter (when otlp-enabled?
                         (OtlpGrpcSpanExporter/builder)
                           .setEndpoint (get otlp-config :endpoint)
                           .build))

        tracer-provider (-> (SdkTracerProviderBuilder)
                            (.addSpanProcessor
                              (BatchSpanProcessor/builder trace-exporter)
                                .build)
                            (.setResource (build-resource server-id)))

        tracer (.get (.tracerProvider tracer-provider) "puppetserver")]

    {:meter-provider meter-provider
     :tracer-provider tracer-provider
     :tracer tracer
     :pull-reader pull-reader}))
```

#### Step 3: Add Context Propagation (Trace ID ↔ Logs)

In request middleware:

```clojure
(defn wrap-otel-context [handler]
  (fn [request]
    (let [tracer (get-tracer)
          span (.startSpan tracer "http.request")]

      ;; Put trace_id in SLF4J MDC for Logback
      (clojure.tools.logging/debug "trace_id" (.getTraceId span))

      (try
        (let [response (handler request)]
          (handler request))
        (finally
          (.end span))))))
```

Logback config to include trace_id:

```xml
<configuration>
  <property name="LOG_PATTERN">
    {"timestamp":"%d","level":"%level","thread":"%thread","logger":"%logger","trace_id":"%X{trace_id}","message":"%msg"}
  </property>

  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <encoder class="ch.qos.logback.core.encoder.LayoutWrappingEncoder">
      <layout class="ch.qos.logback.classic.PatternLayout">
        <pattern>${LOG_PATTERN}%n</pattern>
      </layout>
    </encoder>
  </appender>

  <root level="INFO">
    <appender-ref ref="STDOUT" />
  </root>
</configuration>
```

#### Step 4: Configure OTEL Backend

**For local development (Jaeger + Loki + Prometheus):**

```bash
# Docker Compose
version: '3'
services:
  jaeger:
    image: jaegertracing/all-in-one:latest
    ports:
      - "16686:16686"  # UI
      - "4317:4317"    # OTLP gRPC receiver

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

**For production (cloud backends):**

- **Datadog**: Set `otel.exporter.otlp.endpoint=https://api.datadoghq.com`
- **New Relic**: Set `otel.exporter.otlp.endpoint=https://otlp.nr-data.net:4317`
- **Grafana Cloud**: Set OTLP endpoint and auth tokens

#### Step 5: Query Correlated Data in Grafana

**Trace → Logs (jump from trace to related logs):**
```
SELECT * FROM logs WHERE trace_id = "$trace_id"
```

**Logs → Metrics (analyze performance for requests with high latency):**
```
rate(http_server_request_duration_sum{http_route="puppet-v3-catalog-/*/"}[5m])
  / rate(http_server_request_duration_count[5m])
```

**Metrics → Traces (drill into slow endpoint):**
- Prometheus alert on high latency
- Click through to Jaeger to see trace waterfall

---

## 4. Cardinality-Safe Attributes

Use structured logs instead of high-cardinality trace attributes:

```clojure
;; ✅ SAFE: Low cardinality trace attributes
(let [span (.startSpan tracer "catalog.request")]
  (.setAttribute span "http.method" "POST")              ; 5 values
  (.setAttribute span "http.status_code" "200")          ; 10 values
  (.setAttribute span "http.route" "puppet-v3-catalog")  ; ~50 values
  (.setAttribute span "environment" "production")        ; ~5 values

  ;; ❌ UNSAFE: High cardinality in trace attributes
  ;; (.setAttribute span "certname" "node.example.com") ; 100,000 values!

  ;; ✅ SAFE: Put certname in LOGS instead
  (log/info "Processing catalog"
            {:certname "node.example.com"
             :trace_id (.getTraceId span)})

  (.end span))
```

---

## 5. Implementation Checklist

- [ ] Add OTEL trace exporter to `trapperkeeper-metrics/project.clj`
- [ ] Extend `otel_core.clj` to create `SdkTracerProvider` + exporter
- [ ] Add OTEL tracer to service context (similar to meter provider)
- [ ] Create middleware `wrap-otel-context` to:
  - Create spans for incoming HTTP requests
  - Inject trace_id into SLF4J MDC
  - Add resource attributes (certname, environment) to child spans
- [ ] Update Logback config to output trace_id in JSON logs
- [ ] Deploy OTEL collector or use cloud backend (Datadog/New Relic)
- [ ] Configure Grafana data sources (Prometheus, Loki, Jaeger)
- [ ] Test correlation: request → trace (Jaeger) → logs (Loki) → metrics (Prometheus)

---

## 6. Architecture Decision

| Scenario | Recommendation |
|----------|---|
| **Node-level troubleshooting** | Use logs (certname in structured logs), not trace attributes |
| **Request flow visualization** | Manual traces for key operations (catalog processing, compilation) |
| **Performance baseline** | Metrics (aggregated, low-cardinality via /metrics/v3) |
| **Debugging specific client** | Jaeger trace + Loki logs with same trace_id |
| **Cost optimization** | Send traces/logs to cloud backend only for errors or sampled subset |

---

## 7. Context Propagation (W3C Trace Context)

OTEL automatically propagates trace context across services:

```
Client Request to openvox-server:
  Headers: traceparent: 00-trace_id-span_id-01

openvox-server processes with same trace_id:
  Outbound HTTP call to PuppetDB:
    Headers: traceparent: 00-trace_id-NEW_span_id-01

Both logged in the same trace in Jaeger!
```

This works automatically if you use OTEL instrumentation libraries.

---

## Next Steps

1. **Start with metrics** (done ✅)
2. **Add manual traces** for critical paths (2-3 spans per request)
3. **Bridge logs into OTEL** (structured JSON logging)
4. **Deploy observability backend** (Jaeger + Loki + Prometheus or cloud provider)
5. **Correlate all three** in Grafana dashboards

Would you like me to implement the trace instrumentation in openvox-server's `master_service.clj`?