# Deployment Guide

Version: R27 completed; Inventory lifecycle hardening in progress; R28 deferred

---

# Purpose

This document describes the deployment and local startup model currently supported by the Cinema Booking System repository.

Current baseline:

- R1–R27 are completed.
- Payment Service is implemented with the deterministic `MOCK` provider.
- Production MoMo/VNPay adapters are not implemented.
- Inventory lifecycle-release locking is undergoing post-R27 hardening.
- R28 Notification Service is deferred.

A placeholder Maven module or Config Server file does not make a service deployable.
Check the application entry point, effective configuration and pending verification
gates; historical milestone completion alone does not establish runtime readiness.

---

# Current Deployment Status

| Component            | Round  | Status                                                    |
| -------------------- | ------ | --------------------------------------------------------- |
| Config Server        | R20    | Implemented                                               |
| Discovery Server     | R21    | Implemented                                               |
| API Gateway          | R25.13 | Implemented with reactive Resource Server security        |
| Movie Service        | R23    | Implemented                                               |
| Inventory Service    | R24    | Implemented; lifecycle-release lock hardening in progress |
| User Service         | R25    | Implemented                                               |
| Booking Service      | R26    | Implemented                                               |
| Payment Service      | R27    | Implemented                                               |
| Notification Service | R28    | Deferred                                                  |

The Gateway validates bearer access tokens as a reactive OAuth2 Resource Server.
It validates signature, issuer, timestamps and the required `cinema-api` audience
before protected API requests are routed.

Gateway validation does not replace service-level authentication or authorization.
Direct access to protected services must remain network-restricted or equivalently
secured.

---

# Local Requirements

- Java 21
- Maven 3.9 or later
- Git
- MySQL 8
- Redis when exercising distributed-lock functionality
- Kafka when exercising event-driven or Outbox publication functionality

Docker Compose has not been selected as the deployment model. There is no
verified root Compose manifest, so `docker compose up` is not a supported
full-system startup command. Use the existing local Kafka installation or an
explicitly provisioned broker; this does not imply containerization of the
Spring services, MySQL, Redis or the whole platform.

---

# Configuration Model

Config Server uses its native profile and reads committed development
configuration from:

```text
infrastructure/config-service/src/main/resources/config-repo
```

Applications that support centralized configuration use:

```text
CONFIG_SERVER_URL=http://localhost:8888
```

The localhost value is a development default. Override it when applications run
on different hosts or inside containers.

Config files must contain secret references, not real credentials, tokens,
client secrets, or signing private keys.

---

# Required Environment Variables

## Infrastructure

| Variable                       | Required | Development default             |
| ------------------------------ | -------- | ------------------------------- |
| `CONFIG_SERVER_PORT`           | No       | `8888`                          |
| `CONFIG_SERVER_URL`            | No       | `http://localhost:8888`         |
| `DISCOVERY_SERVICE_PORT`       | No       | `8761`                          |
| `GATEWAY_SERVICE_PORT`         | No       | `8080`                          |
| `EUREKA_SERVER_URL`            | No       | `http://localhost:8761/eureka/` |
| `SPRING_PROFILES_ACTIVE`       | No       | `native` for Config Server      |
| `TRACING_SAMPLING_PROBABILITY` | No       | `1.0`                           |
| `OTEL_EXPORTER_ENABLED`        | No       | `false`                         |

Some service configurations use `EUREKA_URL`, while infrastructure
configuration uses `EUREKA_SERVER_URL`. Preserve the variable expected by the
target application until configuration naming is intentionally standardized.

## API Gateway

| Variable                      | Required                  | Development default             |
| ----------------------------- | ------------------------- | ------------------------------- |
| `GATEWAY_SERVICE_PORT`        | No                        | `8080`                          |
| `EUREKA_SERVER_URL`           | No                        | `http://localhost:8761/eureka/` |
| `CINEMA_AUTH_ISSUER`          | Yes for protected runtime | None                            |
| `CINEMA_AUTH_JWK_SET_URI`     | Yes for protected runtime | None                            |
| `CINEMA_AUTH_AUDIENCE`        | No                        | `cinema-api`                    |
| `CORS_ALLOWED_ORIGIN_PATTERN` | No                        | `http://localhost:*`            |

