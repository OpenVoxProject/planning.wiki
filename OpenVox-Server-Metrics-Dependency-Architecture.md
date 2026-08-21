

## Dependency Graph

```mermaid
graph TD
    openvox["<b>openvox-server</b><br/>v9.1.0-SNAPSHOT"]

    ring-mw["<b>ring-middleware</b><br/>v2.2.0"]
    comidi["<b>comidi</b><br/>v1.1.3"]
    http-client["<b>http-client</b><br/>v2.4.1-SNAPSHOT"]
    tk-comidi-metrics["<b>trapperkeeper-comidi-metrics</b><br/>v1.1.1-SNAPSHOT"]
    tk-metrics["<b>trapperkeeper-metrics</b><br/>v2.3.1-SNAPSHOT"]
    otel-api["<b>OpenTelemetry API</b><br/>v1.64.0"]
    cheshire["<b>cheshire</b><br/>JSON lib"]

    %% openvox-server dependencies
    openvox -->|depends| ring-mw
    openvox -->|depends| http-client
    openvox -->|depends| comidi
    openvox -->|depends| tk-comidi-metrics
    openvox -->|depends| tk-metrics

    %% ring-middleware dependencies
    ring-mw -->|depends| http-client
    ring-mw -->|depends| cheshire

    %% trapperkeeper-comidi-metrics dependencies
    tk-comidi-metrics -->|depends| comidi
    tk-comidi-metrics -->|depends| tk-metrics
    tk-comidi-metrics -->|depends| otel-api

    %% Styling
    classDef openvox fill:#e1f5ff,stroke:#01579b,stroke-width:3px
    classDef library fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef external fill:#fff3e0,stroke:#e65100,stroke-width:2px

    class openvox openvox
    class ring-mw,comidi,tk-comidi-metrics,tk-metrics library
    class http-client,otel-api,cheshire external
```

## Metrics Collection and Serving Flow

```mermaid
graph TD
    comidi["<b>comidi</b><br/>Route DSL<br/>(routes)"]
    route-metadata["Route Metadata<br/>(route-id, method, path)"]

    subgraph RequestFlow["HTTP Request Processing (in openvox-server)"]
        handler["Ring Handler<br/>(routes)"]
        otel-mw["wrap-with-otel-metrics<br/>(trapperkeeper-comidi-metrics)"]
        request-mw["wrap-with-request-metrics<br/>(trapperkeeper-comidi-metrics)<br/>Dropwizard metrics"]
        route-mw["wrap-with-route-metadata<br/>(comidi)"]
    end

    subgraph Collectors["Metrics Collection & Storage"]
        otel-hist["OTEL Histogram<br/>(http_server_request_duration)"]
        otel-provider["SdkMeterProvider<br/>(trapperkeeper-metrics)"]
        dw-metrics["Dropwizard Metrics<br/>Registry<br/>(trapperkeeper-comidi-metrics)"]
    end

    subgraph Endpoints["Metrics Endpoints<br/>(trapperkeeper-metrics)"]
        v1["<b>/metrics/v1</b><br/>MBeans<br/><i>Deprecated</i>"]
        v2["<b>/metrics/v2</b><br/>Jolokia Servlet<br/><i>Deprecated</i>"]
        v3["<b>/metrics/v3</b><br/>OpenTelemetry<br/>Prometheus Text Format<br/><i>Recommended</i>"]
    end

    %% Route definition and metadata
    comidi -->|defines routes| handler
    comidi -->|generates| route-metadata
    route-metadata -->|available in| route-mw

    %% Request flow
    handler --> otel-mw
    otel-mw -->|uses route-id from| route-mw
    otel-mw --> request-mw
    request-mw -->|uses route-id from| route-mw
    request-mw --> route-mw

    %% Metrics collection
    otel-mw -->|records with attributes| otel-hist
    request-mw -->|records| dw-metrics
    otel-hist -->|stored in| otel-provider

    %% Endpoint serving
    otel-provider -->|pulls metrics| v3
    dw-metrics -->|serves| v1
    dw-metrics -->|serves via JMX| v2

    %% Styling
    classDef routedsl fill:#ffe0b2,stroke:#e65100,stroke-width:3px
    classDef request fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    classDef collector fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    classDef endpoint fill:#bbdefb,stroke:#1565c0,stroke-width:2px
    classDef deprecated fill:#ffccbc,stroke:#bf360c,stroke-width:2px

    class comidi,route-metadata routedsl
    class handler,otel-mw,request-mw,route-mw request
    class otel-hist,otel-provider,dw-metrics collector
    class v3 endpoint
    class v1,v2 deprecated
```

## Dependency Flow Explanation

### openvox-server (main application)
- **Direct dependencies**: ring-middleware, http-client, comidi, trapperkeeper-comidi-metrics, trapperkeeper-metrics
- **Uses for**:
  - `ring-middleware`: HTTP middleware handling (authentication, logging, etc.)
  - `http-client`: Making HTTP requests to other services
  - `comidi`: Route definition and matching
  - `trapperkeeper-comidi-metrics`: Collecting request metrics (latency, count, status)
  - `trapperkeeper-metrics`: Metrics registry and OTEL collection

### ring-middleware
- **Dependencies**: http-client, cheshire
- **Purpose**: Provides Ring middleware components
- **Used by**: openvox-server for request/response processing

