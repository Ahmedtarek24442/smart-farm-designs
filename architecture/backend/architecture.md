# Backend API (`backend`) — Technical Architecture Design

> **Target Repo**: [`../../../backend/`](../../../backend/)  
> **Editable Diagram**: [`backend_architecture.drawio`](./backend_architecture.drawio)  
> **Architecture Pattern**: **Modular Monolith + Async Background Workers** (FastAPI, SQLAlchemy 2.0, PostgreSQL 16 + TimescaleDB + pgvector, Redis 7, MinIO S3, `aiomqtt`).

---

## 1. Internal Layered Architecture

```mermaid
flowchart TB
    subgraph CLIENTS["External & Internal Callers"]
        MOB["Mobile App (Flutter)<br/>HTTPS + WSS"]
        DESK["Desktop App (Tauri + React)<br/>HTTPS + WSS"]
        EDGE["Per-Farm Edge Boxes<br/>mTLS HTTPS + MQTT"]
        MTX["MediaMTX Streaming Server<br/>Internal Auth Webhook"]
    end

    subgraph ENTRY["Layer 1: Entrypoints & Zero-Trust Gate"]
        REST["FastAPI REST Routers (/api/v1/...)"]
        WS["WebSocket Hub (/ws/my-farms, /ws/farms/{id})"]
        INT["Internal Routes (/internal/stream-auth, /edge/clips)"]
        RBAC["Multi-Farm RBAC Guard<br/>JWT (15m) + Rotating Refresh + require_farm_role()"]
    end

    subgraph SERVICES["Layer 2: Domain Services (Pure Business Logic)"]
        S_FARM["Farm, Barn, Animal & Fleet Service"]
        S_FUSION["Multimodal Alert Fusion & Persistence Engine"]
        S_MINIO["MinIO AES-256 Clip Presigner"]
        S_AL["Active Learning & Immutable Audit Service"]
        S_REP["Veterinary PDF / CSV Report Builder"]
    end

    subgraph WORKERS["Layer 3: Async Background Workers"]
        W_MQTT["MQTT Consumer Worker<br/>(aiomqtt -> asyncpg COPY batch insert)"]
        W_NOTIFY["Notification Worker (ARQ/Celery)<br/>FCM Push + Telegram + Local Siren"]
        W_PURGE["30-Day Clip Auto-Purge Cron<br/>(Skips locked_training=TRUE)"]
        W_BASE["Rolling 14d Baseline Scheduler"]
    end

    subgraph DATA["Layer 4: Data Stores (Farm-Scoped)"]
        PG[("PostgreSQL 16 + TimescaleDB + pgvector<br/>28 Normalized Tables | 3 Hypertables | Hourly CAs")]
        REDIS[("Redis 7<br/>Pub/Sub Fan-Out, Cooldowns, Persistence, Job Queue")]
        MINIO[("MinIO S3<br/>AES-256 10-15s Event Clips")]
    end

    MOB & DESK --> REST & WS
    EDGE --> INT
    MTX --> INT
    REST & WS & INT --> RBAC
    RBAC --> SERVICES

    SERVICES --> PG & REDIS & MINIO
    W_MQTT --> PG & REDIS
    W_MQTT --> S_FUSION
    S_FUSION --> W_NOTIFY
    W_PURGE --> MINIO & PG
    W_BASE --> PG
    REDIS --> WS
```

---

## 2. Multi-Farm Tenant Isolation Architecture (Defense in Depth)
1. **Single-User -> 1 or N Farms**: `users` <-> `farm_memberships(user_id, farm_id, role, assigned_barn_ids)` <-> `farms`.
2. **Route Scoping**:
   - Single-farm routes: `/api/v1/farms/{farm_id}/...` strictly enforce `require_farm_role(farm_id, allowed_roles)`.
   - Aggregated cross-farm routes (`/api/v1/my-farms/overview`, `/my-farms/alerts`, `WSS /ws/my-farms`) dynamically intersect with active `farm_memberships` for `current_user.id`.
3. **Database Enforcement**: Every domain table holds a non-null `farm_id UUID NOT NULL REFERENCES farms(id)` with composite indexes starting with `(farm_id, ...)`.
4. **Immutable Auditability**: Every `alert_feedback`, `health_records` write, and threshold change appends an immutable row to `audit_logs`.

---

## 3. Data & High-Throughput Telemetry Pipeline
- **Hypertables (7-day chunks, 14-day compression)**: `sensor_telemetry`, `environment_telemetry`, `vision_behavior_events`.
- **Continuous Aggregates**: `hourly_animal_telemetry` and `hourly_pen_environment` deliver 7-day and 30-day charts to Desktop & Mobile in `< 50 ms`.
- **Idempotency**: Edge offline replays supply `idempotency_key` (alerts) and `event_id` (telemetry) so network recovery never creates duplicate alarms.
- **28 Tables Across 7 Domains**: Identity/RBAC (5), Spatial/IoT Fleet (6), Livestock & Baselines (4), Hypertables (3), AI/Alerts/Active Learning (6), Clinical/Tasks (2), Datasets/Records Staging (2).

---

## 4. Clip Security & Active Learning Lifecycle
1. Edge Box requests presigned upload URL (`POST /api/v1/edge/clips/upload-url`).
2. Edge uploads AES-256 encrypted 10–15s MP4 (already Stage-B human-blurred) directly to MinIO.
3. Clients request temporary 5-minute presigned download URLs (`GET /api/v1/farms/{id}/alerts/{alert_id}/clip-url`).
4. When a Vet or Owner submits `True Alarm / False Alarm / Vet Confirmed`, `alert_feedback` records the verdict, sets `locked_training = TRUE` on curated clips, logs an immutable `audit_logs` entry, and promotes a row into `dataset_records`.
5. Daily `retention_purger` deletes all clips past 30 days where `locked_training = FALSE`.