The issuer must exactly match the `iss` claim produced by User Service. The JWK
Set URI must expose the corresponding public verification keys. Gateway must
never receive or store the Authorization Server private signing key.

Automatic Gateway Discovery Locator routing is disabled. External service paths
must be declared explicitly in `gateway-service.yml`.

## Movie Service

| Variable             | Required | Development default               |
| -------------------- | -------- | --------------------------------- |
| `MOVIE_SERVICE_PORT` | No       | `8081`                            |
| `MOVIE_DB_URL`       | No       | Local MySQL `cinema_movie_db` URL |
| `MOVIE_DB_USERNAME`  | Yes      | None                              |
| `MOVIE_DB_PASSWORD`  | Yes      | None                              |
| `APP_VERSION`        | No       | `1.0.0-SNAPSHOT`                  |

## Inventory Service

| Variable                  | Required                  | Development default                   |
| ------------------------- | ------------------------- | ------------------------------------- |
| `INVENTORY_SERVICE_PORT`  | No                        | `8083`                                |
| `INVENTORY_DB_URL`        | No                        | Local MySQL `cinema_inventory_db` URL |
| `INVENTORY_DB_USERNAME`   | Yes                       | None                                  |
| `INVENTORY_DB_PASSWORD`   | Yes                       | None                                  |
| `EUREKA_URL`              | No                        | `http://localhost:8761/eureka/`       |
| `CINEMA_AUTH_ISSUER`      | Yes for protected runtime | None                                  |
| `CINEMA_AUTH_JWK_SET_URI` | Yes for protected runtime | None                                  |
| `CINEMA_AUTH_AUDIENCE`    | No                        | `cinema-api`                          |

`CINEMA_AUTH_ISSUER` and `CINEMA_AUTH_JWK_SET_URI` must refer to the same
trusted User Service environment. They must not point to arbitrary public test
issuers in a production-capable profile.

## Payment Service

| Variable                                        | Required                  | Development default                 |
| ----------------------------------------------- | ------------------------- | ----------------------------------- |
| `PAYMENT_SERVICE_PORT`                          | No                        | `8085`                              |
| `PAYMENT_DB_URL`                                | No                        | Local MySQL `cinema_payment_db` URL |
| `PAYMENT_DB_USERNAME`                           | Yes                       | None                                |
| `PAYMENT_DB_PASSWORD`                           | Yes                       | None                                |
| `PAYMENT_PROVIDER`                              | No                        | `MOCK`                              |
| `PAYMENT_PROVIDER_OPERATION_BATCH_SIZE`         | No                        | `20`                                |
| `PAYMENT_PROVIDER_OPERATION_LEASE_DURATION`     | No                        | `30s`                               |
| `PAYMENT_PROVIDER_OPERATION_SCHEDULING_ENABLED` | No                        | `false`                             |
| `PAYMENT_OUTBOX_ENABLED`                        | No                        | `true`                              |
| `PAYMENT_PROVIDER_WEBHOOK_MAXIMUM_BODY_SIZE`    | No                        | `64KB`                              |
| `PAYMENT_KAFKA_ENABLED`                         | No                        | `true`                              |
| `CINEMA_AUTH_ISSUER`                            | Yes for protected runtime | None                                |
| `CINEMA_AUTH_JWK_SET_URI`                       | Yes for protected runtime | None                                |
| `CINEMA_AUTH_AUDIENCE`                          | No                        | `cinema-api`                        |

Provider webhook secrets and credentials are intentionally absent because no
production provider adapter is implemented. They must later be supplied through
secret management, never committed configuration.

## User Service

User Service configuration is implemented. Supply values for the enabled flows:

