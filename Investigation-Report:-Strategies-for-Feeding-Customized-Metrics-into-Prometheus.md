## Objective 
This report investigates methods for collecting and exposing **customized metrics** to Prometheus so that application controllers can consume them. The goal is to evaluate the feasibility, pros and cons, and industrial best practices for different approaches. 

## Implementing a Custom Prometheus Exporter 
### Description 
A Prometheus exporter is a service that exposes custom metrics via an HTTP endpoint in the Prometheus exposition format. Prometheus scrapes this endpoint at regular intervals. 


### Advantages
- Native Prometheus integration 
- Flexibility: can expose any business-specific metric.
- Horizontally scalable
- Works seamlessly with Grafana and alerting 


### Disadvantages 
- Requires development and maintenance 
- Scrape intervals must be carefully configured to avoid overload


### Use Case Example 
- Application computes custom metrics (e.g., API request counts, error rates)
- Custom exporter exposes `/metrics`
- Prometheus scrapes and stores the metrics 
- Controllers query Prometheus via PromQL 


--- 

## Using AOP / Instrumentation 
### Description
Leverages Aspect-Oriented Programming to intercept method calls or transactions in the applicaiton, capturing metrics directly and exposing them via a Prometheus endpoint. 

### Advantages
- Metrics collected directly in-app, no separate exporter required
- Can capture detailed business logic metrics 


### Disadvantages 
- Tightly coupled with the application 
- Adds minor runtime overhead 

### Stack Examples
- Java: Micrometer, Spring Boot Actuator, Prometheus client library 
- Python: `prometheus_client`

---

## Using ELK/Message Queue Pipeline 
### Description 
Metrics are derived from logs or events sent to a message queue(RabbitMQ, Kafka) or the ELK stack. A consumer service aggregates or transforms the data and exposes it to Prometheus. 

### Advantages 
- Decouples application logic from Prometheus 
- Allows aggregation across multiple services 
- Scales well for a distributed system 

### Disadvantages 
- Adds additional infrastructure and operational complexity 
- Metrics collection is asynchronous -> higher latency 
- Requires a service to transform events into Prometheus metrics 
 

--- 
## Recommendations and Industrial Best Practices 

- AOP / Prometheus client library: Lightweight, in-app metrics.
- Custom Prometheus exporter: Aggregated metrics from multiple services 
- MQ/ELK -> aggregator -> Prometheus exporter: Metrics derived from logs or asynchronous events 

### Industrial Insight 
- Most large-scale systems use a **hybrid approach**: 
> In-app metrics via Prometheus client libraries for core business logic.
> Custom exporters for aggregated or external metrics 
> Optional log/event pipeline via Kafka/ELK for analytics

- Prometheus remains the **central query layer**, ensuring that controllers and business services are decoupled from storage or aggregation complexities. 


---
## Conclusion 
For our system, the recommended approach is
- Use AOP or Prometheus client libraries for lightweight, business-specific metrics
- Develop custom exporters for aggregated metrics or external sources
- Optionally, integrate log/event pipelines (Kafka, RabbitMQ, ELK) for additional metrics 

This strategy balances **simplicity**, **scalability**, and **maintainability**, while keeping Prometheus as the single source of truth for metrics. Controllers query Prometheus using PromQL, avoiding tight coupling to storage or aggregation layers. 