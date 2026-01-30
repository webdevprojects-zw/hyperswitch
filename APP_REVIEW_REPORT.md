# Hyperswitch Application Review Report

**Date:** 2026-01-30
**Scope:** Full codebase architecture, design patterns, security, infrastructure, and operational review
**Version Analyzed:** 2026.01.30.0

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Project Overview](#2-project-overview)
3. [Architecture & System Design](#3-architecture--system-design)
4. [API Layer & Request Flow](#4-api-layer--request-flow)
5. [Payment Connector Integration](#5-payment-connector-integration)
6. [Database & Storage Layer](#6-database--storage-layer)
7. [Security & Authentication](#7-security--authentication)
8. [Observability & Monitoring](#8-observability--monitoring)
9. [Deployment & Infrastructure](#9-deployment--infrastructure)
10. [CI/CD Pipeline](#10-cicd-pipeline)
11. [Testing Strategy](#11-testing-strategy)
12. [Key Strengths](#12-key-strengths)
13. [Areas for Consideration](#13-areas-for-consideration)
14. [Appendix: File Reference Map](#14-appendix-file-reference-map)

---

## 1. Executive Summary

Hyperswitch is an **open-source, composable payment infrastructure platform** written in Rust. It acts as a unified payment orchestration layer, abstracting away the differences between **139+ payment connectors/processors** (Stripe, Adyen, PayPal, Checkout.com, etc.) behind a single, consistent API.

**Key characteristics:**

- **Language:** Rust (Edition 2021, MSRV 1.85.0)
- **License:** Apache 2.0
- **Web Framework:** Actix-web 4.x with Tokio async runtime
- **Database:** PostgreSQL (via Diesel 2.x ORM) + Redis (via Fred client)
- **Workspace:** 41 modular Rust crates in a Cargo workspace
- **Binaries:** Router (API server), Scheduler (background jobs), Drainer (KV operations)
- **API Versions:** v1 (stable) and v2 (next-generation), feature-gated at compile time

The application demonstrates production-grade engineering with enterprise-level security (AES-256-GCM encryption, RBAC, BLAKE3 API key hashing), sophisticated multi-layer caching, multi-tenant support, and comprehensive observability through OpenTelemetry, Prometheus, Grafana, Loki, and Tempo.

---

## 2. Project Overview

### 2.1 Purpose

Hyperswitch solves the problem of payment processor fragmentation. Rather than integrating individually with each payment gateway, merchants integrate once with Hyperswitch and gain access to 139+ connectors through a unified API. The platform handles:

- Payment authorization, capture, void, and refund operations
- Dynamic routing between connectors based on configurable rules
- Payment method tokenization and secure storage
- Webhook normalization from all connectors
- Recurring payments and mandates
- Fraud risk management (FRM)
- Dispute/chargeback handling
- Payout operations
- Analytics and reporting

### 2.2 Directory Structure

```
hyperswitch/
├── crates/                      # 41 Rust workspace crates
│   ├── router/                  # Main application (API server + scheduler)
│   ├── hyperswitch_connectors/  # 139+ payment connector implementations
│   ├── hyperswitch_interfaces/  # Connector abstraction traits
│   ├── hyperswitch_domain_models/ # Core business domain types
│   ├── api_models/              # API request/response models
│   ├── diesel_models/           # Database ORM models (114 files)
│   ├── storage_impl/            # Storage abstraction layer
│   ├── redis_interface/         # Redis client interface
│   ├── common_utils/            # Shared utilities and crypto
│   ├── common_enums/            # Shared enumerations
│   ├── masking/                 # Data masking/redaction
│   ├── analytics/               # OLAP analytics
│   ├── scheduler/               # Background job processing
│   ├── euclid/                  # DSL for routing rules
│   ├── payment_methods/         # Payment method handling
│   ├── external_services/       # Third-party service integrations
│   └── [27 more crates]        # Specialized functionality
├── migrations/                  # 432 database migration sets
├── config/                      # TOML/YAML configuration files
├── docker/                      # Docker build files
├── .github/workflows/           # 21 CI/CD workflow files
├── cypress-tests/               # E2E test suites
├── loadtest/                    # k6 load testing
├── monitoring/                  # Grafana/Prometheus/Loki configs
├── scripts/                     # Setup and utility scripts
├── connector-template/          # Template for new connector implementations
├── proto/                       # Protocol buffer definitions
└── postman/                     # API collections
```

### 2.3 Build System

| Tool | Purpose |
|------|---------|
| **Cargo** | Primary build system (workspace with resolver v2) |
| **Makefile** | Development tasks (check, build, test, clippy, fmt) |
| **justfile** | Alternative build recipes |
| **Docker** | Multi-stage containerization |
| **Nix** | Reproducible builds via `flake.nix` |

### 2.4 Binary Outputs

| Binary | Entry Point | Purpose |
|--------|------------|---------|
| `router` | `crates/router/src/bin/router.rs` | Main HTTP API server (port 8080) |
| `scheduler` | `crates/router/src/bin/scheduler.rs` | Background job processing (producer/consumer) |
| `drainer` | `crates/drainer/` | Redis-to-database synchronization |

---

## 3. Architecture & System Design

### 3.1 High-Level Architecture

```
                    ┌─────────────────────────────────┐
                    │         Client / Merchant        │
                    └──────────────┬──────────────────┘
                                   │ HTTPS
                    ┌──────────────▼──────────────────┐
                    │     Actix-Web HTTP Server        │
                    │   (Middleware Stack + Routing)    │
                    └──────────────┬──────────────────┘
                                   │
              ┌────────────────────┼─────────────────────┐
              │                    │                      │
    ┌─────────▼────────┐ ┌────────▼────────┐  ┌─────────▼────────┐
    │  Authentication   │ │  Core Business  │  │    Connector      │
    │  & Authorization  │ │    Logic        │  │    Selection      │
    │  (API Key/JWT/    │ │  (Operations    │  │    (Routing       │
    │   RBAC)           │ │   Pattern)      │  │     Rules/DSL)    │
    └─────────┬────────┘ └────────┬────────┘  └─────────┬────────┘
              │                    │                      │
              │           ┌───────▼────────┐             │
              │           │  Domain Models  │             │
              │           │  & Transformers │             │
              │           └───────┬────────┘             │
              │                    │                      │
    ┌─────────▼────────────────────▼──────────────────────▼────────┐
    │                    Storage Abstraction Layer                   │
    │  ┌──────────┐  ┌──────────┐  ┌──────────────┐               │
    │  │PostgreSQL │  │  Redis   │  │  KV Store    │               │
    │  │ (Diesel)  │  │  (Fred)  │  │  (Hybrid)    │               │
    │  └──────────┘  └──────────┘  └──────────────┘               │
    └──────────────────────────────────────────────────────────────┘
              │                    │                      │
    ┌─────────▼────────┐ ┌────────▼────────┐  ┌─────────▼────────┐
    │  139+ Payment     │ │   Webhook       │  │   Background     │
    │  Connectors       │ │   Processing    │  │   Scheduler      │
    │  (Stripe, Adyen,  │ │   (Incoming &   │  │   (Producer/     │
    │   PayPal, etc.)   │ │    Outgoing)    │  │    Consumer)     │
    └──────────────────┘ └─────────────────┘  └──────────────────┘
```

### 3.2 Crate Dependency Architecture

The workspace is organized into layered crates with clear dependency boundaries:

**Layer 1 - Foundation:**
- `common_enums`, `common_types`, `common_utils`, `masking` - Shared primitives
- `router_env` - Environment/logging setup
- `router_derive` - Procedural macros

**Layer 2 - Interfaces:**
- `hyperswitch_interfaces` - Connector trait definitions
- `api_models` - API request/response types
- `hyperswitch_domain_models` - Business domain types

**Layer 3 - Implementation:**
- `hyperswitch_connectors` - 139+ connector implementations
- `diesel_models` - Database models (114 files)
- `storage_impl` - Storage abstraction
- `redis_interface` - Redis integration

**Layer 4 - Application:**
- `router` - Main application, orchestration
- `analytics` - OLAP analytics
- `scheduler` - Background processing

### 3.3 Multi-Tenancy

The application supports full multi-tenancy with:

- **Tenant-specific database connections:** Separate `stores` per `TenantId`
- **Tenant-scoped API keys and JWT tokens:** `tenant_id` embedded in tokens
- **Cross-tenant validation:** Prevents token reuse across tenants
- **Separate accounts databases:** Independent account storage per tenant

### 3.4 Feature Flag System

Feature flags are implemented at compile time via Cargo features:

| Category | Flags |
|----------|-------|
| **API Version** | `v1` (stable), `v2` (next-gen) — mutually exclusive |
| **Database** | `oltp`, `olap`, `kv_store` |
| **Connectors** | `stripe`, `dummy_connector`, individual connector flags |
| **Security** | `encryption_service`, `keymanager_mtls`, `tls` |
| **Processing** | `payouts`, `payout_retry`, `retry`, `frm`, `partial-auth` |
| **Advanced** | `dynamic_routing`, `revenue_recovery`, `tokenization_v2` |
| **Observability** | `vergen` (build metadata) |

---

## 4. API Layer & Request Flow

### 4.1 Middleware Stack

Requests pass through the following middleware chain (in order):

1. **`default_response_headers()`** - Security headers (HSTS, etc.)
2. **`ErrorHandlers`** - HTTP 404/405 error handling
3. **`RequestResponseMetrics`** - Request count/duration tracking
4. **`LogSpanInitializer`** - Distributed trace span creation
5. **`TracingLogger`** - Request logging
6. **`RequestIdentifier`** - Request ID extraction/assignment
7. **`Http400RequestDetailsLogger`** - Bad request detail logging
8. **`AddAcceptLanguageHeader`** - Locale handling

### 4.2 Route Organization

Routes are organized by domain using Actix-web `Scope` pattern:

**Payment Operations:**
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/v2/payments/create-intent` | Create payment intent |
| POST | `/v2/payments/` | Create and confirm payment |
| GET | `/v2/payments/list` | List payments |
| GET | `/v2/payments/{id}` | Get payment status |
| POST | `/v2/payments/{id}/confirm-intent` | Confirm payment |
| POST | `/v2/payments/{id}/capture` | Capture payment |
| POST | `/v2/payments/{id}/cancel` | Cancel payment |

**Other Domains:**
- `/customers` - Customer CRUD operations
- `/payment_methods` - Payment method management
- `/refunds` - Refund operations
- `/mandates` - Recurring payment setup
- `/webhooks` - Incoming webhook handling
- `/connectors` - Connector configuration
- `/routing` - Dynamic routing rules
- `/admin` - Administrative operations
- `/users` - User management
- `/api_keys` - API key management
- `/analytics` - Analytics queries
- `/health` - Health check endpoint

### 4.3 Complete Request Flow

```
HTTP Request
    │
    ▼
[1. Middleware Stack] — Headers, metrics, tracing, request ID
    │
    ▼
[2. Route Handler] — Extract body, validate headers
    │
    ▼
[3. Authentication] — API key (BLAKE3 hash) or JWT verification
    │
    ▼
[4. Authorization] — RBAC permission check (resource + scope)
    │
    ▼
[5. Session State] — Tenant-specific DB connection, merchant config
    │
    ▼
[6. Core Operation] — Type-safe operation execution
    │
    ├──► [6a. Pre-tasks] — Customer validation, payment method handling
    │
    ├──► [6b. Connector Selection] — Routing algorithm execution
    │         ├─ Static routing (single, priority, volume split)
    │         └─ Dynamic routing (Euclid DSL-based rules)
    │
    ├──► [6c. Request Transform] — Generic → Connector-specific format
    │
    ├──► [6d. Connector Call] — HTTP request to payment processor
    │
    ├──► [6e. Response Transform] — Connector-specific → Generic format
    │
    └──► [6f. Post-processing] — Database update, events, webhooks
    │
    ▼
[7. API Response] — Serialized JSON response
```

### 4.4 Type-Safe Operation Pattern

The core business logic uses a type-safe operation pattern with phantom types:

```rust
pub trait Operation<F, R, Q>: Send {
    async fn execute_pretasks(...) -> Result<...>
    async fn get_connector(...) -> Result<String>
    async fn build_request(...) -> Result<Request>
    async fn execute_postprocessing(...) -> Result<Response>
    fn validate_request(...) -> Result<()>
}

// Concrete operations:
PaymentCreate, PaymentConfirm, PaymentCapture, PaymentVoid, PaymentSync
```

### 4.5 State Management

| State Object | Scope | Contents |
|-------------|-------|----------|
| **AppState** | Global (singleton) | Database pools, API clients, config, event handlers |
| **SessionState** | Per-request | Tenant DB connections, request ID, locale, config snapshot |
| **ReqState** | Per-request | Event tracking context |

---

## 5. Payment Connector Integration

### 5.1 Connector Count & Categories

Hyperswitch supports **139+ payment connectors** across categories:

| Category | Examples |
|----------|----------|
| **Major Gateways** | Stripe, Adyen, PayPal, Checkout.com, Braintree |
| **Card Networks** | Visa, Mastercard, American Express, Discover |
| **Banks** | CyberSource, Authorize.net, Bank of America |
| **BNPL** | Klarna, Affirm, Afterpay/Clearpay |
| **Digital Wallets** | Amazon Pay, Apple Pay, Google Pay |
| **Regional** | Razorpay, Payu, Paystack, Mollie, Worldpay |
| **Crypto** | BitPay, Coinbase, Coingate |
| **Payouts** | Rapyd, Wise, Hyperwallet |

### 5.2 Connector Trait Architecture

```
Connector (Master trait)
├── ConnectorCommon — id(), base_url(), auth_header(), error_response()
├── ConnectorCommonExt — build_headers()
├── ConnectorValidation — validate payment/mandate/sync requests
├── Payment — Authorization, Capture, Void, Sync, Session
│   ├── PaymentAuthorize
│   ├── PaymentCapture
│   ├── PaymentVoid
│   ├── PaymentSync
│   ├── MandateSetup
│   └── [11+ more payment sub-traits]
├── Refund — Execute, Sync
├── Dispute — Accept, Defend, SubmitEvidence
├── IncomingWebhook — Signature verification, body parsing
├── Payouts — Create, Sync, Cancel
├── FraudCheck — Transaction, Checkout, RecordReturn
├── ExternalAuthentication — 3DS enrollment, authentication
├── TaxCalculation — Tax computation
└── Subscriptions — Subscription management
```

### 5.3 Connector Integration Interface

Each connector implements `ConnectorIntegration<Flow, Request, Response>`:

```rust
impl ConnectorIntegration<Authorize, PaymentsAuthorizeRequestData, PaymentsResponseData>
    for Stripe
{
    fn get_url(...) -> String           // API endpoint URL
    fn get_headers(...) -> Vec<Header>  // Auth + content headers
    fn get_request_body(...) -> Body    // Serialized request
    fn handle_response(...) -> Result   // Parse success response
    fn get_error_response(...) -> Error // Parse error response
}
```

### 5.4 Request Transformation Pipeline

```
Generic PaymentRequest (Hyperswitch format)
    │
    ▼
[Connector Transformer Module]
    ├─ Extract connector-specific fields
    ├─ Map enums (PaymentMethod → connector format)
    ├─ Convert amounts (major → minor units via AmountConvertor)
    └─ Build connector-specific request struct
    │
    ▼
Connector-Specific Request (e.g., StripePaymentIntentRequest)
    │
    ▼
[HTTP Request Building]
    ├─ URL construction from base_url + path
    ├─ Authentication headers (Bearer, Basic, Custom)
    └─ Body serialization (JSON or form-encoded)
    │
    ▼
[HTTP Call via reqwest]
    │
    ▼
[Response Parsing]
    ├─ Deserialize connector JSON
    ├─ Extract status, transaction ID, errors
    └─ Map to standard PaymentResponse
```

### 5.5 Connector Routing

The routing system supports multiple strategies:

| Strategy | Description |
|----------|-------------|
| **Single** | Fixed single connector |
| **Priority** | Sequential list with fallback |
| **VolumeSplit** | Traffic percentage distribution |
| **Advanced** | DSL-based dynamic routing via Euclid engine |

Routing decisions consider:
- Payment method type and currency
- Merchant connector configuration
- Active/inactive connector status
- Feature support matrix (3DS, mandates, capture methods)
- Dynamic performance metrics (success rates)

### 5.6 Adding New Connectors

A `connector-template/` directory provides boilerplate for new implementations:
- Module structure with all required trait implementations
- Request/response transformer stubs
- Amount conversion utilities
- Test framework integration

---

## 6. Database & Storage Layer

### 6.1 Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Primary DB** | PostgreSQL | Transactional data storage |
| **ORM** | Diesel 2.2.10 | Type-safe query building |
| **Async Bridge** | async-bb8-diesel | Async connection pooling |
| **Cache** | Redis (Fred 7.1.2) | Session/data caching |
| **In-Memory Cache** | Moka | Application-level caching |

### 6.2 Database Architecture

**Connection Pools:**
- **Master Pool** — Write operations and primary reads
- **Replica Pool** — Read-only operations (OLAP queries)
- **Accounts Master Pool** — Tenant account data writes
- **Accounts Replica Pool** — Tenant account data reads

**Key Database Tables (114 model files):**

| Domain | Models |
|--------|--------|
| **Payments** | `payment_intent`, `payment_attempt`, `payment_method`, `payment_methods_session` |
| **Customers** | `customers`, `address` |
| **Business** | `merchant_account`, `merchant_connector_account`, `business_profile` |
| **Transactions** | `refund`, `mandate`, `dispute`, `capture` |
| **Infrastructure** | `api_keys`, `webhook_events`, `process_tracker` |
| **Users** | `user`, `user_role`, `user_authentication_method` |
| **Config** | `configs`, `routing_algorithm`, `merchant_key_store` |

**Migrations:** 432 timestamped SQL migration sets in `/migrations/`

### 6.3 Storage Abstraction

```rust
pub trait StorageInterface:
    + PaymentIntentInterface       // Payment intent CRUD
    + PaymentAttemptInterface      // Payment attempt tracking
    + PaymentMethodInterface       // Tokenized payment methods
    + RefundInterface              // Refund records
    + MandateInterface             // Recurring payment mandates
    + CustomerInterface            // Customer data
    + MerchantAccountInterface     // Merchant configuration
    + MerchantConnectorAccountInterface // Connector credentials
    + EventInterface               // Event logs
    + DisputeInterface             // Dispute tracking
    + SchedulerInterface           // Background job scheduling
    // ... 20+ more trait implementations
```

**Store Types:**
| Type | Description |
|------|-------------|
| `Store` | Single database (master only) |
| `ReplicaStore` | Master + replica with read/write splitting |
| `RouterStore<T>` | Adds Redis caching and encryption |
| `KVRouterStore<T>` | Hybrid Redis/database storage |

### 6.4 Caching Strategy (Multi-Layer)

**Layer 1 — In-Memory Cache (Moka):**

| Cache | TTL | Purpose |
|-------|-----|---------|
| `CONFIG_CACHE` | 30 min | Configuration data |
| `ACCOUNTS_CACHE` | 30 min (30 MB limit) | Account information |
| `ROUTING_CACHE` | TTL-based | Routing algorithms |
| `DECISION_MANAGER_CACHE` | TTL-based | 3DS decision rules |
| `SURCHARGE_CACHE` | TTL-based | Surcharge calculations |
| `CGRAPH_CACHE` | TTL-based | Connector graph data |
| `SUCCESS_BASED_DYNAMIC_ALGORITHM_CACHE` | TTL-based | Dynamic routing |

**Layer 2 — Redis Cache:**
- Default TTL: 300 seconds (5 minutes)
- Hash TTL: 900 seconds (15 minutes)
- Auto-pipelining enabled with max 5000 in-flight commands
- Cluster support with failover
- Pub/Sub for cross-instance cache invalidation (channel: `hyperswitch_invalidate`)

**Layer 3 — KV Store (Hybrid Storage):**
- CRC32-based hash partitioning (configurable shard count)
- Storage scheme selectable per merchant: `PostgresOnly` or `RedisKv`
- Partition keys: `MerchantIdPaymentId`, `MerchantIdCustomerId`, `MerchantIdMandateId`

---

## 7. Security & Authentication

### 7.1 Authentication Mechanisms

| Method | Use Case | Implementation |
|--------|----------|---------------|
| **API Key** | Merchant API calls | BLAKE3 keyed hash verification |
| **JWT Token** | User/dashboard auth | HS256 (HMAC-SHA256) signed tokens |
| **Basic Auth** | OIDC client auth | Credential comparison |
| **Webhook Auth** | Incoming webhooks | HMAC signature verification |

### 7.2 API Key Management

- **Generation:** Cryptographically secure random strings with environment prefix
- **Storage:** Only BLAKE3 keyed hashes stored (never plaintext)
- **Verification:** Per-request hash computation and database lookup
- **Expiration:** Optional expiry dates with email reminder notifications
- **Rationale for BLAKE3:** Fast keyed hash (not password hash) since API keys are unique and checked per request

### 7.3 JWT Token System

| Token Type | Purpose | Expiry |
|-----------|---------|--------|
| `AuthToken` | User authentication | Configurable (default session length) |
| `SinglePurposeToken` | One-time operations | Short-lived |
| `EmbeddedToken` | Client-side operations | Configurable |

**Token payload includes:** `user_id`, `merchant_id`, `role_id`, `org_id`, `profile_id`, `tenant_id`

### 7.4 Encryption Suite

| Algorithm | Use Case |
|-----------|----------|
| **AES-256-GCM** | Primary field-level data encryption |
| **HMAC-SHA256/512** | Message signing, webhook verification |
| **BLAKE3** | API key hashing |
| **Ed25519** | Digital signatures |
| **RSA-SHA256 / RSA-PSS** | Webhook signature verification |
| **Triple DES-EDE3-CBC** | Legacy encryption support |

**Key Management Backends:**
- AWS KMS
- HashiCorp Vault
- Application-level encryption (fallback)

### 7.5 Data Masking

| Data Type | Masking Strategy | Example |
|-----------|-----------------|---------|
| Phone Number | Last 4 digits | `*****6789` |
| Email | Masked username | `***@gmail.com` |
| Card Number | First + last chars | `4**39**2` |
| IP Address | First octet only | `192.**.**.**` |
| Client Secret | Masked secret portion | `pay_xxx_secret_***` |

**Implementation:** `Secret<T, MaskingStrategy>` wrapper type prevents accidental plaintext exposure in logs/debugging. Controlled access via `PeekInterface` and `ExposeInterface` traits.

### 7.6 Role-Based Access Control (RBAC)

**Hierarchy:** Tenant → Organization → Merchant → Profile

**Permission Model:**
- **Resources:** Payment, Refund, Dispute, Customer, Mandate, Account, Connector, User, ApiKey, Analytics, Routing, etc.
- **Scopes:** Read, Write
- **Role Types:** Predefined system roles + custom merchant-created roles
- **Caching:** Role info cached in Redis with TTL matching JWT expiry

### 7.7 Defense-in-Depth Summary

```
Layer 1: Authentication (API Key / JWT / Basic / Webhook)
Layer 2: Authorization (RBAC with resource + scope permissions)
Layer 3: Data Protection (AES-256-GCM encryption, automatic masking)
Layer 4: Key Management (AWS KMS / HashiCorp Vault / application-level)
Layer 5: Tenant Isolation (cross-tenant token validation)
Layer 6: Audit (API event logging, request/response tracking)
```

---

## 8. Observability & Monitoring

### 8.1 Stack Overview

```
Application ──► OpenTelemetry Collector ──► Prometheus (metrics)
    │                                   └──► Tempo (traces)
    │
    ├──► Console/File logs ──► Promtail ──► Loki (log aggregation)
    │
    └──► Kafka events ──► Vector ──► OpenSearch (analytics)
                                 └──► Loki (event logs)
                                 └──► S3 (data export)

    Grafana (unified dashboard for all data sources)
```

### 8.2 Logging

- **Console logging:** Configurable format (default/JSON), filtering directives
- **File logging:** Persistent log files with rotation
- **Structured logging:** `tracing` crate with span context propagation
- **Filtering:** Per-module log level configuration (e.g., `WARN,router=INFO,reqwest=INFO`)

### 8.3 Metrics & Tracing

- **OpenTelemetry:** OTLP gRPC export (port 4317)
- **Prometheus:** Scrape interval 15s, namespace `router`
- **Tempo:** Distributed tracing backend (trace idle: 10s, max block: 1GB)
- **Sampling:** Configurable rate (default 10%), selective route tracing

### 8.4 Event Streaming (Analytics Pipeline)

```
Vector Sources:
├── Kafka topics (payment events, revenue recovery, logs)
├── Docker container logs
├── SDK HTTP endpoints (throttled: 1000/60s per merchant)
└── Internal/node metrics

Vector Sinks:
├── OpenSearch (3 index strategies for events)
├── Loki (Kafka events and app logs)
├── Kafka (SDK-transformed events)
├── AWS S3 (revenue recovery CSV export)
└── Prometheus exporter
```

---

## 9. Deployment & Infrastructure

### 9.1 Docker Architecture

**Main Dockerfile:** Multi-stage build
- **Builder:** `rust:bookworm` — full compilation toolchain
- **Runtime:** `debian:bookworm` — minimal production image
- **Security:** Runs as unprivileged `app` user
- **Stack size:** `RUST_MIN_STACK=6MB` for adequate Rust stack space

### 9.2 Docker Compose Profiles

| Profile | Services | Purpose |
|---------|----------|---------|
| **Default** | PostgreSQL, Redis, Router, Scheduler, Drainer | Core payment processing |
| **`monitoring`** | Grafana, Loki, Prometheus, Tempo, OTEL, Redis Insight | Observability |
| **`olap`** | Kafka, ClickHouse, OpenSearch, Vector | Analytics pipeline |
| **`full_kv`** | Redis Cluster, Redis Init, Drainer | Distributed cache |
| **`full_setup`** | MailHog, Demo App, Control Center | Complete environment |

### 9.3 Service Ports

| Service | Port |
|---------|------|
| Hyperswitch Router | 8080 |
| PostgreSQL | 5432 |
| Redis | 6379 |
| Grafana | 3000 |
| Prometheus | 9090 |
| Tempo | 3200, 4317 |
| Loki | 3100 |
| Kafka UI | 8090 |
| Control Center | 9000 |
| Web SDK | 9050 |

### 9.4 Scaling

- **Drainer:** Configurable replicas via `DRAINER_INSTANCE_COUNT`
- **Redis Cluster:** Minimum 3 nodes, configurable via `REDIS_CLUSTER_COUNT`
- **Database:** Read/write splitting with replica pools
- **Connection Pools:** Configurable pool sizes for DB and Redis
- **Workers:** Configurable Actix-web worker thread count

### 9.5 Configuration

Application configuration uses TOML files with environment-specific overrides:
- `config/config.example.toml` — Reference configuration
- `config/development.toml` — Local development
- `config/docker_compose.toml` — Docker deployment
- Environment variables override TOML values

---

## 10. CI/CD Pipeline

### 10.1 GitHub Actions Workflows (21 files)

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `CI-push.yml` | Main branch push | Formatting, MSRV check, build |
| `CI-pr.yml` | Pull requests | Auto-format, lint, test |
| `cypress-tests-runner.yml` | Merge groups, labeled PRs | E2E integration tests |
| `release-stable-version.yml` | Manual | CalVer release tagging |
| `release-nightly-version.yml` | Scheduled | Nightly builds |
| `api-migrations-compatibility.yml` | PR | Breaking API change detection |
| `validate-openapi-spec.yml` | PR | OpenAPI specification validation |
| `migration-check.yaml` | PR | Database migration validation |
| `postman-collection-runner.yml` | PR | API contract testing |
| `wasm-build-check.yml` | PR | WebAssembly compilation check |

### 10.2 Versioning

- **Format:** CalVer (`YYYY.MM.DD.X`) — e.g., `2026.01.30.0`
- **Release Authorization:** Team-based (hyperswitch-admins, hyperswitch-maintainers)
- **Semantic Version Bumps:** Patch/minor options available

### 10.3 Code Quality Gates

- **rustfmt:** Nightly Rust formatter
- **Clippy:** Strict linting with warning policies
- **Cargo Hack:** Feature combination testing
- **DeepSource:** External code quality monitoring
- **Conventional Commits:** Enforced via `cog.toml`
- **Spell Check:** PR title and code spell checking

---

## 11. Testing Strategy

### 11.1 Test Types

| Type | Location | Framework |
|------|----------|-----------|
| **Unit Tests** | Throughout crates | Rust built-in + nextest |
| **Integration Tests** | `tests/` | Rust test framework |
| **E2E Tests** | `cypress-tests/`, `cypress-tests-v2/` | Cypress |
| **API Contract Tests** | `postman/` | Postman/Newman |
| **Load Tests** | `loadtest/` | k6 |

### 11.2 Connector Test Matrix

- **Mandatory:** Stripe, CyberSource (run on every PR)
- **Optional Batches (1-8):** Noon, Trustpay, Adyen, etc.
- **Alpha:** Celero, Silverflow (experimental)
- **Multi-runner:** Tests run on both GitHub-hosted and self-hosted runners

### 11.3 Mock Database

A `mock_db.rs` implementation provides in-memory storage for unit testing without database dependencies.

---

## 12. Key Strengths

### 12.1 Architecture

1. **Modular workspace design** — 41 independent crates with clear separation of concerns enable parallel development
2. **Type-safe connector abstraction** — Phantom types and trait-based polymorphism ensure compile-time safety across 139+ connectors
3. **Operation pattern** — Type-safe state machine for payment lifecycle management
4. **Multi-tenant isolation** — Tenant-scoped database connections and token validation

### 12.2 Performance

1. **Multi-layer caching** — In-memory (Moka) → Redis → Database reduces latency
2. **Async throughout** — Tokio runtime with async database operations
3. **Connection pooling** — bb8 pools for both PostgreSQL and Redis
4. **KV hybrid storage** — Optional Redis-first storage for high-throughput merchants

### 12.3 Security

1. **Defense-in-depth** — Multiple authentication, authorization, and encryption layers
2. **Secret type system** — Compile-time prevention of plaintext secret exposure
3. **Field-level encryption** — AES-256-GCM for sensitive data at rest
4. **Multiple KMS backends** — AWS KMS, HashiCorp Vault integration

### 12.4 Operational

1. **Comprehensive observability** — OpenTelemetry, Prometheus, Grafana, Loki, Tempo
2. **Feature flags** — Compile-time feature gating for controlled rollouts
3. **Dual API versions** — v1/v2 coexistence for migration
4. **Connector template** — Streamlined process for adding new payment processors

---

## 13. Areas for Consideration

### 13.1 Complexity Management

- The `payments.rs` core module is 494KB — the largest single module. This could benefit from further decomposition as the codebase grows.
- 432 database migrations indicate rapid schema evolution; migration management tooling should be monitored.

### 13.2 Compile-Time Feature Gating

- v1/v2 mutual exclusivity means two separate builds for version support. This increases CI/CD complexity and build times.
- The feature flag matrix can lead to untested feature combinations.

### 13.3 Kubernetes Support

- No Helm charts or Kubernetes manifests were found in the repository. Production Kubernetes deployments would need external configuration.

### 13.4 Documentation

- Architecture documentation exists in `docs/architecture.md` but may need updates to match current codebase state.
- Individual crate-level documentation varies in completeness.

---

## 14. Appendix: File Reference Map

### Core Application
| File | Description |
|------|-------------|
| `crates/router/src/bin/router.rs` | Main server entry point |
| `crates/router/src/bin/scheduler.rs` | Background scheduler entry point |
| `crates/router/src/lib.rs` | Server initialization and configuration |
| `crates/router/src/routes/app.rs` | Route registration and AppState |
| `crates/router/src/middleware.rs` | HTTP middleware stack |

### Business Logic
| File | Description |
|------|-------------|
| `crates/router/src/core/payments.rs` | Payment processing orchestration |
| `crates/router/src/core/refunds.rs` | Refund handling |
| `crates/router/src/core/admin.rs` | Administrative operations |
| `crates/router/src/core/routing.rs` | Connector routing logic |
| `crates/router/src/core/webhooks/` | Webhook processing |

### Connectors
| File | Description |
|------|-------------|
| `crates/hyperswitch_connectors/src/connectors/` | 139+ connector implementations |
| `crates/hyperswitch_interfaces/src/api.rs` | Connector trait definitions |
| `crates/hyperswitch_interfaces/src/webhooks.rs` | Webhook interface traits |

### Data Layer
| File | Description |
|------|-------------|
| `crates/diesel_models/src/` | 114 database model files |
| `crates/storage_impl/src/` | Storage abstraction implementations |
| `crates/redis_interface/src/` | Redis client interface |
| `migrations/` | 432 database migration sets |

### Security
| File | Description |
|------|-------------|
| `crates/router/src/services/authentication.rs` | Auth logic |
| `crates/router/src/services/authorization/` | RBAC implementation |
| `crates/router/src/core/api_keys.rs` | API key lifecycle |
| `crates/common_utils/src/crypto.rs` | Encryption algorithms |
| `crates/common_utils/src/pii.rs` | Data masking |
| `crates/masking/src/secret.rs` | Secret type wrapper |

### Configuration
| File | Description |
|------|-------------|
| `config/config.example.toml` | Reference configuration |
| `Cargo.toml` | Workspace and feature definitions |
| `Dockerfile` | Multi-stage container build |
| `docker-compose.yml` | Production-like deployment |
| `.github/workflows/` | 21 CI/CD workflow files |

---

*Report generated by automated codebase analysis. All findings are based on static code review.*