| Variables                                                                                           | Purpose                                        |
| --------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| USER_DB_URL / USER_DB_USERNAME / USER_DB_PASSWORD                                                   | Service-owned MySQL datasource                 |
| USER_AUTHORIZATION_SERVER_ISSUER                                                                    | Issuer reachable by browser and API clients    |
| USER_JWT_SIGNING_ENABLED / USER_JWT_SIGNING_KEY_ID                                                  | Enable configured signing key and identify it  |
| USER_JWT_PRIVATE_KEY_LOCATION / USER_JWT_PUBLIC_KEY_LOCATION                                        | External RSA key resources, never key contents |
| USER_JWT_AUDIENCES                                                                                  | Access-token audience                          |
| CINEMA_AUTH_ISSUER / CINEMA_AUTH_JWK_SET_URI / CINEMA_AUTH_AUDIENCE                                 | Trust configuration for Bearer account APIs    |
| USER_GOOGLE_LOGIN_ENABLED / USER_GOOGLE_CLIENT_ID / USER_GOOGLE_CLIENT_SECRET / GOOGLE_REDIRECT_URI | Optional Google identity provider              |
| USER_MAIL_HOST / USER_MAIL_PORT / USER_MAIL_USERNAME / USER_MAIL_PASSWORD                           | SMTP used by registration                      |
| USER_REGISTRATION_EMAIL_FROM / USER_REGISTRATION_VERIFICATION_URL / USER_REGISTRATION_PAGE_URL      | Sender and FE registration/verification links  |

Google client_secret.json is not loaded automatically. Registered OAuth clients
and Admin accounts must be provisioned through an approved process; authority
seed migration alone does not create them. See
[registration and Google Login](27_USER_REGISTRATION_GOOGLE_LOGIN.md).

Do not store signing private-key material in the Config Server classpath
repository.

---

# Development Environment Examples

Bash:

```bash
export MOVIE_DB_USERNAME=cinema_movie
export MOVIE_DB_PASSWORD='<your-password>'
export INVENTORY_DB_USERNAME=cinema_inventory
export INVENTORY_DB_PASSWORD='<your-password>'
export CINEMA_AUTH_ISSUER='https://identity.cinema.local'
export CINEMA_AUTH_JWK_SET_URI='https://identity.cinema.local/oauth2/jwks'
```

PowerShell:

```powershell
$env:MOVIE_DB_USERNAME = "cinema_movie"
$env:MOVIE_DB_PASSWORD = "<your-password>"
$env:INVENTORY_DB_USERNAME = "cinema_inventory"
$env:INVENTORY_DB_PASSWORD = "<your-password>"
$env:BOOKING_DB_USERNAME = "cinema_booking"
$env:BOOKING_DB_PASSWORD = "<your-password>"
$env:CINEMA_AUTH_ISSUER = "https://identity.cinema.local"
$env:CINEMA_AUTH_JWK_SET_URI = "https://identity.cinema.local/oauth2/jwks"
```

These values are examples only. Do not use `root` as the documented application
database account.

---

# Default Ports

| Component            |                              Port |
| -------------------- | --------------------------------: |
| API Gateway          |                            `8080` |
| Movie Service        |                            `8081` |
| User Service         |                            `8082` |
| Inventory Service    |                            `8083` |
| Booking Service      |                            `8084` |
| Payment Service      |                            `8085` |
| Notification Service |                   `8086` reserved |
| Config Server        |                            `8888` |
| Discovery Server     |                            `8761` |
| Kafka                | `9092` conventional local default |
| Redis                | `6379` conventional local default |
| MySQL                | `3306` conventional local default |

Reserved service ports do not imply that the corresponding service is
implemented.

---

# Database Preparation

Create a dedicated database and least-privileged application account for each
service that owns persisted data.

Current databases:

```text
cinema_movie_db
cinema_inventory_db
cinema_booking_db
cinema_payment_db
```

Example MySQL preparation must be adapted to the local credential policy:

```sql
CREATE DATABASE cinema_movie_db;
CREATE DATABASE cinema_inventory_db;
CREATE DATABASE cinema_booking_db;
CREATE DATABASE cinema_payment_db;
```

Do not use one application account with access to every service database in
production.

Flyway owns schema evolution. Hibernate validates the result:

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
  flyway:
    enabled: true
    validate-on-migrate: true
