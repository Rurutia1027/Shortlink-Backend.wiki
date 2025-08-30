## Current Status 
The project has successfully integrated Prometheus + MySQL Exporter and can perform basic queries and rule-based strategies in Prometheus. 
Key achievements so far: 
- Prometheus is deployed and integrated with MySQL Exporter for metrics collection
- PromQL queries are functional across different dimensions
- The full data pipeline is validated, enabling monitoring and visualization of key metrics


## Short-Term Development Plan
### Prometheus Client Metrics Integration 
- Integrate the Prometheus Java Client to collect business module metrics.
- Implement the full flow of **metric write/query/validation**.
- Use **Testcontainers** for local and CI environment testing of metrics. 

### Instrumentation and Query Interface Upgrade
- Start implementing **instrumentation** to support multi-job, multi-metric queries. 
- Upgrade the query interface, initially using **AOP** + **Interceptor**.
- Plan to migrate to **asynchronous queues** later to improve scalability under high concurrency. 


## Mid-Term Plan 
### Prometheus Module Optimization 
- Consolidate **AOP** + **Interceptor** + **Feign** functionality into the **Prometheus** module.
- Expose a unified external interface. 
- Optimize Maven dependencies to reduce redundancy and conflicts. 

### Controller Layer and Caching 
- Complete the **Controller layer** implementation.
- Introduce **Redis caching** and integrate it across different interfaces.
- Design for cache issues like **cache penetration/breakdown/avalanche** and implement stress testing. 

### Testing System Development 
- **Integration Tests**: Use **BDD** + **Testcontaienrs** for interface integration validation. 
- **Unit Tests**: Cover core bean conversions, and Service & Controller initialization. 
- **Containerized Testing**: All UI and IT instances managed through **Spring Boot Container** for consistency. 

## Long-Term Plan 
### Tracing and Monitoring Upgrade 
- Introduce **Jaeger** for distributed tracing. 
- Optimize logging and monitoring, integrating **Micrometer** for metrics and logs. 
### Stress Testing and Performance Optimization 
- Conduct high-concurrency stress tests for caching and key interfaces.
- Produce **detailed** test reports and compare performance across the architecture. 
- Once functionality stabilizes, iteratively optimize performance. 

### Automated Deployment and DevOps 
- Support Kubernetes-native deployment with Helm/Terraform/AWS for test and production environments
- Integrate GitOps(FluxCD + ArgoCD) to build a complete CI/CD + GitOps workflow. 

## Roadmap Summary 
- Current Stage: Prometheus Client integration & basic testing. 
- Short-Term Stage: Instrumentation, multi-job query interfaces upgrade, AOP/interceptor.
- Mid-Term Stage: Controller layer, Redis, complete testing system, frontend well display, and interaction. 
- Long-Term Stage: Tracing, performance testing, automated deployment, and GitOps.

