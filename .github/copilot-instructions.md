# Copilot / AI Agent Instructions

Purpose: give an AI coding agent the exact, repository-specific knowledge needed to be productive immediately.

Overview
- Monorepo of small Spring Boot microservices: `auth-service`, `patient-service`, `billing-service`, `analytics-service`, `api-gateway`, plus `infrastructure` and `integration-tests`.
- Services are standalone Maven projects (each has `mvnw`/`mvnw.cmd` and a `Dockerfile`). Communication uses a mix of gRPC (via protobuf), HTTP (API Gateway), Kafka, and Spring Data/Postgres.

Build & dev workflow (practical)
- Per-service builds: run the service-local wrapper. Example (Windows): `cd patient-service && mvnw.cmd -DskipTests package`.
- Run tests: `mvnw.cmd test` inside the service folder. For Linux/mac: use `./mvnw` instead of `mvnw.cmd`.
- Protobufs and gRPC are generated via the Maven protobuf plugin configured in several services (see README). Generated code appears under `target/generated-sources/protobuf`.

Key files to inspect
- Top-level guidance and version hints: [README.md](README.md)
- Service proto artifacts (examples): [patient-service/target/classes/patient_event.proto](patient-service/target/classes/patient_event.proto), [billing-service/target/classes/billing_service.proto](billing-service/target/classes/billing_service.proto)
- Local infra & AWS emulation: [infrastructure/localstack-deploy.sh](infrastructure/localstack-deploy.sh)
- API gateway config: [api-gateway/target/classes/application.yml](api-gateway/target/classes/application.yml)

Patterns & conventions (observed)
- Protobuf-first for service contracts: `.proto` files live under `src/main/proto` and are compiled with the `protobuf-maven-plugin` (see README for exact `protoc`/plugin versions). Follow existing plugin versions when adding new protos.
- Environment-driven configuration: services expect many settings via env vars (examples in [README.md](README.md)). When running containers or IDE runs, pass env vars rather than editing `application.properties` where possible.
- Per-service Docker artifacts: each service contains a `Dockerfile`; containerized runs assume linked services (Kafka, Postgres).

Integration points (what agents should be aware of)
- Kafka: env var `SPRING_KAFKA_BOOTSTRAP_SERVERS=kafka:9092` is used across services. Topic and serialization patterns use protobuf/Kafka (see `README.md` kafka notes).
- gRPC: Billing and Patient services use shared proto contracts (`billing_service.proto`). Use Maven to regenerate Java stubs rather than hand-editing generated code.
- Databases: each service uses its own Postgres instance in containers; sample `data.sql` files live under `target/classes` for initial data seeds (see `auth-service/target/classes/data.sql`).

When editing/adding code
- Keep proto changes backward-compatible where possible; update corresponding consumers' proto-generated code by running the service's maven build.
- Use the service-local `mvnw` to keep environment consistent with CI.
- Avoid editing generated sources in `target/` — always change `.proto` or Java sources and re-run the build.

Quick commands summary
- Build a single service (Windows):
  - `cd patient-service && mvnw.cmd -DskipTests package`
- Run unit tests (Windows):
  - `cd billing-service && mvnw.cmd test`
- Regenerate protobuf stubs (via Maven):
  - `cd billing-service && mvnw.cmd -DskipTests package` (plugin compiles protos as part of build)

Notes for reviewers / follow-ups
- If you need the multi-service compose workflow or CI commands, point me to the intended target (local Docker Compose or CI file) and I'll extract exact steps.
- I preserved repo-specific details from the top-level [README.md](README.md) (proto plugin versions, env var examples). If there are internal scripts, secrets, or a CI pipeline to include, tell me and I'll add them.
