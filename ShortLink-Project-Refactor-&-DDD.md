
<img width="486" height="537" alt="Screenshot 2025-09-04 at 18 47 17" src="https://github.com/user-attachments/assets/c2e6abcf-9e04-492c-a3a1-02a2c442fcf0" />

### Agg architecture shortcomings: 

- Admin calls Project via FeignClient even in the same JVM
- DTOs duplicated across modules
- Controllers contain business logic
- Aggregator mixes responsibilities 
- DB layer tightly coupled with business logic 


<img width="506" height="518" alt="Screenshot 2025-09-04 at 19 18 55" src="https://github.com/user-attachments/assets/bbc8da37-8bd7-4729-90b6-4ea48fa0bcb9" />

<img width="583" height="523" alt="Screenshot 2025-09-04 at 19 56 27" src="https://github.com/user-attachments/assets/0dbc68d0-ce77-47e0-b0f7-a7e204a8efe6" />


### Key Points of DDD 
- DTOs centralized in a shared module 
- Controllers thin, only HTTP/adaptor layer 
- Internal communication via direct bean / Application Service calls 
- Repository layer handles DB, supports ER relationships via JPA/Hibernate 
- Gateway (agg) simplified, focuses on unified entry, auth, metrics


## Objective 
Refactor the ShortLink project to improve modularity, maintainability, and scalability by introducing **Domain-Driven Design(DDD)** principles, reorganizing DTOs, controllers, and database layers, and optimizing the aggregator(agg) module. 

## Current Architecture 
```
Frontend
   |
   v
agg (aggregator/gateway)
   |-- Controller
   |-- Routes / Proxy
   |
   +--> project (core business)
   |     |-- Controller
   |     |-- Service / Application Layer
   |     |-- Repository / Database Access
   |
   +--> admin (admin module)
         |-- Controller
         |-- Service / Application Layer
         |-- FeignClient -> project (previously)
```

#### Problem Identified 
- DTOs are duplicated across modules (`admin` + `project`)
- Controllers contain business logic, causing poor separation of concerns
- FeignClient inter-module calls may become redundant after aggregation 
- Database logic is scattered, not clearly separated
- `agg` module is a monolith mixing proxy logic and routing

## Proposed Refactor & DDD Upgrade 
### DTO Consolication 
- Create a shared module: `shortlink-common` or `shortlink-dto`
- All submodules (`project`, `admin`, `agg`) depend on this module 
- Ensures consistency and reduces duplication.

### Controller / Application Separation 
- Controllers only handle HTTP / request mapping 
- Business logic moves to **Application Service Layer** or **Domain Layer**
- Enables thin controllers, easier unit testing, and maintainability. 
### Repository / Database Layer Extraction 
- Database operations are moved to the **Repository Layer** within each bounded context
- Controllers and application services access the repository via domain services
- Separates persistence concerns from business logic

### Aggregator (agg) Role 
- Maintains a **single front-end point**
- Handles unified authentication, logging, rate limiting, and monitoring
- Internal communication can use direct bean calls instead of Feign, where appropriate
- Can be simplified as a gateway module if DDD contexts are independent. 

### DDD Introduction 
Domain-Driven Design (DDD) emphasizes: 
- Bounded Contexts: Each module represents a coherent business domain (`project`, `admin`)
- Domain Layer: Encapsulates business rules and entities
- Application Layer: Orchestrates workflows using domain services
- Repository Layer: Handles persistence, separating infrastructure from domain 
- Enables scalability, clear business boundaries, and maintainable code. 

## Expected Benefits 
- DTO/Common Module: Avoid duplication, maintain consistency, and update more easily
- Controller Separation: Thin controllers, better testability, clear responsibilities 
- Repository Extraction: Persistence deduplicated from domain logic, easier maintenance
- DDD Layered Context: Clear business boundaries, scalability, maintainable code 
- Aggregator / Gateway: Single entry point for frontend, unified auth, logging, rate limit
- Overall: Improved modularity, maintainability, scalability, and team collaboration 


## Implementation Steps
- Create a shread DTO module (`shortlink-common`)
- Refactor controllers to delegate to the application/domain layer 
- Extract repositories from controllers into domain/application layers 
- Apply DDD structure for `project` and `admin` bounded contexts
- Simplify `agg` as a gateway module with unified authentication/logging 
- Update CI/CD and integration tests to reflect new module structures



This design ensures: 
- Frontend only calls the gateway as the entry point, internal service communicates efficiently 
- DTO duplication is eliminated 
- Business logic is clearly separated 
- Future scalability: each bounded context can evolve independently 


