```

Never edit an applied migration in a shared environment. Add a new versioned
migration.

---

# Build and Verification

Install reactor dependencies before running an individual service:

```bash
mvn -DskipTests install
```

This compiles test sources but skips test execution. The verification/test
commands below are for explicitly authorized checks; do not run tests by default.
Run final checkpoint verification from the repository root when authorized:

```bash
mvn clean verify
```

Build one service and all required upstream modules:

```bash
mvn -pl services/movie-service -am clean package
```

```bash
mvn -pl services/inventory-service -am clean package
```

```bash
mvn -pl services/booking-service -am clean package
```

Focused tests remain useful during development:

```bash
mvn -pl services/inventory-service -am clean test
```

```bash
mvn -pl services/booking-service -am clean test
```

A focused module success does not replace root `mvn clean verify`. Generated MapStruct implementations and test discovery must work from a clean root reactor build.

Focused lifecycle consumer unit tests:

```bash
mvn -pl services/inventory-service -am \
  -Dtest=BookingCancelledConsumerServiceImplTest,BookingExpiredConsumerServiceImplTest \
  -Dsurefire.failIfNoSpecifiedTests=false \
  test
```

MySQL lifecycle concurrency verification:

```bash
mvn -pl services/inventory-service -am \
  -Dtest=BookingLifecycleReleaseConsumerMySqlIntegrationTest \
  -Dsurefire.failIfNoSpecifiedTests=false \
  test
```

Complete Inventory verification:

```bash
mvn -pl services/inventory-service -am test
```

Final repository gate:

```bash
mvn clean verify
```

---

# Local Startup Order

Start only the dependencies required by the selected flow.

Infrastructure dependencies:

1. MySQL
2. Redis when required
3. Kafka when required

Spring applications:

1. Config Server
2. Discovery Server
3. User Service Authorization Server
4. Movie Service, Inventory Service, Booking Service and Payment Service
5. API Gateway

Gateway may start earlier for route-development work, but end-to-end readiness
requires its target services to be registered.

Authenticated business-service runtime flows require the User Service issuer and
JWK Set endpoint. Unit and integration tests may use test-only security
configuration; that configuration must not leak into production profiles.

---

# Run Config Server

```bash
mvn -pl infrastructure/config-service spring-boot:run
```

Verify:

```text
http://localhost:8888/actuator/health
```

Do not continue until the health response is successful.

---

# Run Discovery Server

```bash
mvn -pl infrastructure/discovery-service spring-boot:run
```

Verify health:

```text
http://localhost:8761/actuator/health
```

Development Eureka dashboard:

```text
http://localhost:8761
```

---

# Run Movie Service

Set database credentials, then run:

```bash
mvn -pl services/movie-service spring-boot:run
```

Verify:

```text
http://localhost:8081/actuator/health
http://localhost:8081/swagger-ui.html
```

Confirm:

- Config Server configuration loaded as expected.
- Flyway migrations succeeded.
- Hibernate schema validation succeeded.
- Movie Service registered with Discovery Server.
- Gateway routes reach Movie Service when Gateway is running.

---

# Run Inventory Service

Set database and security trust configuration, then run:

```bash
mvn -pl services/inventory-service spring-boot:run
```

Verify:

```text
http://localhost:8083/actuator/health
http://localhost:8083/swagger-ui.html
```

Confirm:

- Inventory database connectivity.
- Flyway migration success.
- Hibernate schema validation.
- Discovery registration.
- JWT issuer, JWK Set, and `cinema-api` audience configuration.
- Public ShowSeat endpoints behave as documented.
- Management operations require `inventory:manage`.
- Hold, book, and release operations require `inventory:write`.
- Standard JSON `401` and `403` responses are returned.

Inventory Service owns ShowSeat transitions and concurrency control. Booking
Service must never access its tables or locks.

---

# Run Booking Service

Set the Booking database credentials and Resource Server trust configuration.
Kafka must be available when `BOOKING_KAFKA_ENABLED` is left at its default
value of `true`.

Bash:

```bash
export BOOKING_DB_USERNAME='cinema_booking'
export BOOKING_DB_PASSWORD='<your-password>'
export CINEMA_AUTH_ISSUER='http://localhost:8082'
export CINEMA_AUTH_JWK_SET_URI='http://localhost:8082/oauth2/jwks'
export CINEMA_AUTH_AUDIENCE='cinema-api'

mvn -pl services/booking-service spring-boot:run
```

PowerShell:

```powershell
$env:BOOKING_DB_USERNAME = "cinema_booking"
$env:BOOKING_DB_PASSWORD = "<your-password>"
$env:CINEMA_AUTH_ISSUER = "http://localhost:8082"
$env:CINEMA_AUTH_JWK_SET_URI = "http://localhost:8082/oauth2/jwks"
$env:CINEMA_AUTH_AUDIENCE = "cinema-api"

