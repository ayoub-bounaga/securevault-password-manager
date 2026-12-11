# SecureVault

**A microservices-based password manager built with Spring Boot, Spring Cloud, React, and PostgreSQL.**

[![CI Pipeline](https://github.com/AYOUBBNG/securevault-password-manager/actions/workflows/ci-pipeline.yml/badge.svg)](https://github.com/AYOUBBNG/securevault-password-manager/actions/workflows/ci-pipeline.yml)
![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2%20%2F%203.5-brightgreen)
![React](https://img.shields.io/badge/React-19-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Helm-326CE5)

---

SecureVault separates authentication, credential vault storage, API gateway routing, and service discovery into independent containerized services behind a React single-page application. It includes JWT authentication, TOTP two-factor authentication, password strength and reuse analysis, Prometheus and Zipkin/Tempo observability hooks, Docker Compose orchestration, Kubernetes manifests, a Helm chart, and a GitHub Actions CI/CD pipeline.

> **Status:** Active security-hardening and DevOps portfolio project. It is **not production-ready**; see [Security Architecture](#security-architecture) and [Known Limitations and Security Status](#known-limitations-and-security-status) before deploying outside a local lab.

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Architecture Overview](#architecture-overview)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [Prerequisites](#prerequisites)
- [Configuration and Environment Variables](#configuration-and-environment-variables)
- [Running Locally](#running-locally)
- [Docker Deployment](#docker-deployment)
- [Kubernetes Deployment](#kubernetes-deployment)
- [Helm Deployment](#helm-deployment)
- [API Overview](#api-overview)
- [Security Architecture](#security-architecture)
- [Monitoring and Observability](#monitoring-and-observability)
- [CI/CD Pipeline](#cicd-pipeline)
- [Testing](#testing)
- [Project Structure](#project-structure)
- [Known Limitations and Security Status](#known-limitations-and-security-status)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## Project Overview

SecureVault manages user accounts and stored service credentials across four Spring Boot microservices and two isolated PostgreSQL 15 databases:

- **Edge Routing & Identity Enforcement:** External requests enter through Spring Cloud Gateway (`gateway-service`), which validates `ACCESS` JWTs, strips untrusted client identity headers, and forwards verified user headers plus an internal gateway secret to downstream services.
- **Domain Isolation:** Account credentials and TOTP secrets live in `securevault_auth` (`auth-service`), while encrypted vault entries live in `securevault_vault` (`vault-service`).
- **Cloud-Native Packaging:** Each service ships with a multi-stage Dockerfile running as a non-root user, alongside [docker-compose.yml](docker-compose.yml), [k8s/](k8s/), [securevault-chart/](securevault-chart/), and [servicemonitor.yaml](servicemonitor.yaml).

---

## Key Features

- **Account Registration & Login:** BCrypt password hashing and HMAC-SHA256 (`HS256`) JWT generation with explicit `token_type=ACCESS` claims.
- **TOTP Two-Factor Authentication:** Google Authenticator-compatible TOTP secret generation, `otpauth://` QR URL issuance, 6-digit code verification, status inspection, and secret reset via `com.warrenstrange:googleauth`.
- **Per-User Credential Vault:** Create, list, read, update, delete, and 2FA-gated password reveal operations enforced with service-layer ownership checks (`ownerEmail`).
- **Password Hygiene Analysis:** Automatically flags weak passwords (length `< 8`, or missing uppercase, lowercase, digit, or `!@#$%^&*()`) and detects password reuse across a user's vault entries using SHA-256 digests.
- **Security Dashboard:** Aggregates total entries, weak password count, reused password count, and 2FA status.
- **Observability & Automation:** Spring Boot Actuator health probes, Micrometer Prometheus metrics (`/actuator/prometheus`), Brave/Zipkin distributed tracing configuration, and GitHub Actions CI/CD with JaCoCo and Trivy.

---

## Architecture Overview

All client requests flow through `gateway-service`, which discovers `auth-service` and `vault-service` via Netflix Eureka (`discovery-service`). Downstream services expose Actuator metrics and tracing spans to external monitoring infrastructure.

```mermaid
flowchart LR
    Client(["Browser / Client"]) -->|"HTTP :3100 (Docker) / :5173 (Dev)"| FE["React Frontend (Nginx / Vite)"]
    FE -->|"REST /api/* :8080"| GW["Gateway Service (Spring Cloud Gateway)"]
    GW <-->|"Service Registry :8761"| EUR["Discovery Service (Eureka Server)"]
    GW -->|"lb://auth-service :8081"| AUTH["Auth Service (Spring Boot + JPA)"]
    GW -->|"lb://vault-service :8082"| VAULT["Vault Service (Spring Boot + JPA)"]
    AUTH -->|"JDBC :5432"| DB_AUTH[("PostgreSQL (securevault_auth)")]
    VAULT -->|"JDBC :5432"| DB_VAULT[("PostgreSQL (securevault_vault)")]
    AUTH -.->|"Register"| EUR
    VAULT -.->|"Register"| EUR
    PROM["Prometheus (ServiceMonitor)"] -.->|"Scrape /actuator/prometheus"| EUR
    PROM -.->|"Scrape /actuator/prometheus"| GW
    PROM -.->|"Scrape /actuator/prometheus"| AUTH
    PROM -.->|"Scrape /actuator/prometheus"| VAULT
    AUTH -.->|"Zipkin Spans :9411"| TEMPO["Tempo / Tracing Collector"]
    VAULT -.->|"Zipkin Spans :9411"| TEMPO
    GW -.->|"Zipkin Spans :9411"| TEMPO
```

### Microservices & Ports

| Component | Default Port | Responsibility | Backing Store |
| :--- | :--- | :--- | :--- |
| `discovery-service` | `8761` | Netflix Eureka server for service registration and discovery. | None |
| `gateway-service` | `8080` | Reactive API Gateway routing `/api/auth/**` and `/api/vault/**`; validates JWTs, strips untrusted `X-User-*`/`X-Internal-*` headers, and injects verified identity + internal gateway secret. | None |
| `auth-service` | `8081` | User registration, BCrypt login, `ACCESS` JWT issuance, and TOTP 2FA endpoints. | `securevault_auth` |
| `vault-service` | `8082` | Ownership-enforced vault CRUD, AES encryption/decryption, weak/reuse analysis, and dashboard metrics. | `securevault_vault` |
| `frontend` | `3100` (Docker) / `5173` (Vite) | React 19 SPA with Login, Register, Dashboard, TwoFA, and Enable2FA views. | None |

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Java 17, Spring Boot (`3.2.5` for gateway/auth/vault; `3.5.8` for discovery), Spring Cloud (`2023.0.1` / `2025.0.0`), Spring Security, Spring Data JPA, Jakarta Validation |
| **Auth & Crypto** | `jjwt` `0.11.5` (`HS256`), `com.warrenstrange:googleauth` `1.5.0` (TOTP), BCrypt, Java JCE (`AES/CBC/PKCS5Padding`) |
| **Frontend** | React `19.2`, Vite (`rolldown-vite`), React Router `7.11`, Tailwind CSS `4`, Radix UI, Lucide React, Axios `1.13`, `qrcode.react`, Sonner |
| **Database** | PostgreSQL `15-alpine` (runtime), H2 in-memory database (Maven tests) |
| **Observability** | Spring Boot Actuator, Micrometer Prometheus Registry, Micrometer Tracing (Brave + Zipkin reporter), Prometheus `ServiceMonitor` |
| **Infrastructure & CI/CD** | Docker (multi-stage builds), Docker Compose, Kubernetes, Helm (`v2`), Nginx `1.25-alpine`, GitHub Actions, Maven, JaCoCo, ESLint, Trivy, GHCR |

---

## Getting Started

```bash
git clone https://github.com/AYOUBBNG/securevault-password-manager.git
cd securevault-password-manager
```

Choose either [Running Locally](#running-locally) (recommended while local `dev` profiles are pre-wired) or [Docker Deployment](#docker-deployment).

---

## Prerequisites

### Local Development
- **JDK 17** and Maven (or the included `./mvnw` / `mvnw.cmd` wrappers)
- **Node.js 20+** and **npm**
- **PostgreSQL 15** with databases `securevault_auth` and `securevault_vault`

### Container / Cluster Deployment
- **Docker** and **Docker Compose** v2+
- **kubectl** and **Helm v3+** (for Kubernetes / Helm deployment)

---

## Configuration and Environment Variables

Backend services default to the `dev` Spring profile (`SPRING_PROFILES_ACTIVE=dev`) when run directly and use `prod` in Docker and Kubernetes.

### Backend (`prod` Profile)

| Variable | Services | Purpose | Example Placeholder |
| :--- | :--- | :--- | :--- |
| `SPRING_PROFILES_ACTIVE` | All backend | Active Spring profile (`dev` or `prod`). | `prod` |
| `EUREKA_CLIENT_SERVICEURL_DEFAULTZONE` / `EUREKA_SERVER_URL` | `gateway`, `auth`, `vault` | Eureka server registration endpoint. | `http://discovery-service:8761/eureka/` |
| `SPRING_DATASOURCE_URL` / `POSTGRES_URL` | `auth`, `vault` | PostgreSQL JDBC URL. | `jdbc:postgresql://postgres-auth:5432/securevault_auth` |
| `SPRING_DATASOURCE_USERNAME` / `POSTGRES_USER` | `auth`, `vault` | PostgreSQL username. | `<db-user>` |
| `SPRING_DATASOURCE_PASSWORD` / `POSTGRES_PASSWORD` | `auth`, `vault` | PostgreSQL password. | `<strong-db-password>` |
| `JWT_SECRET` | `gateway`, `auth` | Shared HMAC-SHA256 signing key (at least 32 characters). | `<32+-char-random-jwt-secret>` |
| `JWT_EXPIRATION_MS` | `auth` | JWT lifetime in milliseconds (default: `3600000`). | `3600000` |
| `VAULT_AES_SECRET` | `vault` | Secret input hashed with SHA-256 to derive the vault AES key. | `<32+-char-random-aes-secret>` |
| `INTERNAL_GATEWAY_SECRET` | `gateway`, `auth`, `vault` | Shared secret sent in `X-Internal-Gateway-Secret` so downstream services reject direct non-gateway requests. | `<32+-char-random-internal-secret>` |

> **Security Note:** Never commit real secrets to Git. Generate unique high-entropy values (for example via `openssl rand -base64 32`) and inject them through environment files excluded from Git, Kubernetes Secrets, or an external secrets manager.

### Frontend

Defined in [frontend/.env.example](frontend/.env.example):

```env
VITE_API_GATEWAY_URL=http://localhost:8080
```

*(Note: [axios.js](frontend/src/components/api/axios.js) currently hardcodes `http://localhost:8080/api` rather than reading `import.meta.env.VITE_API_GATEWAY_URL`.)*

---

## Running Locally

### 1. Create PostgreSQL Databases

Ensure PostgreSQL is running on `localhost:5432` and create both databases:

```sql
CREATE DATABASE securevault_auth;
CREATE DATABASE securevault_vault;
```

The `dev` profile expects `postgres` credentials configured in each service's `application-dev.properties` (adjust those local properties or override them via Spring environment variables if your local database uses different credentials).

### 2. Start Backend Services (in order)

Run each service in a separate terminal:

```bash
# 1. Discovery Service (:8761)
cd backend/discovery-service && ./mvnw spring-boot:run

# 2. Auth Service (:8081)
cd backend/auth-service && ./mvnw spring-boot:run

# 3. Vault Service (:8082)
cd backend/vault-service && ./mvnw spring-boot:run

# 4. Gateway Service (:8080)
cd backend/gateway-service && ./mvnw spring-boot:run
```

*(On Windows PowerShell, replace `./mvnw` with `.\mvnw.cmd`.)*

### 3. Start the Frontend (:5173)

```bash
cd frontend
npm install
npm run dev
```

Access the application at `http://localhost:5173`. This matches the default CORS origin in [gateway-service application.yml](backend/gateway-service/src/main/resources/application.yml).

---

## Docker Deployment

[docker-compose.yml](docker-compose.yml) defines all seven containers (`postgres-auth`, `postgres-vault`, `discovery-service`, `auth-service`, `vault-service`, `gateway-service`, and `frontend`) on a `securevault-net` bridge network with named PostgreSQL volumes (`postgres_auth_data`, `postgres_vault_data`) and service health checks.

```bash
docker compose up -d --build
```

Verify container status and Actuator health endpoints:

```bash
docker compose ps
curl http://localhost:8761/actuator/health
curl http://localhost:8080/actuator/health
curl http://localhost:8081/actuator/health
curl http://localhost:8082/actuator/health
```

Stop containers while keeping database volumes:

```bash
docker compose down
```

### Exposed Docker Ports

| Service | Host URL / Port | Container Port |
| :--- | :--- | :--- |
| Frontend (Nginx) | `http://localhost:3100` | `80` |
| API Gateway | `http://localhost:8080` | `8080` |
| Eureka Dashboard | `http://localhost:8761` | `8761` |
| Auth Service | `http://localhost:8081` | `8081` |
| Vault Service | `http://localhost:8082` | `8082` |
| PostgreSQL Auth | `localhost:5432` | `5432` |
| PostgreSQL Vault | `localhost:5433` | `5432` |

> **Important Deployment Notes:**
> 1. `gateway-service`, `auth-service`, and `vault-service` run with `SPRING_PROFILES_ACTIVE=prod` inside Docker Compose and now require `INTERNAL_GATEWAY_SECRET` to be set. Because [docker-compose.yml](docker-compose.yml) has not yet been updated to pass `INTERNAL_GATEWAY_SECRET`, provide it via an override/environment configuration before starting the stack.
> 2. [gateway-service application.yml](backend/gateway-service/src/main/resources/application.yml) currently permits CORS only from `http://localhost:5173`, so browser requests from `http://localhost:3100` will be blocked by CORS unless `http://localhost:3100` is added to `allowedOrigins`.

---

## Kubernetes Deployment

Raw Kubernetes manifests live in [k8s/](k8s/) targeting the `securevault-prod` namespace:

```bash
kubectl apply -f k8s/
```

| Manifest(s) | Resources Provisioned |
| :--- | :--- |
| `01-namespace.yaml` | `securevault-prod` Namespace |
| `02-configmap.yaml`, `03-secrets.yaml` | ConfigMap (`EUREKA_CLIENT_SERVICEURL_DEFAULTZONE`, `SPRING_PROFILES_ACTIVE=prod`, DB hosts/names) and Secrets (`POSTGRES_*`, `JWT_SECRET`, `VAULT_AES_SECRET`) |
| `04-postgres-auth-statefulset.yaml`, `04-postgres-vault-statefulset.yaml` | PostgreSQL 15 StatefulSets (`10Gi` PVCs) and headless Services |
| `05-*-deployment.yaml` | Deployments (`ClusterIP` Services, TCP probes, resource limits) for `discovery-service`, `gateway-service`, `auth-service`, `vault-service`, and `frontend` |
| `06-ingress.yaml` | NGINX Ingress (`app.securevault.com` -> `frontend:80`, `api.securevault.com` -> `gateway-service:8080`) |
| `07-hpa.yaml` | HorizontalPodAutoscalers for `auth-service` (`2-8`), `gateway-service` (`2-10`), and `vault-service` (`2-8`) |

> **Pre-Deployment Check:** Replace placeholder values in `k8s/03-secrets.yaml` (or supply secrets externally) and ensure `INTERNAL_GATEWAY_SECRET` is injected into `gateway-service`, `auth-service`, and `vault-service`.

---

## Helm Deployment

A Helm v2 chart is provided in [securevault-chart/](securevault-chart/) (`version: 1.0.0`, `appVersion: "1.0.0"`):

```bash
# Default values (dev settings: app.securevault.local / api.securevault.local)
helm install securevault ./securevault-chart -n securevault-prod --create-namespace

# Production values (higher replica counts, 20Gi PVCs, app.securevault.com / api.securevault.com)
helm install securevault ./securevault-chart -f ./securevault-chart/values-prod.yaml -n securevault-prod --create-namespace
```

Template rendering previews are included at `securevault-chart/output-default.yaml` and `securevault-chart/output-prod.yaml`. As with the raw manifests, update secret templates/values and add `INTERNAL_GATEWAY_SECRET` before deploying to a cluster.

---

## API Overview

All external requests pass through `gateway-service` (`http://localhost:8080`). Protected routes require `Authorization: Bearer <access_jwt>`.

### Authentication (`/api/auth`)

| Method | Endpoint | Auth Required | Behavior |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public | Registers a user with BCrypt-hashed password (`email`, `password`). |
| `POST` | `/api/auth/login` | Public | Validates credentials; returns `{"token": "..."}` (`token_type=ACCESS`), or `403` `{"message": "2FA_REQUIRED"}` when 2FA is enabled. |
| `GET` | `/api/auth/2fa/status` | `ACCESS` JWT | Returns `{"configured": boolean, "enabled": boolean}`. |
| `POST` | `/api/auth/2fa/enable` | `ACCESS` JWT | Generates a TOTP secret and returns `{"qrCodeUrl": "otpauth://..."}`. |
| `POST` | `/api/auth/2fa/verify` | `ACCESS` JWT | Verifies 6-digit TOTP `code`, marks 2FA enabled, and returns a new JWT with `2fa=true`. |
| `POST` | `/api/auth/2fa/reset` | `ACCESS` JWT | Rotates TOTP secret when 2FA is enabled. |

### Vault (`/api/vault`)

| Method | Endpoint | Auth Required | Behavior |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/vault` | `ACCESS` JWT | Creates a new entry (`201 Created`) using `VaultEntryRequest` (`serviceName`, `username`, `password` / `@JsonAlias("encryptedPassword")`). Ignores client `id`/`ownerEmail`. Returns `VaultEntryResponse`. |
| `GET` | `/api/vault/my` | `ACCESS` JWT | Lists the authenticated user's entries as `VaultEntryResponse[]` (never returns ciphertext or `ownerEmail`). |
| `GET` | `/api/vault/{id}` | `ACCESS` JWT | Returns a single owned entry as `VaultEntryResponse` (`403` if owned by another user, `404` if missing). |
| `PUT` | `/api/vault/{id}` | `ACCESS` JWT | Updates an owned entry and re-runs strength/reuse analysis (`403` if owned by another user, `404` if missing). |
| `GET` | `/api/vault/{id}/reveal` | `ACCESS` JWT + `2fa=true` | Decrypts and returns the plaintext password only if `2fa=true` and `ownerEmail` matches (`403` otherwise). |
| `GET` | `/api/vault/dashboard` | `ACCESS` JWT | Returns `{"totalPasswords", "weakPasswords", "reusedPasswords", "twoFactorEnabled"}` for the authenticated user. |
| `DELETE` | `/api/vault/{id}` | `ACCESS` JWT | Deletes an owned entry (`403` if owned by another user, `404` if missing). |

*(The legacy `/api/vault/debug-headers` endpoint has been removed.)*

---

## Security Architecture

### Implemented and Verified Controls

- **Unified Gateway Security & Header Sanitization:** A single WebFlux `SecurityWebFilterChain` enforces authentication on all routes except `/api/auth/register`, `/api/auth/login`, `/actuator/health/**`, `/actuator/info`, and `OPTIONS /**`. `HeaderSanitizationWebFilter` (`HIGHEST_PRECEDENCE`) strips all client-supplied `X-User-*` and `X-Internal-*` headers before security filters run.
- **Strict JWT Validation:** `gateway-service` verifies HS256 signatures, expiration, non-blank subject, and `token_type=ACCESS` in a single parse pass, injecting `X-User-Email` and `X-User-2FA` only after validation succeeds and returning JSON `401`/`403` responses without logging raw tokens.
- **Downstream Origin Protection:** `InternalGatewayAuthFilter` in `auth-service` and `vault-service` validates `X-Internal-Gateway-Secret` with constant-time comparison (`MessageDigest.isEqual`), blocking direct non-gateway `/api/**` calls with `403 Forbidden`. `GatewayIdentityFilter` populates `SecurityContextHolder` from verified gateway headers (`401` if missing).
- **Vault IDOR, Mass-Assignment & Data-Exposure Prevention:** `VaultService` enforces `ownerEmail` ownership across `getEntry`, `updateEntry`, `deleteOwnEntry`, and `revealPassword`; `VaultEntryRequest` / `VaultEntryResponse` prevent ID/owner tampering and omit `encryptedPassword` and `ownerEmail`; `VaultExceptionHandler` returns sanitized JSON errors without stack traces.
- **Password Hashing & TOTP:** User passwords are stored with BCrypt; TOTP secrets are generated and verified via `GoogleAuthenticator`.

### Implemented, Not Yet End-to-End Cluster Verified

- Security controls are verified through Spring Boot integration and MockMvc/WebTestClient test suites (using H2 and an embedded mock HTTP server for gateway routing). Live multi-container Docker Compose, Kubernetes, Helm, Prometheus scraping, and Tempo tracing have not been verified end-to-end after the latest security updates.
- `PUT /api/vault/{id}` is implemented and tested in `vault-service`, while the React `Dashboard` currently exposes create, list, reveal, and delete actions only.

---

## Monitoring and Observability

- **Spring Boot Actuator:** All four backend services expose `/actuator/health`, `/actuator/info`, `/actuator/prometheus`, and `/actuator/metrics` with Kubernetes health probes enabled (`management.endpoint.health.probes.enabled=true`). On `auth-service` and `vault-service`, `/actuator/health/**`, `/actuator/info`, and `/actuator/prometheus` are permitted for probes and scraping; on `gateway-service`, `/actuator/health/**` and `/actuator/info` are public.
- **Prometheus:** [servicemonitor.yaml](servicemonitor.yaml) configures a Prometheus Operator `ServiceMonitor` in the `monitoring` namespace scraping `/actuator/prometheus` every `15s` across `securevault-prod` backend services.
- **Distributed Tracing:** `micrometer-tracing-bridge-brave` and `zipkin-reporter-brave` are configured in all four backend services with `sampling.probability=1.0`, targeting `http://tempo.monitoring.svc.cluster.local:9411/api/v2/spans`.

---

## CI/CD Pipeline

[.github/workflows/ci-pipeline.yml](.github/workflows/ci-pipeline.yml) triggers on pushes and pull requests to `main` and `develop`:

- **`backend-ci` (matrix: `discovery-service`, `gateway-service`, `auth-service`, `vault-service`):**
  - Sets up JDK 17 (Temurin) with Maven caching and runs `mvn clean test jacoco:report`.
  - Runs Trivy filesystem scans (`severity: CRITICAL,HIGH`, currently configured with `exit-code: '0'`).
  - On push to `main`, builds and pushes multi-tag Docker images (`latest` and `${{ github.sha }}`) to `ghcr.io/<owner>/securevault/<service>`.
- **`frontend-ci`:**
  - Sets up Node.js 20 with npm caching and runs `npm ci`, `npm run lint --if-present`, and `npm run build`.
  - Runs Trivy filesystem scans (`severity: CRITICAL,HIGH`, `exit-code: '0'`).
  - On push to `main`, builds and pushes `ghcr.io/<owner>/securevault-frontend` to GHCR.

---

## Testing

### Backend Maven Suites

Run tests for each service (using the `test` profile with H2 in-memory storage):

```bash
cd backend/discovery-service && ./mvnw clean test
cd backend/auth-service && ./mvnw clean test
cd backend/vault-service && ./mvnw clean test
cd backend/gateway-service && ./mvnw clean test
```

Verified backend test results in the current workspace:

| Service | Scope Covered | Result |
| :--- | :--- | :--- |
| `discovery-service` | Spring Boot context load (`1` test) | `1/1` passed |
| `auth-service` | Context load, direct access `403` rejection, missing identity `401`, register/login `ACCESS` JWT claim check, authenticated `/2fa/status` (`6` tests) | `6/6` passed |
| `gateway-service` | Context load, valid `ACCESS` JWT header injection + forged header stripping, invalid/malformed/expired/wrong-type JWT `401`, protected `/2fa/*` `401`, public login/register sanitization (`9` tests) | `9/9` passed |
| `vault-service` | Unit tests, MockMvc controller tests, direct access `403`/missing identity `401`, cross-user IDOR (`GET`/`PUT`/`DELETE`/`reveal`) `403`, mass-assignment prevention, DTO sanitization, `/debug-headers` removal (`16` tests) | `16/16` passed |

### Frontend Lint & Production Build

```bash
cd frontend
npm ci
npm run lint
npm run build
```

*(Note: Frontend `npm run lint` and `npm run build` have not been executed in the current verification cycle.)*

---

## Project Structure

```text
securevault-password-manager/
├── .github/workflows/
│   └── ci-pipeline.yml                  # GitHub Actions CI/CD (Maven, Vite, Trivy, GHCR)
├── backend/
│   ├── discovery-service/               # Eureka registry (port 8761)
│   ├── gateway-service/                 # Reactive Spring Cloud Gateway, JWT & header filters (port 8080)
│   ├── auth-service/                    # Auth, BCrypt, JWT issuance, TOTP 2FA (port 8081)
│   ├── vault-service/                   # Ownership-enforced vault CRUD, DTOs, AES encryption (port 8082)
│   └── docs/step1-report.md             # Initial DevOps setup notes
├── frontend/
│   ├── src/
│   │   ├── components/api/axios.js      # Axios client & request interceptor
│   │   ├── components/pages/            # Login, Register, Dashboard, TwoFA, Enable2FA
│   │   ├── components/ui/               # Radix UI + Tailwind primitives
│   │   └── routes/PrivateRoute.jsx      # Client-side route guard
│   ├── Dockerfile                       # Multi-stage Node 20 -> Nginx 1.25 build
│   ├── nginx.conf                       # SPA routing & gzip config
│   └── .env.example                     # Frontend API gateway URL template
├── k8s/                                 # Raw Kubernetes manifests (NS, STS, Deployments, Ingress, HPA)
├── securevault-chart/                   # Helm v2 chart (Chart.yaml, values.yaml, values-prod.yaml, templates/)
├── docker-compose.yml                   # Local 7-container orchestration
└── servicemonitor.yaml                  # Prometheus Operator ServiceMonitor
```

---

## Known Limitations and Security Status

1. **Legacy Vault Encryption (`AesUtil.java`):** Passwords are encrypted using `AES/CBC/PKCS5Padding` with a static all-zero 16-byte IV and a 128-bit key (`Arrays.copyOf(SHA-256(vault.aes.secret), 16)`), lacking random nonces and ciphertext authentication (`AES-256-GCM`).
2. **Legacy 2FA Login Flow:** When 2FA is enabled on an account, `POST /api/auth/login` still returns `403` `{"message": "2FA_REQUIRED"}` without issuing a short-lived `PRE_AUTH_2FA` challenge token. Because the Gateway now requires an `ACCESS` JWT on `/api/auth/2fa/verify` and strips client `X-User-Email` headers, login-time 2FA verification is currently blocked until the two-stage challenge flow is implemented (authenticated 2FA setup/verification in the dashboard works).
3. **Secrets & Deployment Config Gaps:** `docker-compose.yml`, `application-dev.properties`, `k8s/03-secrets.yaml`, and `securevault-chart/templates/secret.yaml` contain sample credentials/secrets and have not yet been wired with `INTERNAL_GATEWAY_SECRET` or external secret injection.
4. **CORS & Hardcoded Frontend API URL:** Gateway CORS allows only `http://localhost:5173` (blocking Dockerized frontend on `:3100`), and `frontend/src/components/api/axios.js` hardcodes `http://localhost:8080/api` instead of `VITE_API_GATEWAY_URL` while still attaching `X-User-Email` / `X-User-2FA` headers from `localStorage`.
5. **Email Case Sensitivity:** `VaultService` lowercases `X-User-Email` during queries while `AuthService` stores registration emails as submitted; pre-existing mixed-case email records would not match `findByOwnerEmail`.
6. **Non-Blocking Trivy Gate:** CI security scans run with `exit-code: '0'` and do not fail builds on `CRITICAL`/`HIGH` vulnerabilities.
7. **Non-Numeric Vault Paths Return `400`:** Unmapped non-numeric paths under `/api/vault/*` (such as `/api/vault/debug-headers`) match `/{id}` and return `400 Bad Request` via `MethodArgumentTypeMismatchException` rather than `404 Not Found`.

---

## Roadmap

- **Encryption Upgrade:** Migrate `vault-service` from static-IV `AES/CBC` to `AES-256-GCM` with per-entry `SecureRandom` 12-byte nonces, versioned ciphertext envelopes, and non-destructive backward-compatible data migration.
- **Two-Stage 2FA Challenge Flow:** Issue short-lived, replay-protected `PRE_AUTH_2FA` challenge tokens on 2FA login and update `Login.jsx` / `AuthController`.
- **Secrets Management & Infra Hardening:** Remove sample secrets from Compose/K8s/Helm, add root `.env.example`, wire `INTERNAL_GATEWAY_SECRET`, and constrain `/{id:\d+}` routes.
- **CORS, Frontend Env & CI Policy:** Parameterize `CORS_ALLOWED_ORIGINS`, wire `axios.js` to `VITE_API_GATEWAY_URL`, and enforce blocking Trivy policies in GitHub Actions.

---

## Contributing

1. Fork the repository and create a feature branch from `develop` (`git checkout -b feature/<name>`).
2. Run relevant Maven (`./mvnw clean test`) and frontend (`npm run lint && npm run build`) checks before opening a pull request.
3. Open a pull request targeting `develop`; avoid committing secrets, build artifacts (`target/`, `dist/`), or local `.env` files.

---

## License

No `LICENSE` file is currently present in this repository. All rights reserved by the author until an explicit license is added.
