# ☸️ Runtime Infrastructure & Deployment Topology (Local Kubernetes — Kind)

This living document models **strictly the runtime infrastructure and deployed platform applications** running on a **Local Kubernetes (Kind)** cluster (with Docker Compose parity for local development) for the **FIAP X — Video Processing System (`15SOAT-Hackatom`)**.

> [!NOTE]
> **Scope Separation**
> - **Application Integrations & C4 Model (Primary Reference)**: see [`c4-model.md`](./c4-model.md).
> - **Runtime Infrastructure & Deployed Applications** *(this file)*: Client access (Web UI & REST API), Kind host port mapping, Kubernetes namespaces (`kong`, `auth`, `fiapx`, `keda`, `data`, `observability`), Keycloak authentication, `fiapx-web` SPA, Spring Boot 4.x / Java 25 microservices & KEDA-autoscaled `ffmpeg` workers, RabbitMQ messaging, isolated PostgreSQL databases (`fiapx_db`, `keycloak_db`), Redis, MinIO Presigned S3 storage, secrets management, managed email notifications, and live New Relic observability.
> - **CI/CD & DevOps Pipelines**: planned in [`ci-cd-devops-flow.md`](./ci-cd-devops-flow.md).
> - **Observability & Dashboards**: planned in [`observability-dashboards.md`](./observability-dashboards.md).

---

## 🗺️ Runtime Infrastructure Topology (\$0/month Local Kind + SaaS Free Tiers)

```mermaid
flowchart TD
    subgraph L1 ["1. Clients (Localhost / LAN)"]
        direction LR
        WEB(["🌐 Web Browser<br/>FIAP X Upload & Status UI"])
        API_CLI(["🧪 REST API Client<br/>Swagger / cURL / Postman"])
    end

    subgraph L2 ["2. Local Edge (Kind Host Network)"]
        PORTMAP["⚖️ Kind Host Port Mapping<br/>localhost:80 (HTTP) · 443 (TLS)"]
    end

    subgraph L3 ["3. Local Kubernetes Cluster — Kind (Calico CNI)"]
        GW["🚪 Kong Ingress Controller (kong ns)<br/>DB-less · JWT · Local Rate Limit"]
        AUTH["🔐 Keycloak (auth ns)<br/>OIDC · fiapx realm"]
        FIAPX_NS["🔵 Namespace: fiapx (Spring Boot 4.x / Java 25)<br/>fiapx-web · fiapx-video-api<br/>fiapx-video-worker (1..N) · notification"]
        KEDA["📈 KEDA + Metrics<br/>(keda ns · Queue Scale)"]
        OTEL["📡 OTel Collector<br/>(observability ns)"]

        GW -->|"/auth & JWKS"| AUTH
        GW -->|"/ & /api/v1/*"| FIAPX_NS
        KEDA -->|"Scales 1..N"| FIAPX_NS
    end

    subgraph L4 ["4. Data, Object Storage & Messaging (data ns · PVCs)"]
        subgraph L4A ["4A. Databases & Cache"]
            REDIS[("⚡ Redis<br/>Status Cache &<br/>Idempotency")]
            FIAPX_DB[("🐘 PostgreSQL (fiapx_db)<br/>Jobs & Outbox Table")]
            KC_DB[("🐘 PostgreSQL (keycloak_db)<br/>Realms & Users")]
            REDIS ~~~ FIAPX_DB
            FIAPX_DB ~~~ KC_DB
        end
        subgraph L4B ["4B. Object Storage & Broker"]
            MINIO[("🪣 MinIO (Private S3)<br/>raw-videos (24h TTL)<br/>processed-zips (7d TTL)")]
            RABBIT[["🐇 RabbitMQ (AMQP)<br/>video.processing.queue<br/>fiapx.video.events · DLQ"]]
            MINIO ~~~ RABBIT
        end
    end

    subgraph L5 ["5. External SaaS & Notification Channels"]
        direction LR
        NEWRELIC["📊 New Relic (Free Tier)<br/>100 GB/mo · Metrics, Logs & Traces"]
        EMAIL["✉️ Managed Email (Resend / SES)<br/>Failure Alerts · Mailpit local"]
    end

    WEB -->|"HTTP / HTTPS"| PORTMAP
    API_CLI -->|"HTTP / HTTPS"| PORTMAP
    PORTMAP -->|"TCP 80/443"| GW
    GW -->|"/storage/* (SigV4)"| MINIO

    AUTH -->|"SQL"| KC_DB
    FIAPX_NS -->|"RESP"| REDIS
    FIAPX_NS -->|"SQL (ACID)"| FIAPX_DB
    FIAPX_NS -->|"S3 API"| MINIO
    FIAPX_NS -->|"AMQP"| RABBIT
    KEDA -->|"Queue depth"| RABBIT
    FIAPX_NS -->|"OTLP"| OTEL

    KC_DB ~~~ NEWRELIC
    RABBIT ~~~ EMAIL
    OTEL -->|"OTLP 443"| NEWRELIC
    FIAPX_NS -->|"HTTPS / SMTP"| EMAIL

    classDef slate fill:#1e293b,stroke:#64748b,color:#ffffff
    classDef edge fill:#0284c7,stroke:#38bdf8,color:#ffffff
    classDef app fill:#2563eb,stroke:#60a5fa,color:#ffffff
    classDef data fill:#7c3aed,stroke:#a78bfa,color:#ffffff
    classDef sec fill:#15803d,stroke:#4ade80,color:#ffffff

    class WEB,API_CLI,NEWRELIC,EMAIL slate
    class PORTMAP,GW edge
    class FIAPX_NS app
    class REDIS,FIAPX_DB,MINIO,RABBIT,KC_DB data
    class AUTH,KEDA,OTEL sec

    style L1 fill:transparent,stroke:#64748b,stroke-dasharray: 5 5
    style L2 fill:transparent,stroke:#0284c7,stroke-dasharray: 5 5
    style L3 fill:transparent,stroke:#2563eb,stroke-dasharray: 5 5
    style L4 fill:transparent,stroke:#7c3aed,stroke-dasharray: 5 5
    style L4A fill:transparent,stroke:#a78bfa,stroke-dasharray: 3 3
    style L4B fill:transparent,stroke:#a78bfa,stroke-dasharray: 3 3
    style L5 fill:transparent,stroke:#64748b,stroke-dasharray: 5 5
```

