# Modern Java 25 & Spring Boot 4.2 Mastery Roadmap

## Phase 1: Modern Java 25 Fast-Track (For Experienced Devs)
- [ ] 1.1 Java Tooling & Project Setup (JDK 25, Maven `pom.xml`, Packages, Access Modifiers, Primitives vs Objects)
- [ ] 1.2 Modern OOP in Java 25 (`record`, `sealed` classes/interfaces, `enum` with behavior, Immutability)
- [ ] 1.3 Collections Framework & Generics (`List`, `Set`, `Map`, `equals`/`hashCode` contract, Wildcards)
- [ ] 1.4 Functional Java: Lambdas, Method References, `Optional` (Null Safety), and the `Stream` API
- [ ] 1.5 Exception Handling (Checked vs Unchecked, Custom Domain Exceptions, `try-with-resources`)
- [ ] 1.6 Modern Java Features (Pattern Matching for `switch` & `instanceof`, Text Blocks, `var`, Date/Time API `java.time`)
- [ ] 1.7 Mini-Project (Pure Java): Build a CLI Order & Ledger Processor using Records, Streams, and File I/O

## Phase 2: JVM Internals & Concurrency
- [ ] 2.1 How the JVM Works (Heap vs Stack, Garbage Collection basics, Memory Leaks)
- [ ] 2.2 Classic Concurrency (`ExecutorService`, `CompletableFuture`, `ConcurrentHashMap`, Thread Safety)
- [ ] 2.3 Modern Java Concurrency: **Virtual Threads** (Project Loom) & Structured Concurrency

## Phase 3: Spring Core & Spring Boot 4.2 Foundations
- [ ] 3.1 Spring IoC Container, Beans, Dependency Injection (Constructor Injection), and Bean Scopes/Lifecycle
- [ ] 3.2 Spring Boot 4.2 Project Structure, Auto-Configuration, Profiles (`application.yml`), and `@ConfigurationProperties`
- [ ] 3.3 Building Production REST APIs (`@RestController`, DTOs with `record`, Bean Validation `@Valid`, MapStruct)
- [ ] 3.4 Global Exception Handling (`@RestControllerAdvice`, RFC 7807 `ProblemDetail`) & Custom Filters/Interceptors
- [ ] 3.5 Calling External APIs with `RestClient` (timeouts, retries, error handling)

## Phase 4: Hibernate, Spring Data JPA & Database Engineering
- [ ] 4.1 Spring Data JPA & Hibernate Architecture (Entity Lifecycle, Persistence Context, Dirty Checking)
- [ ] 4.2 Entity Mapping & Relationships (`@OneToMany`, `@ManyToOne`, `@ManyToMany`, FetchType LAZY vs EAGER)
- [ ] 4.3 Preventing the **N+1 Query Problem** (`@EntityGraph`, `JOIN FETCH`, DTO Projections)
- [ ] 4.4 Transactions (`@Transactional` internals, Propagation, Isolation, Optimistic vs Pessimistic Locking)
- [ ] 4.5 Schema Migrations with **Flyway** & Pagination/Filtering (`Pageable`, `Specification`)

## Phase 5: Production-Grade Backend (Security, Caching, Messaging, Testing)
- [ ] 5.1 Spring Security (Filter Chain, Stateless JWT Authentication, RBAC / `@PreAuthorize`)
- [ ] 5.2 Caching with Redis (`@Cacheable`, `@CacheEvict`, TTL, Serialization)
- [ ] 5.3 Asynchronous Processing (`@Async` with Virtual Threads) & Event-Driven Messaging with **RabbitMQ**
- [ ] 5.4 Testing in Spring Boot (JUnit 5, Mockito, `@WebMvcTest`, `@DataJpaTest`, **Testcontainers**)
- [ ] 5.5 Observability & Deployment (Spring Boot Actuator, OpenTelemetry, Structured JSON Logs, Multi-stage Docker)

## Phase 6: Capstone Production Product (End-to-End)
*Build a real, portfolio-ready backend product in `capstone-app/` (e.g., **Multi-Tenant FinTech/Booking API** or **Order & Inventory Engine**) combining everything:*
- [ ] 6.1 Architecture & Domain Modeling + Flyway Migrations
- [ ] 6.2 Auth (JWT + Refresh Tokens + RBAC)
- [ ] 6.3 Core Business Flows with `@Transactional` & Optimistic Locking (preventing double-booking/double-spend)
- [ ] 6.4 Async Notifications & Outbox Pattern with RabbitMQ + Redis Caching
- [ ] 6.5 Integration Tests with Testcontainers + OpenAPI/Swagger Docs + Production Dockerfile