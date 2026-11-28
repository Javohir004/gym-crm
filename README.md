# Gym CRM
 
A Gym CRM built up in stages: Spring Core (in-memory storage), then Hibernate
(a real database), then a REST API, and finally a split into microservices with
messaging between them and MongoDB behind the workload service. The current
state of the project runs on Spring Boot.
 
## Tech stack
 
- Java 21
- Spring Boot 3.3.4 — Web MVC, Data JPA, Security, Validation, Actuator, AOP, JMS, Data MongoDB
- Spring Cloud 2023.0.3 — Netflix Eureka (server and clients)
- Hibernate ORM through Spring Data JPA; H2 + HikariCP
- MongoDB 7 (trainer-workload-service)
- ActiveMQ Classic 6.1.2
- JJWT 0.12.6 (HS256 tokens)
- springdoc-openapi 2.6.0 (OpenAPI document + Swagger UI)
- Micrometer + Prometheus registry
- Lombok, SLF4J + Logback
- JUnit 5 + Mockito, embedded ActiveMQ broker, embedded MongoDB (flapdoodle), JaCoCo
## Project structure
 
```
src/main/java/com/epam/training/gym/
  GymCrmApplication.java  Spring Boot entry point
  model/       JPA entities (User, Trainee, Trainer, Training, TrainingType)
  dao/         EntityManager-based DAOs
  service/     business logic, username/password generation, validation, @Transactional
  controller/  @RestController classes — the 17 REST endpoints
  dto/
    requests/  request bodies
    responses/ response bodies
    dto/       shared DTOs + DtoMapper
  exception/   custom exceptions + GlobalExceptionHandler (@RestControllerAdvice)
  security/    Spring Security config, JWT, login-attempt protection, logout
  logging/     TransactionIdFilter, RestCallLoggingFilter, SensitiveDataMasker
  health/      three custom Actuator health indicators
  metrics/     custom Micrometer metrics + the aspect that records them
  workload/    outgoing workload messages: publisher, service token, message DTOs
  config/      OpenApiConfig
  util/        Validation
src/main/resources/        application.properties + one file per profile, data.sql
postman/                   Postman collection covering all 17 endpoints
 
discovery-server/          Eureka registry
trainer-workload-service/  trainer monthly hours (MongoDB)
docker-compose.yml         ActiveMQ Classic + MongoDB
```
 
The three Maven projects are independent — the root `pom.xml` is not an
aggregator — so each one is built and tested on its own.
 
## How to run
 
```
docker compose up -d                                  # ActiveMQ + MongoDB
cd discovery-server && mvn spring-boot:run            # :8761
cd trainer-workload-service && mvn spring-boot:run    # :8082
mvn spring-boot:run                                   # :8081
```
 
```
mvn clean test                                        # gym-crm tests + JaCoCo report
cd trainer-workload-service && mvn clean test         # workload service tests
```
 
Swagger UI: `http://localhost:8081/swagger-ui.html` · OpenAPI document:
`/v3/api-docs` · Eureka dashboard: `http://localhost:8761` · ActiveMQ console:
`http://localhost:8161` (admin/admin).
 
A second workload consumer instance:
`mvn spring-boot:run -Dspring-boot.run.arguments=--server.port=8083`.
 
## Database schema
 
| Table | Notes |
|---|---|
| `users` | first/last name, unique username, password, is_active |
| `trainee` | date of birth, address, `user_id` (FK, one-to-one with `users`) |
| `trainer` | `specialization_id` (FK to `training_type`), `user_id` (FK, one-to-one) |
| `training` | FKs to trainee, trainer and training type; name, date, duration |
| `training_type` | constant list (Fitness, Yoga, Zumba, Stretching, Resistance) |
| `trainee_trainer` | join table for the many-to-many Trainee ↔ Trainer relation |
 