### 🎨 Color Legend

| Color | Role | Components |
| :--- | :--- | :--- |
| ⬛ **Dark Slate** (`#1e293b`) | Clients & External SaaS | Web Browser, REST API Client, New Relic, Managed Email (Resend / AWS SES / Mailpit) |
| 🩵 **Sky / Cyan** (`#0284c7`) | Edge & API Gateway | Kind Host Port Mapping (`80/443`), Kong Ingress Controller (`kong` ns) |
| 🔵 **Blue** (`#2563eb`) | Application Namespace | `Namespace: fiapx` (`fiapx-web`, `fiapx-video-api`, `fiapx-video-worker`, `fiapx-notification-service`) |
| 🟪 **Violet** (`#7c3aed`) | Data, Cache, Object Storage & Messaging | Redis, PostgreSQL (`fiapx_db`), MinIO (S3-compatible), RabbitMQ, PostgreSQL (`keycloak_db`) |
| 🟢 **Emerald** (`#15803d`) | Identity, Autoscaling & Observability Agents | Keycloak (`auth` ns), KEDA + Metrics Server (`keda` ns), OpenTelemetry Collector (`observability` ns) |

> [!IMPORTANT]
> **Cluster Guardrails (Ephemeral Storage, Resource Limits & Isolation)**
> - **Worker Ephemeral Disk (`emptyDir`)**: `fiapx-video-worker` pods mount a bounded `emptyDir` volume (`sizeLimit`) for temporary `ffmpeg` frame extraction and ZIP assembly, paired with guaranteed `finally` cleanup to prevent host disk exhaustion on Docker Desktop.
> - **Resource Quotas & Limits**: All deployments define explicit CPU/memory `requests` and `limits` (`LimitRange`) so concurrent video processing cannot starve the Kind control plane or database pods.
> - **Namespace `NetworkPolicy` (Calico / Cilium CNI)**: Kind disables default `kindnet` (`disableDefaultCNI: true`) and runs **Calico** (or **Cilium**) to actively enforce default-deny ingress/egress, permitting only explicit internal paths (`kong` → `auth` / `fiapx` / `data:minio`; `fiapx` → `data` / `observability`; `auth` → `data:keycloak_db`; `keda` → `data:rabbitmq`), cluster DNS (`kube-dns:53`), and required external egress (`fiapx` → Resend/AWS SES `443/587`; `observability` → New Relic OTLP `443`).

---

## 📋 Runtime Component & FinOps Inventory

