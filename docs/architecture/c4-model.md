# 🏗️ C4 Model — Application Integrations (FIAP X)

This living document models the **software architecture and application integrations** of the **FIAP X — Video Processing System (`15SOAT-Hackatom`)** using the **C4 Model** (Levels 1 & 2) with native Mermaid.js C4 syntax.

> [!NOTE]
> **Scope Separation**
> - **Application Integrations & C4 Model** *(this file)*: Business actors, bounded microservices, synchronous/asynchronous integration contracts, Transactional Outbox, Presigned S3/MinIO flows, and isolated logical databases.
> - **Runtime Infrastructure & Deployment Topology**: see [`infra-topology.md`](./infra-topology.md).
> - **CI/CD & DevOps Pipelines**: planned in [`ci-cd-devops-flow.md`](./ci-cd-devops-flow.md).
> - **Observability & Dashboards**: planned in [`observability-dashboards.md`](./observability-dashboards.md).

> 📚 **Canonical Sources**:
> - Simon Brown, *The C4 Model for Visualising Software Architecture* (Context & Container abstraction levels).
> - Chris Richardson, *Microservices Patterns* (Transactional Outbox Pattern, Database-per-Service).
> - Gregor Hohpe & Bobby Woolf, *Enterprise Integration Patterns* (Competing Consumers, Publish-Subscribe Channel, Dead Letter Channel).
> - Sam Newman, *Building Microservices* (2nd ed., Stateless Workers & Decoupled Event-Driven Workflows).
> - Martin Fowler, *What do you mean by "Event-Driven"?* (Event-Carried State Transfer).

---

## 🌐 Level 1 — System Context (`C4Context`)

Macro view of who interacts with **FIAP X** and which external ecosystems it integrates with.

```mermaid
C4Context
    title System Context Diagram (Level 1) — FIAP X Video Processing System

    Enterprise_Boundary(b_actors, "1. Business Actors") {
        Person(user, "FIAP X User", "Uploads videos, tracks job status,<br/>and downloads extracted frame ZIPs.")
    }

    Enterprise_Boundary(b_system, "2. Solution Scope (FIAP X — 15SOAT)") {
        System(fiapx, "FIAP X Video<br/>Processing System", "Scalable microservices platform<br/>for concurrent video frame extraction<br/>and resilient async processing.")
    }

    Enterprise_Boundary(b_external, "3. External Notification Service") {
        System_Ext(email, "Managed Email Provider", "Resend / AWS SES (Mailpit local)<br/>for processing failure alerts.")
    }

    Rel_Down(user, fiapx, "Uploads videos, lists status,<br/>and downloads ZIP archives", "HTTPS / REST & OIDC")
    Rel_Down(fiapx, email, "Dispatches failure notifications", "HTTPS / SMTP")

    UpdateLayoutConfig($c4ShapeInRow="1", $c4BoundaryInRow="1")
```

---

## 📦 Level 2 — Container Diagram (`C4Container`) — Application Integrations

Detailed view of every deployable container, messaging channel, isolated database, Presigned S3/MinIO transfer path, and cross-service integration protocol inside the **Local Kubernetes (Kind)** runtime.

<div style="overflow-x: auto; zoom: 1.5; min-width: 900px;">