Schema handling is per profile: `local` recreates the tables from the entities on
every startup (`ddl-auto=create`, in-memory H2), while `dev`, `stg` and `prod`
keep a file-based H2 and use `update`. `data.sql` fills `training_type` with
`MERGE INTO`, so it is safe to run repeatedly; it runs after Hibernate has
created the tables (`spring.jpa.defer-datasource-initialization=true`). Nothing
in the app can change that list.
 
## Domain rules
 
- **Username / password:** `firstName.lastName`, a serial number added if taken
  (`John.Doe1`). Password: 10 random characters (`SecureRandom`). Registration
  returns the plain password once; only its BCrypt hash is stored.
- **Delete Trainee:** hard delete. The `users` row goes with it
  (`CascadeType.ALL` on the one-to-one) and so do all of that trainee's
  trainings (`CascadeType.REMOVE`).
## REST API (17 endpoints)
 
Base URL: `http://localhost:8081`, every path under `/api`. Full
request/response examples for every endpoint are in
`postman/GymCRM.postman_collection.json` — import it into Postman and run the
requests top to bottom (registration requests auto-save the generated username
and password for the rest of the collection).
 
### Authentication
 
Every endpoint requires a **JWT** (`Authorization: Bearer <token>`) except
registration (1, 2) and login (3). The OpenAPI document, Swagger UI and the
operational Actuator endpoints (`/actuator/health/**`, `/actuator/info`,
`/actuator/prometheus`) are open as well.
 
* **Registration** returns `username`, the generated `password` (shown once) and a `token`.
* **Login** `POST /api/login` with `{"username": "...", "password": "..."}` returns `{"token": "..."}`.
* **Brute-force protection**: after 3 wrong passwords the username is blocked for
  5 minutes (HTTP 429, even for the correct password).
* **Logout** `POST /api/logout` with the Bearer token puts the token on a blacklist.
* **Own profile only**: a user can only read or change his or her own data (HTTP 403 otherwise).
* **CORS**: allowed origins are set in `gym.security.cors.allowed-origins`;
  `X-Transaction-Id` is exposed to the browser.
* Settings (`application.properties`): `gym.security.jwt.secret` (override with the
  `GYM_JWT_SECRET` environment variable, at least 32 characters),
  `gym.security.jwt.expiration-minutes`, `gym.security.login.max-attempts`,
  `gym.security.login.block-minutes`.
### Endpoints
 
| # | Function | Method + path |
|---|---|---|
| 1 | Trainer Registration | `POST /api/trainers` |
| 2 | Trainee Registration | `POST /api/trainees` |
| 3 | Login | `POST /api/login` (JSON body) |
| 4 | Change Login | `PUT /api/login` |
| 18 | Logout | `POST /api/logout` |
| 5 | Get Trainee Profile | `GET /api/trainees/{username}` |
| 6 | Update Trainee Profile | `PUT /api/trainees/{username}` |
| 7 | Delete Trainee Profile | `DELETE /api/trainees/{username}` |
| 8 | Get Trainer Profile | `GET /api/trainers/{username}` |
| 9 | Update Trainer Profile | `PUT /api/trainers/{username}` |
| 10 | Not-assigned active trainers | `GET /api/trainees/{username}/unassigned-trainers` |
| 11 | Update Trainee's Trainer List | `PUT /api/trainees/{username}/trainers` |
| 12 | Get Trainee Trainings List | `GET /api/trainees/{username}/trainings` |
| 13 | Get Trainer Trainings List | `GET /api/trainers/{username}/trainings` |
| 14 | Add Training | `POST /api/trainings` |
| 15 | Activate/De-activate Trainee | `PATCH /api/trainees/{username}/status` |
| 16 | Activate/De-activate Trainer | `PATCH /api/trainers/{username}/status` |
| 17 | Get Training types | `GET /api/training-types` |
 
### Design decisions worth knowing
 
- **Add Training (14) has no Training Type field.** The task's own request
  fields for this endpoint omit it, so the training's type is taken from the
  **trainer's own specialization** instead.