.\mvnw.cmd -pl services/booking-service spring-boot:run
```

Verify:

```text
http://localhost:8084/actuator/health
http://localhost:8084/swagger-ui.html
```

Confirm:

- Booking database connectivity.
- Flyway migration success and Hibernate schema validation.
- Discovery registration.
- JWT issuer, JWK Set, and `cinema-api` audience configuration.
- Kafka connectivity and the configured reservation-result consumers.
- Outbox publication and retry scheduling.
- Authenticated create, query, and cancellation endpoints enforce the scopes
  documented in `08_SECURITY.md` and `16_BOOKING_SERVICE_DESIGN.md`.

Booking Service owns booking state and its Outbox. It must not access Inventory
Service tables or publish events outside the documented Event Catalog contract.

---

# Run Payment Service

Set Payment datasource and JWT trust configuration, Kafka connectivity and the
provider worker flag for flows that need it:

```powershell
$env:PAYMENT_PROVIDER = "MOCK"
$env:PAYMENT_PROVIDER_OPERATION_SCHEDULING_ENABLED = "true"
mvn -pl services/payment-service spring-boot:run
```

The worker defaults to disabled. Kafka consumer and outbox flags are separate;
all required steps must be enabled for saga convergence. Selecting VNPAY/MOMO
does not create adapters that are absent from the source.

---

# Run API Gateway

Supply the trusted Authorization Server configuration before starting Gateway.

Bash:

```bash
export CINEMA_AUTH_ISSUER='http://localhost:8082'
export CINEMA_AUTH_JWK_SET_URI='http://localhost:8082/oauth2/jwks'
export CINEMA_AUTH_AUDIENCE='cinema-api'

mvn -pl infrastructure/gateway-service spring-boot:run
```

PowerShell:

```powershell
$env:CINEMA_AUTH_ISSUER = "http://localhost:8082"
$env:CINEMA_AUTH_JWK_SET_URI = "http://localhost:8082/oauth2/jwks"
$env:CINEMA_AUTH_AUDIENCE = "cinema-api"

