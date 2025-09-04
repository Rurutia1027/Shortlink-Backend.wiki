# Architecture Overview 

In the Shortlink project, the architecture consists of `project` and `admin` modules, each originally containing their own controllers, configurations, and business. These modules are aggregated into a single module through Maven dependencies. Key characteristics include: 

## Module Aggregation 
- `project` and `admin` are no longer independent services. 
- `agg` serves as the central entry point, scanning and loading controllers and configurations from the original modules. 

## Single-Unit Startup / Virtualization 
- Instead of starting `project` and `admin` separately, only `agg` starts on a bound port. 
- All external requests are routed through `agg`, which exposes services via a Gateway(Enovy + Consul + SpringCloud).

## Feign Call "Virtualization"
- Although Feign interface exist between modules, actual calls are never made remotely.
- Calls are resolved locally within `agg`, essentially keeping the interface but removing true service isolation.

## Configuration Consolidation 
- `agg` integrates configuration files from `project` and `admin`.
- Conflicts are resolved using scanning strategies or namespace conventions. 

# Suitable Scenarios for This Architecture 
## Rapid Prototyping / Small-Scale Projects
Aggregating modules simplifies deployment, reducing overhead for multiple independent services. 

## Centralized Configuration Management
With all modules bundled into one, configuration management application startup become simpler 

## Code-Level Module Boundaries 
Each module still maintains separate packages and controllers, preserving some modularity within the monolith. 

# Critiquie of the Current Design 
## Violation of Microservice Principle 
- Multiple "services" are merged into a single deployment unit, eliminating true isolation.
- Feign interfaces exist only superficially, creating a false snese of decoupling. 

## Hidden Module Dependencies
- Modules appears separate, but all dependencies are resolved inside `agg`.
- This tight coupling increases risk during refactoring or module upgrades

## Testing and CI/CD Challenges 
- Unit and integration tests per module are harder, since execution now passes through `agg`.
- Incremental deployments are difficult because all modules are bundled into one artifact

## Cloud-Native / Kubernetes Limitation 
- No independent pods for `project` or `admin`, resulting in lost scalability and fault isolation. 
- Rolling updates or canary deployments at the module level are impossible. 
- Autoscaling cannot target individual business domains, leading to inefficient resource utilization. 

## Future Extensibility Risks 
- Adding or refactoring modules may require rebuilding the entire `agg`.
- Migration to true microservices or serverless architectures would require significant rework. 

# Pain Points in Local Development and Testing 
While the `agg` architecture simplifies deployment at first glance, it introduces significant friction in local development and testing workflows: 

## Controller Consolication: 
- All controller are centralized in `agg`, meaning that configurations from both `project` and `admin` (e.g., database sharding, Prometheus monitoring, Envoy service discovery) must be copied or migrated into `agg`
- This duplication increases complexity and raises the risk of misconfiguraiton.  


## Testing via Gateway Becomes Impossible 
- During local development, requests cannot be directly tested through the Gateway against `project` or `admin` since they no longer run independently. 
- Developers lose the ability to validate features in isolation, slowing down debugging and iteration.


## Cumbersome Build and Deployment Workflow 
- Any code change in `project` requires a small-scale validaiton, followed by repackaging into a Maven artifact, updating `agg`, and then redeploy the entire applicaiton. 
- This creates a heavy, error-prone cycle that wastes valudable development time. 


## Jib Configuration Duplication 
- Because of the architecture, two separate Jib configurations must be maintained for container builds. 
- Image packaging often requires switching between different configurations, preventing one-click startup and creating further operations overhead. 


## Result
Local development and testing beocome a **nightmare scenario**, with developers forced to spend enormous amounts of time on repackaging, redeploys, and reconfiguring rather than building meaningful features. This highlights not only the inefficiency of the current architecture but also its foundamental misalignment with cloud-native DevOps principles. 
