```mermaid
C4Container
    title Container Diagram (Level 2) — FIAP X Application Integrations

    Enterprise_Boundary(b_actors, "1. Users") {
        Person(user, "FIAP X User", "Uploads videos, checks status,<br/>and downloads ZIP archives.")
    }

    Container_Boundary(b_edge, "2. Edge & Identity Layer (Kind Ingress & auth ns)") {
        Container(kong, "Kong Ingress Controller<br/>(API Gateway L7)", "Kong DB-less OSS<br/>Kubernetes Ingress", "Routes UI/API/storage traffic,<br/>validates JWTs, local rate limits.")
        Container(keycloak, "Keycloak<br/>(Identity Provider)", "Keycloak<br/>OIDC / OAuth2", "Protects system via username/password<br/>and issues signed JWTs.")
    }

    Container_Boundary(b_apps, "3. Application Services (fiapx ns)") {
        Container(web_ui, "fiapx-web<br/>(Frontend SPA)", "Web SPA<br/>Static Assets", "Served to browser (executes<br/>client-side for UI, status & ZIP).")
        Container(video_api, "fiapx-video-api", "Spring Boot 4.x<br/>Java 25", "Job orchestration, Outbox relay,<br/>status API, and Presigned S3 URLs.")
        Container(video_worker, "fiapx-video-worker<br/>(1..N Replicas)", "Spring Boot 4.x<br/>Java 25 · FFmpeg", "Stateless worker: extracts 1 fps<br/>frames, builds ZIP, emits events.")
        Container(notif_svc, "fiapx-notification-service", "Spring Boot 4.x<br/>Java 25", "Consumes failure events and sends<br/>notifications to the video owner.")
    }

    Container_Boundary(b_data, "4. Isolated Persistence, Object Storage & Messaging (data ns)") {
        ContainerDb(redis, "Redis", "Redis<br/>In-Memory Cache", "Caches per-user status listings<br/>and API idempotency keys.")
        ContainerDb(fiapx_db, "PostgreSQL<br/>(fiapx_db)", "PostgreSQL<br/>Dedicated Schema", "Video jobs, status history,<br/>and Transactional Outbox table.")
        ContainerDb(minio, "MinIO<br/>(Object Storage)", "MinIO<br/>S3-Compatible API", "Stores raw-videos and<br/>processed-zips object buckets.")
        ContainerQueue(rabbitmq, "RabbitMQ<br/>(AMQP Broker)", "RabbitMQ<br/>Durable Queues + DLQ", "Buffers video.processing.queue,<br/>fiapx.video.events, and DLQ.")
        ContainerDb(keycloak_db, "PostgreSQL<br/>(keycloak_db)", "PostgreSQL<br/>Isolated Auth Schema", "Stores Keycloak realms,<br/>users, and OIDC clients.")
    }

    Enterprise_Boundary(b_external, "5. External Notification Service") {
        System_Ext(email, "Managed Email Provider", "Resend / AWS SES (Mailpit local)<br/>for user failure notifications.")
    }

    Rel_Down(user, kong, "UI, login, API &<br/>Presigned S3 transfers", "HTTPS")

    Rel_Right(kong, keycloak, "Routes /auth &<br/>fetches JWKS", "HTTPS / OIDC")
    Rel_Down(kong, web_ui, "Routes / (SPA)", "HTTP")
    Rel_Down(kong, video_api, "Routes /api/v1/*", "HTTP / REST")
    Rel_Down(kong, minio, "Routes /storage/*<br/>(Presigned PUT/GET)", "HTTP / S3")
    Rel_Down(keycloak, keycloak_db, "Reads/writes realms", "SQL / TCP")

    Rel_Down(video_api, redis, "Caches status", "RESP")
    Rel_Down(video_api, fiapx_db, "Jobs + Outbox<br/>(ACID sole owner)", "SQL / TCP")
    Rel_Down(video_api, minio, "Generates Presigned<br/>PUT/GET URLs", "S3 API")
    Rel_Down(video_api, rabbitmq, "Relays Outbox &<br/>consumes status events", "AMQP / Ack")

    Rel_Down(video_worker, minio, "Reads raw /<br/>stores ZIP", "S3 API")
    Rel_Down(video_worker, rabbitmq, "Consumes jobs &<br/>publishes status events", "AMQP / Ack")

    Rel_Down(notif_svc, rabbitmq, "Consumes<br/>video.failed", "AMQP / Ack")
    Rel_Down(notif_svc, email, "Sends failure alert<br/>(Idempotency-Key)", "HTTPS / SMTP")

    UpdateLayoutConfig($c4ShapeInRow="5", $c4BoundaryInRow="1")
```

</div>

---

## 🔗 Integration Contracts & Resilience Matrix