| Layer | Component | Namespace / Scope | Local Cost | Cloud / Production Evolution |
| :--- | :--- | :---: | :---: | :--- |
| **Local Edge** | Kind Host Port Mapping (`localhost:80` HTTP for local dev / `443` HTTPS via `mkcert` or `cert-manager`) | Local Host | **\$0/month** | Cloud Load Balancer (AWS ALB/NLB or OCI Flexible LB) with managed TLS |
| **API Gateway** | Kong Ingress Controller (DB-less OSS, Kubernetes Ingress API, `policy: local` rate limiting, JWT validation; `/storage/*` bypasses JWT strictly via MinIO SigV4) | `kong` | **\$0/month** | Multi-replica Kong Ingress Controller on managed EKS/OKE |
| **Compute (Cluster)** | Local Kubernetes via **Kind** with **Calico CNI** (`disableDefaultCNI: true` for `NetworkPolicy` enforcement + Docker Compose dev parity) | Local Host | **\$0/month** | Managed Kubernetes (Amazon EKS / OCI OKE / GKE) with Cluster Autoscaler |
| **Autoscaling** | **KEDA + Metrics Server** (CPU-based HPA for `fiapx-video-api`; RabbitMQ queue-depth `ScaledObject` for `fiapx-video-worker` `1..N`) | `keda` / `kube-system` | **\$0/month** | KEDA + Karpenter / Cluster Autoscaler provisioning Spot/ARM worker nodes on demand |
| **Identity (Auth)** | **Keycloak** (OIDC / OAuth2, username & password protection, `fiapx` realm, isolated `keycloak_db`) | `auth` | **\$0/month** | HA Keycloak deployment (2+ replicas) or Amazon Cognito |
| **Web Frontend** | `fiapx-web` (lightweight static SPA served to browser; client-side calls go through Kong) | `fiapx` | **\$0/month** | CDN static hosting (CloudFront + S3 or Cloudflare Pages) |
| **Video API** | `fiapx-video-api` (**Spring Boot 4.x / Java 25** — sole owner of `fiapx_db` & Redis, 2-step `PENDING_UPLOAD → QUEUED` + `HeadObject`, stale expiry > 15 min, Transactional Outbox, Event-Carried State Transfer) | `fiapx` | **\$0/month** | Horizontal Pod Autoscaler (HPA) based on CPU/RPS across multiple AZs |
| **Video Worker** | `fiapx-video-worker` (**Spring Boot 4.x / Java 25** — stateless concurrent `ffmpeg` 1 fps frame extraction + ZIP packaging + bounded `emptyDir` & `finally` cleanup; zero DB access; emits status events via AMQP) | `fiapx` | **\$0/month** | **KEDA** autoscaling (`1..N` pods) driven directly by RabbitMQ queue depth; Spot/ARM compute nodes |
| **Notification Service** | `fiapx-notification-service` (**Spring Boot 4.x / Java 25** — 100% stateless; consumes `video.failed`, reads `userEmail` via Event-Carried State Transfer, sends with Resend `Idempotency-Key`) | `fiapx` | **\$0/month** | Stateless consumer with multi-channel support (Email, Webhook, Slack) |
| **Secrets** | Kubernetes `Secret` manifests generated from gitignored local env templates (`.env.example` only in Git — zero hardcoded credentials) | All namespaces | **\$0/month** | **External Secrets Operator (ESO)** synced via Workload Identity from AWS Secrets Manager / OCI Vault |
| **Application DB** | **PostgreSQL (`fiapx_db`)** (video jobs, status history, and `outbox_events` table; PVC-backed) | `data` | **\$0/month** | Dedicated Managed PostgreSQL (Amazon RDS / CloudNativePG HA with automated backups) |
| **Identity DB** | **PostgreSQL (`keycloak_db`)** (isolated Keycloak realms, users, and OIDC clients; PVC-backed) | `data` | **\$0/month** | Dedicated Managed PostgreSQL instance or Amazon Cognito |
| **In-Memory Cache** | **Redis** (per-user video status cache invalidated on status events, and API `Idempotency-Key` records) | `data` | **\$0/month** | Amazon ElastiCache / OCI Cache (Valkey/Redis) with replication |
| **Object Storage** | **MinIO** (private S3-compatible local storage: `raw-videos` 24h TTL & `processed-zips` 7d TTL, SigV4 Presigned PUT 15 min / GET 5 min) | `data` | **\$0/month** | **Amazon S3** / OCI Object Storage (zero code change via S3 SDK + direct Presigned URLs) |
| **Messaging (AMQP)** | **RabbitMQ** (durable `video.processing.queue`, `fiapx.video.events` topic exchange, retry exchanges, DLQ — zero dropped requests under spikes) | `data` | **\$0/month** | 3-node RabbitMQ HA Cluster with **Quorum Queues** or Amazon MQ / Amazon SQS |
| **Observability** | **OpenTelemetry Collector** → **New Relic Free Tier** (100 GB/mo ingest: metrics, logs, distributed traces, APM & alerts) | `observability` / External | **\$0/month** | New Relic Standard/Pro PAYG beyond 100 GB/month ingest |
| **Email Notifications** | **Managed Email** (Resend Free Tier ≤ 3,000 emails/mo, 100/day or AWS SES; **Mailpit** local fallback for offline testing) | External / `data` | **\$0/month** | AWS SES (\$0.10 / 1,000 emails) or Resend Pro with verified custom domain (SPF/DKIM/DMARC) |