- **Update Trainer Profile (9): specialization is read-only.** The request
  may carry a value for it, but the controller never passes it on.
- **Activate/De-activate (15, 16) is not idempotent (task note 9), on
  purpose.** The endpoints take an explicit `isActive` value, and calling one
  with the state the resource is **already** in returns **409 Conflict** rather
  than silently succeeding.
- **Get Training types (17) sits behind the JWT too.** Its own request
  description says "no data", but nothing in this API is public beyond
  registration and login, so it is authenticated like every other read.
- **Error handling:** every exception maps to the same JSON shape
  (`message`, `status`, `transactionId`) via one `@RestControllerAdvice` —
  400 (validation), 401 (auth), 403 (someone else's data), 404 (not found),
  409 (conflict), 429 (too many attempts), 500 (anything else, logged
  server-side only, never leaked to the client).
- **Logging (task note 17):** `TransactionIdFilter` gives every request a
  UUID, carried through every log line for that request and returned as the
  `X-Transaction-Id` response header, so it can be forwarded to a downstream
  service. `RestCallLoggingFilter` logs which endpoint was called and the final
  status code. `SensitiveDataMasker` replaces password and token values with
  `***` before anything reaches the log.
- **Swagger (task note 19):** every controller method carries
  `@Operation`/`@ApiResponse` annotations, and springdoc serves the document and
  the UI. Both are switched off in the `prod` profile.
## Modules 6–7 — Microservices and messaging
 
```
docker-compose.yml          ActiveMQ Classic broker               :61616 (console :8161)
discovery-server/           Eureka registry                       :8761
trainer-workload-service/   trainer monthly hours, MongoDB        :8082
(root) gym-crm              main application                      :8081
```
 
**Flow:** adding a training publishes a `TrainingWorkloadEvent`; after the
transaction commits, `WorkloadMessagePublisher` sends an `ADD` message to the
`trainer.workload` queue. Deleting a trainee cascades to their trainings:
trainings dated **today or later** are sent as `DELETE` (cancelled, never
held); past ones were already worked and stay counted.
`WorkloadMessageListener` in trainer-workload-service consumes the queue and
updates the trainer's monthly totals. REST between the services was replaced
by messaging; the workload service keeps only its read endpoints.
 
| Concern | Implementation |
|---|---|
| Messaging | Spring JMS on ActiveMQ: `JmsTemplate` sends, `@JmsListener` receives; no hand-written JMS sessions or producers |
| Serialization | JSON: `MappingJackson2MessageConverter` on the sender, Jackson `ObjectMapper` on the receiver |
| Error handling | Invalid messages (missing/invalid fields, malformed JSON, bad service token) go straight to `DLQ.trainer.workload` with an `errorReason` property. Processing failures roll back the transacted session and are redelivered with exponential backoff; after 3 attempts they go to the same DLQ |
| Horizontal scaling | Competing consumers: `workload.jms.concurrency` consumers per instance (3-10 local, 2-5 dev, 5-20 stg/prod), and more instances can read the same queue. `JMSXGroupID` = trainer username keeps one trainer's messages in order on one consumer |
| Environments | Broker URL, credentials and concurrency per profile (`local` defaults, `dev`, `stg`, `prod`); stg/prod take them only from environment variables |
| Service auth | gym-crm signs a 5-minute HS256 JWT (`iss=gym-crm`, `scope=workload`) sent as the `serviceToken` message property; the workload service also requires it as a Bearer token on its REST reads |
| Transaction logging | gym-crm's `X-Transaction-Id` travels as the `transactionId` message property, so one id appears in both services' logs |
| Discovery | Eureka server; both services register |
| REST (Richardson level 2) | `GET /api/v1/workloads/{username}`, `GET /api/v1/workloads/{username}/years/{year}/months/{month}` |
 
Known limitation: if the broker is unreachable at the moment of publishing, the
publisher logs the failure and the message is lost — a transactional outbox
would be the proper fix. Message handling is also not idempotent: a redelivery
after a successful save would count the duration twice.
 
Tests need neither Docker nor Eureka: they use an embedded in-memory ActiveMQ broker.
 
## Module 8 — NoSQL (MongoDB)
 
trainer-workload-service stores one document per trainer in the
`trainer_summaries` collection (MongoDB 7, `docker-compose.yml` service `mongodb`, :27017):
 
```
{ trainerUsername, trainerFirstName, trainerLastName, trainerStatus (boolean),
  years: [ { year, months: [ { month, trainingSummaryDuration (number) } ] } ], version }
```
 
| Concern | Implementation |
|---|---|
| Event processing | Find the trainer by username; if missing, create the document with the year and month of the training date; add (`ADD`) or subtract (`DELETE`, never below zero) the duration in that month; save |
| Indexes | `trainer_first_name_last_name` (compound, search by first + last name: `GET /api/v1/workloads?firstName=&lastName=`) and `trainer_username_unique` (unique, lookups by username); declared on the document and created at startup |
| Validation | Bean Validation on the document before every save (`ValidatingMongoEventListener`) plus a `$jsonSchema` validator on the collection (`MongoSchemaInitializer`), which enforces boolean status and numeric durations |
| Concurrency | `@Version` on the document; a conflicting write fails, the transacted JMS session rolls back and the message is redelivered |
| Error handling | Invalid documents go straight to the DLQ; storage failures and version conflicts are redelivered and then go to the DLQ; REST reads return 503 when MongoDB is down |
| Logging | Transaction level: REST filter and JMS listener, both under the incoming `transactionId`. Operation level: every find, create, update and skip in `TrainerWorkloadService` |
| Profiles | `local`/`dev` use host/port/database (defaults `localhost:27017/gym_workload`); stg/prod read `MONGODB_URI` |
 
Because the totals now live in MongoDB, several consumer instances share one
source of truth and reads are consistent whichever instance answers.
 
Tests use an embedded MongoDB (flapdoodle); it is downloaded on the first run.
 
## Monitoring
 
Actuator exposes `health`, `info`, `metrics` and `prometheus` (in `prod` only
`health` and `prometheus`, with health details hidden). Three custom health
indicators sit next to the built-in ones:
 
- **database response time** — DOWN when a connection check is slower than
  `gym.health.db-slow-threshold-ms` (500 ms by default)
- **training types** — DOWN when the constant list is empty
- **trainer availability** — UNKNOWN when trainers exist but none of them is active
Custom Micrometer metrics, recorded by an `@Aspect` so the services stay clean:
`gym.registrations` (tagged by trainee/trainer), `gym.trainings.added` and
`gym.authentication.failures` counters, plus a `gym.trainers.active` gauge. They
are scraped from `/actuator/prometheus`.
 
## Tests
 
- **Service layer:** Mockito-based unit tests.
- **DAO layer:** `DaoIntegrationTest` runs every DAO against a real H2
  database through the actual Spring context; each test runs in its own
  transaction, rolled back automatically afterwards.
- **Controllers:** `MockMvc` — success paths, missing/invalid auth, validation
  errors, not-found and conflict cases.
- **Security, metrics, Actuator, OpenAPI:** integration tests against the
  running context.
- **Messaging:** `WorkloadIntegrationTest` (gym-crm) and
  `WorkloadMessagingIntegrationTest` (workload service) against an embedded
  ActiveMQ broker, so no Docker is needed.
- **Logging filters:** direct unit tests (MDC content, response header, log output).
JaCoCo excludes `GymCrmApplication` — it only starts the server, the same way a
`main()` method usually is left out. For gym-crm the report comes out at **99.6%
line coverage** (930 of 934 lines), 99% instructions and 89% branches, with
every one of the 286 methods and 77 classes covered; the four uncovered lines
are in `dao` and `security`. The report is written to
`target/site/jacoco/index.html` in each project.
 