| Source | Target | Style | Protocol / Channel | Purpose & Resilience Pattern |
| :--- | :--- | :---: | :--- | :--- |
| **FIAP X User** | **Kong Gateway** | Sync | `HTTPS` | Single entry point for SPA (`/`), Keycloak auth (`/auth`), REST API (`/api/v1/*`), and Presigned MinIO transfers (`/storage/*`). |
| **Kong Gateway** | **Keycloak** | Sync | `HTTPS / OIDC (OAuth2)` | Routes `/auth` for username/password login and fetches JWKS public keys to validate JWTs (`sub`, `email`) at the edge. |
| **Keycloak** | **PostgreSQL (`keycloak_db`)** | Sync | `SQL / TCP` | Isolated identity database storing realms, users, and OIDC client definitions. |
| **Kong Gateway** | **`fiapx-web`** | Sync | `HTTP` | Serves static SPA assets to the browser; client-side code then calls `/auth`, `/api/v1/*`, and `/storage/*` through Kong (`policy: local` in-memory rate limiting). |
| **Kong Gateway** | **`fiapx-video-api`** | Sync | `HTTP / REST` | Forwards JWT-validated requests (`/api/v1/*`) with user identity claims (`sub`, `email`). |
| **Kong Gateway** | **MinIO (S3)** | Sync | `HTTP / S3 API` (`/storage/*`) | Proxies direct Presigned PUT (upload) and GET (`.zip` download) transfers. **Bypasses Kong JWT strictly** because MinIO buckets are **private** and enforce short-lived **AWS SigV4 Presigned URL verification** (15 min PUT locked by content-length/type; 5 min GET). |
| **`fiapx-video-api`** | **MinIO (S3)** | Sync | `HTTP / S3 API` | Generates short-lived Presigned PUT/GET URLs and executes `HeadObject` on `/confirm` (`PENDING_UPLOAD → QUEUED`). MinIO enforces **Bucket Lifecycle TTL** (`raw-videos`: 24h, `processed-zips`: 7d) to prevent orphaned storage growth. |
| **`fiapx-video-api`** | **PostgreSQL (`fiapx_db`)** | Sync | `SQL / TCP` | **Sole owner of `fiapx_db`**: persists job (`PENDING_UPLOAD` → `QUEUED`) + `outbox_events` in one ACID transaction (**Transactional Outbox Pattern**), expires stale `PENDING_UPLOAD` jobs (> 15 min → `EXPIRED`), and persists status updates from worker events. |
| **`fiapx-video-api`** | **Redis** | Sync | `RESP / TCP` | Cache-aside for per-user status listings (`GET /api/v1/videos`), invalidated atomically when status events are consumed; holds `Idempotency-Key` records. |
| **`fiapx-video-api`** | **RabbitMQ** | Async | `AMQP` (`video.processing.queue` / `video.status.queue`) | Outbox relay publishes durable `video.uploaded` commands with Publisher Confirms (**Event-Carried State Transfer**: embeds `{ jobId, userId, userEmail, fileName }`); consumes `video.*` status events to update DB & cache. |
| **RabbitMQ** | **`fiapx-video-worker`** | Async | `AMQP` (`Prefetch + Manual Ack`) | **Stateless Competing Consumers** (`1..N` pods, zero DB access); processes videos concurrently, propagates `{ jobId, userId, userEmail, fileName }` in `video.processing` / `video.completed` / `video.failed` events to `fiapx.video.events`, and routes permanent errors to DLQ. |
| **`fiapx-video-worker`** | **MinIO (S3)** | Sync | `HTTP / S3 API` | Downloads raw video to an ephemeral temp directory, extracts 1 fps `.png` frames via `ffmpeg`, packages `.zip`, uploads output archive, and guarantees temp cleanup in `finally`. |
| **RabbitMQ** | **`fiapx-notification-service`** | Async | `AMQP` (`video.failed.queue` / DLQ) | **100% stateless** consumer with manual ack; reads `userEmail`, `jobId`, and `fileName` directly from the `video.failed` payload (**Event-Carried State Transfer** — zero DB/Keycloak lookup). |
| **`fiapx-notification-service`** | **Managed Email** | Sync | `HTTPS / SMTP` | Delivers failure notification email (Resend / AWS SES, or local Mailpit fallback) with **Resend's native `Idempotency-Key` header** (`Resend-Idempotency-Key` on SMTP) to guarantee zero duplicate emails on retries without local state. |