.\mvnw.cmd -pl infrastructure/gateway-service spring-boot:run
```

Verify the public health endpoint:

```text
http://localhost:8080/actuator/health
```

Protected API requests require a valid bearer access token. The token must have:

- an RS256 signature trusted through the configured JWK Set;
- an issuer exactly matching `CINEMA_AUTH_ISSUER`;
- the `cinema-api` audience;
- valid expiration and not-before timestamps.

Confirm:

- Client-supplied identity headers are removed.
- The original bearer token is forwarded.
- Invalid bearer tokens do not reach downstream routes.
- Movie and Inventory services validate forwarded tokens independently.
- Downstream services enforce their owned permissions.

The Gateway forwards an accepted bearer token to the selected downstream service.
The downstream service must independently validate the token and enforce its owned
authorization rules.

---

# User Service Deployment Requirements

User Service hosts Spring Authorization Server and implements configured
RSA signing/JWK publication. Supply the signing, database and issuer settings
listed above, then run:

```bash
mvn -pl services/user-service spring-boot:run
```

Key custody, rotation, public endpoint readiness and other production controls
still require deployment verification; source support is not production readiness.

Required production characteristics:

- TLS on every external identity endpoint.
- Stable issuer URI matching the `iss` claim exactly.
- RS256 signing with RSA keys of at least 3072 bits.
- Private keys readable only by the User Service identity runtime.
- Public JWK Set containing active verification keys.
- Overlapping old and new public keys during safe rotation.
- Authorization Code with PKCE for interactive clients.
- Rotated, revocable, opaque refresh tokens.
- Controlled Client Credentials for service clients.
- MFA enforcement for privileged production users.
- Durable audit events for privileged identity changes.

Resource Owner Password Credentials must not be enabled.

Key rotation must be rehearsed before production. Removing an old public key
before all access tokens signed by it expire can break every Resource Server.

---

# Health and Availability

Spring Boot Actuator is the health-check interface.

Standard endpoints when enabled:

```text
/actuator/health
/actuator/info
/actuator/metrics
/actuator/prometheus
/actuator/health/readiness
/actuator/health/liveness
```

Do not assume `/health`, `/readiness`, or `/liveness` aliases exist unless the
application explicitly maps them.

Detailed health output should be restricted in non-development environments.
Identity-service readiness must include database and key availability without
exposing private key material or client secrets.

---

# Deployment Verification

For every deployable application:

1. Confirm Java and artifact versions.
2. Confirm required environment variables and secret references.
3. Confirm Config Server reachability where used.
4. Confirm required external dependencies.
5. Start the application.
6. Confirm Flyway success where applicable.
7. Confirm Hibernate schema validation where applicable.
8. Confirm Actuator readiness and liveness.
9. Confirm Discovery registration where applicable.
10. Confirm Gateway routing where applicable.
11. Confirm logs contain no secrets or bearer tokens.

For protected Resource Servers, additionally verify:

1. Valid issuer, signature, timestamp, and audience are accepted.
2. Wrong issuer is rejected.
3. Wrong or missing `cinema-api` audience is rejected.
4. Expired tokens are rejected.
5. Unknown signing-key IDs fail safely.
6. Roles and permissions map to expected authorities.
7. `401` and `403` responses follow the shared API contract.

For event-driven services, additionally verify Kafka connectivity, Outbox
publication, retry behavior, idempotent duplicate processing, and atomic local
state/processing-record transactions.

---

# Observability

The current shared baseline includes:

- Spring Boot Actuator
- Micrometer
- Prometheus endpoint support
- OpenTelemetry-compatible tracing
- Correlation identifiers

OTLP export is disabled by default:

```text
OTEL_EXPORTER_ENABLED=false
```

Prometheus, Grafana, a tracing backend, alerting, and centralized log aggregation
are not yet complete repository-managed deployment infrastructure.

Security logs and metrics must not expose access tokens, refresh tokens, client
secrets, passwords, signing private keys, or complete sensitive claims.

---

# Scaling Constraints

Stateless instances may be scaled horizontally only after multi-instance
database, Kafka, Outbox, lock, and cache behavior is verified.

Inventory scaling must preserve:

- Database-enforced atomic ShowSeat transitions.
- Pessimistic locking where currently required.
- Idempotent event processing.
- Single logical ownership of `show_seats`.

Future User Service scaling must preserve:

- One authoritative issuer value.
- Consistent registered-client and consent state.
- Shared durable refresh-token/revocation state.
- Safe access to active signing keys.
- Consistent JWK Set publication during rotation.

---

# Production Deployment Status

The repository does not yet provide a complete verified production deployment.

Not currently implemented as repository-owned operational capability:

- Production container images for all services
- Root Docker Compose topology
- Kubernetes manifests or Helm charts
- Ingress and certificate automation
- Secret-manager integration
- Automated signing-key rotation
- Multi-availability-zone deployment
- Zero-downtime rollout
- Redis or Kafka production clusters
- Automated database backup and restore
- Centralized production logging and alerting

Do not document these items as available until implementation, recovery tests,
security review, and operational verification are complete.

---

# R25 Deployment Gate

R25 identity runtime cannot be considered deployable until:

- User Service module and database migrations are implemented.
- Spring Authorization Server configuration is implemented.
- Approved grants and registered clients are tested.
- Issuer metadata and public JWK Set are stable.
- Signing private-key custody and rotation are verified.
- Access-token issuer, signature, timestamp, and audience validation pass across
  Gateway and protected services.
- Refresh-token rotation, reuse detection, revocation, and expiration pass.
- Privileged MFA and audit requirements pass.
- Standard `401` and `403` contracts pass.
- No secret or private key is committed or logged.
- Root `mvn clean verify` passes.
- Deployment and security documentation are synchronized.

R25.1 completion alone does not make User Service deployable. R25.2 documents
the contract; R25.3 and later checkpoints implement and verify it.

---

# Related Documentation

```text
docs/02_ARCHITECTURE.md
docs/03_TECHNOLOGY_STACK.md
docs/04_MODULES.md
docs/08_SECURITY.md
docs/10_ROADMAP.md
docs/11_CHANGELOG.md
docs/12_DEPENDENCY_RULES.md
docs/decisions/ADR-013-spring-authorization-server.md
```
