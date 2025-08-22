## Overview 
The goal is to implement full observability and metrics collection for the Shortlink project, including: 
- **Page visit metrics**
- **User device & OS info**
- **Browser statistics**
- **High-frequency IPs / visitor types**


We aim to avoid polluting the business database with frequent metric updates. Instead, we use **Micrometer** -> **Prometheus** -> **Grafana** to metrics, and **Jaeger** for tracing. 

## Metrics Collection Architecture
```
┌─────────────────────────┐
│        Servlet/API       │  <-- intercept requests for metrics
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│       Micrometer        │  <-- APM metrics collection
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│      Prometheus TSDB    │  <-- time-series database for metrics
└────────────┬────────────┘
             │
             ▼
┌───────────┐   ┌───────────┐
│   Service │   │  Grafana  │  <-- query metrics via Prometheus API for dashboards
│  Layer    │   │           │
└───────────┘   └───────────┘
             │
             ▼
       Frontend/API consumers
```
---

## Key Points: 
- Micrometer collects metrics in the application layer (e.g., via servlet interceptors or Spring Boot AOP)
- Prometheus stores these metrics as time-series data; no need to write metrics to MySQL.
- Service layer exposes API endpoints that query Prometheus for metrics
- Grafana can visualize metrics directly from Prometheus 

---

## Prometheus Integration 
### Metrics Scraping 
- Metrics exposed via Micrometer Spring Boot integration(`/actuator/prometheus`)
- Prometheus server scrapes these endpoints periodically

### Query Metrics from Prometheus 
- Instant query 
```
GET /api/v1/query?query=shortlink_pv
```

- Range query (time-series)
```
GET /api/v1/query_range?query=shortlink_pv&start=1692624000&end=1692710400&step=3600
```

### Service Layer Integration 
```java
@Service
public class PrometheusMetricsService {
   private final RestTemplate restTemplate = new RestTemplate(); 
   private final String prometheusBaseUrl = "http://prometheus-server:9090/api/v1";

   public Map<String, Object> queryInstance(String metricName) {
       String url = prometheusBaseUrl + "/query?query=" + metricName; 
       return restTemplate.getForObject(url, Map.class); 
   } 

   public Map<String, Object> queryRange(String metricName, long startEpoch, long endEpoch, String step) {
        String url = String.format("%s/query_range?query=%s&start=%d&end=%d&step=%s",
                             prometheusBaseUrl, metricName, startEpoch, endEpoch, step); 
        return restTemplate.getForObject(url, Map.class); 
   }
}
```

- No JPA or business database writes are required for metrics
- Collector exposes these metrics via REST endpoints for frontend for dashboard consumption.

--- 

## Observability Components in Cloud-Native Application 

### Micrometer 
- Purpose / Type: Metrics collection / APM
- Key Use Scenarios: Instrument applicaiton code; collect PV, UV, device/browser states

### Prometheus 
- Purpose / Type: **Time-series metrics database**
- Key Use Scenarios: Scrape Micrometer metrics; store and provide historical / real-time metrics

### Grafana 
- Purpose / Type: Dashboard & visualization 
- Key Use Scenarios: Visualize metrics; create charts for PV/UV, device stats, top IPs. 

### Jaeger 
- Purpose / Type: Distributed tracking (OpenTelementry)
- Key Use Sceniarios: Track request flows across micriservices; analyze latency & error & trace IDs


### Notes: 
- Micrometer + Prometheus is primarily **metrics-focused**
- Jaeger focuses on **trace** high-cardinality request tracking, and latency analysis.
- Grafana is the visualization layer for metrics and traces
- This design avoids writing metrics into the business database, matinainging low overhead. 

---

## Advantages of Current Design 
- **Separation of Concerns**: Business database unaffected by high-frequency metrics updates. 
- **Scalable**: Prometheus handles time-series data efficiently.
- **Real-Time Observability**: Metrics and traces are directly available for dashboards and APIs.
- **Cloud-Native Ready**: Works well with Docker / Kubernetes; Micrometer, Prometheus, and Jaeger all have containerized deployments.   