### trapperkeeper-comidi-metrics
- **Dependencies**: comidi, trapperkeeper-metrics, OpenTelemetry API
- **Purpose**:
  - Collects metrics on HTTP requests (duration, method, route, status)
  - Wraps routes with metric collection middleware
  - Records dimensional metrics using OTEL API
- **Key middleware** (applied in order):
  - `wrap-with-otel-metrics`: Records OTEL histogram with dimensional attributes (http.method, http.route, http.status_code, duration)
  - `wrap-with-request-metrics`: Tracks Dropwizard metrics (legacy)
  - `wrap-with-route-metadata`: Extracts route information from comidi

### trapperkeeper-metrics
- **Purpose**: Metrics lifecycle, OTEL SDK initialization, endpoint serving
- **Provides**:
  - `get-otel-meter-provider`: Access to SdkMeterProvider
  - **Endpoints**:
    - `/metrics/v1`: MBeans endpoint (deprecated, via `core/build-handler`)
    - `/metrics/v2`: Jolokia servlet (deprecated, reads JMX/Dropwizard metrics)
    - `/metrics/v3`: OpenTelemetry Prometheus text format (recommended, via `otel/build-v3-handler`)

**Metrics serving details**:
- **V1 (/metrics/v1)**: Deprecated MBeans interface served by `core/build-handler`
- **V2 (/metrics/v2)**: Deprecated Jolokia servlet that provides JMX interface to Dropwizard metrics
- **V3 (/metrics/v3)**: Modern OTEL-based endpoint that:
  - Pulls from SdkMeterProvider via PullMetricReader
  - Serializes to Prometheus text format
  - Includes dimensional labels: `http_request_method`, `http_response_status_code`, `http_route`
  - Records histogram metrics: `http_server_request_duration_bucket`, `_sum`, `_count`

### comidi (Shared Route DSL)
- **Purpose**:
  - Defines route patterns in a DSL
  - Generates route metadata (route-id, method, path)
  - Provides `wrap-with-route-metadata` middleware
- **Critical role**: All three metrics systems depend on comidi's route metadata:
  - **OTEL metrics** (v3): Uses route-id for dimensional labels (`http_route` attribute)
  - **Dropwizard metrics** (v1/v2): Uses route-id for per-route timers/counters
  - **JMX endpoint** (v2): Exposes Dropwizard metrics via Jolokia
- **Used by**: openvox-server (route definitions), trapperkeeper-comidi-metrics (route-id extraction)

### http-client (clj-http-client)
- **Purpose**: HTTP client library for making outbound requests
- **Used by**: ring-middleware (request auth), openvox-server (external calls)

## Data Flow: HTTP Request → Metrics

### The Role of Comidi Route Metadata

Comidi is the **single source of truth** for route definitions. Its route metadata flows through all three metrics collection paths:

```
Comidi Route Definition (e.g., ["/catalog/" :certname])
  ↓
Comidi generates route-id (e.g., "puppet-v3-catalog-/*/")
  ↓
Route metadata attached to request via wrap-with-route-metadata
  ↓
Three independent paths use the same route-id:
  ├─→ OTEL path: route-id → dimensional label → Histogram metric
  ├─→ Dropwizard path: route-id → route-timer → registry
  └─→ JMX path: registry → /metrics/v1 (MBeans) and /metrics/v2 (Jolokia)
  ↓
All three systems report metrics for the same routes
```

### Request Flow with Comidi Metadata

1. **Request arrives** at openvox-server
2. **Handler routes request** using comidi route definitions
3. **`wrap-with-route-metadata`** (from comidi) middleware extracts:
   - `:route-id` (e.g., "puppet-v3-catalog-/*/")
   - `:route-info` (full route metadata)
4. **`wrap-with-otel-metrics`** middleware:
   - Reads route-id from request metadata
   - Records OTEL histogram with `http_route` attribute
   - Measures request duration
   - Stores in SdkMeterProvider (managed by trapperkeeper-metrics)
5. **`wrap-with-request-metrics`** middleware (legacy):
   - Reads route-id from request metadata
   - Updates Dropwizard metrics registry with route-specific timer
   - Tracks timers, counters, histograms per route
6. **Handler** processes request
7. **Response** flows back through middleware
8. **Metrics collection complete**, data stored in three places:
   - **SdkMeterProvider** (OTEL) → served via `/metrics/v3` (Prometheus)
   - **Dropwizard Registry** → served via `/metrics/v1` (MBeans)
   - **Dropwizard Registry via JMX** → served via `/metrics/v2` (Jolokia)

### Why Comidi is Critical

Without comidi's route DSL and metadata:
- ❌ No way to define routes declaratively
- ❌ No route-id for dimensional metrics (would either explode cardinality or have no identity)
- ❌ No way to distinguish between `/catalog/:certname1` and `/catalog/:certname2` (both aggregate to `/catalog-/*/`)
- ❌ V1, V2, and V3 endpoints would each need their own route tracking

With comidi:
- ✅ Single DSL for route definition
- ✅ All metrics systems share low-cardinality route-id
- ✅ Consistent labeling across OTEL/Dropwizard/JMX
- ✅ Route templates prevent metric cardinality explosion

## Endpoint Recommendation

- **Use `/metrics/v3`** for production systems (OTEL standard, Prometheus scraping)
- **V1 and V2 are deprecated** and will be removed in future releases
- **V3 provides modern observability** with dimensional metrics and OpenTelemetry compatibility