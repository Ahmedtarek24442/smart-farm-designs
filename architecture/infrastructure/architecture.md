# Infrastructure, Streaming & Zero-Trust (`infrastructure`) — Technical Architecture Design

> **Target Repo**: [`../../../infrastructure/`](../../../infrastructure/)  
> **Editable Diagram**: [`infrastructure_architecture.drawio`](./infrastructure_architecture.drawio)  
> **Architecture Pattern**: **Containerized Multi-Topology Deployment + Layer 5 Zero-Trust Security + Frozen Cross-Repo Contracts**.

---

## 1. Zero-Trust Network & Service Topology

```mermaid
flowchart TB
    subgraph BARN["Per-Farm Isolated Barn VLAN (No Public Inbound Access)"]
        CAMS["PoE IP / IR Cameras<br/>(RTSP Local Only)"]
        IOT["ESP32 / LoRaWAN Gateways"]
        EBOX["Hardened Edge Box (Docker Edge Topology)<br/>Local Mosquitto + Edge Agent + TensorRT CV<br/>mTLS Client Cert: CN=farm_{id}_edge_{id}"]
        CAMS & IOT --> EBOX
    end

    subgraph DMZ["Public TLS 1.3 Edge / Reverse Proxy"]
        PROXY["Nginx / Caddy Reverse Proxy<br/>TLS 1.3 Termination • Rate Limiting • WSS Upgrade • mTLS Edge Verify"]
    end

    subgraph CORE["Central Core Services (Docker Dev / Prod Cloud Topology)"]
        API["FastAPI Backend + Workers"]
        MTX["MediaMTX Streaming Server<br/>RTSP -> WebRTC (WHEP) / HLS<br/>Calls /internal/stream-auth"]
        MQTT["Mosquitto / EMQX Broker<br/>mTLS + Per-Farm ACLs (smartfarm/{farm_id}/#)"]
        PG[("PostgreSQL 16 + TimescaleDB + pgvector")]
        MINIO[("MinIO S3 Storage<br/>AES-256 SSE + 30d Auto-Purge")]
        REDIS[("Redis 7<br/>Pub/Sub + Cooldowns + Job Queue")]
    end

    subgraph CLIENTS["Authenticated Clients (HTTPS + WSS + WebRTC)"]
        DESK["Desktop Control Room (Tauri + React)"]
        MOB["Mobile App (Flutter Android / iOS)"]
    end

    EBOX -- "Outbound mTLS MQTT (8883)" --> MQTT
    EBOX -- "Outbound mTLS HTTPS Clips & RTSP Relay" --> PROXY
    DESK & MOB -- "HTTPS / WSS / WebRTC (Farm-Scoped JWT)" --> PROXY

    PROXY --> API & MTX
    MTX -- "JWT Membership Check" --> API
    MQTT --> API
    API <--> PG & MINIO & REDIS
```

---

## 2. Three Supported Deployment Topologies

| Topology | Compose Folder | Use Case | Components Running |
| :--- | :--- | :--- | :--- |
| **A: Dev All-in-One** | `docker/dev_all_in_one/` | Developer laptop & Graduation Defense | Postgres+TimescaleDB+pgvector, Redis, MinIO, Mosquitto, MediaMTX, Backend + Virtual Simulator |
| **B: Per-Farm Edge Box** | `docker/edge_box/` | Single farm on-premise / intermittent rural internet | Local Mosquitto Bridge + Edge Agent + ONNX/TensorRT CV + Local SQLite Queue |
| **C: Multi-Farm Cloud** | `docker/prod_cloud/` | 1 Owner with N farms or SaaS commercial deployment | Nginx/Caddy TLS 1.3 + FastAPI replicas + Managed TimescaleDB + EMQX + MinIO/S3 + MediaMTX relay |

---

## 3. Layer 5 Zero-Trust Security Controls
1. **Network Isolation**: Cameras and LoRaWAN gateways sit on an isolated barn VLAN with zero public internet exposure; only the Edge Box initiates outbound encrypted connections.
2. **Mutual TLS (mTLS) + Broker ACLs**: Every Edge Box receives a certificate (`CN=farm_{farm_id}_edge_{edge_node_id}`) from our internal CA (`security_mtls/ca_pki/`). Mosquitto ACLs restrict each certificate strictly to `smartfarm/{farm_id}/{edge_node_id}/#` so Farm A can never publish into Farm B.
3. **Authenticated Video Streaming**: MediaMTX namespaces paths as `farm_{farm_id}/cam_{camera_id}` and validates every Desktop WebRTC / Mobile HLS request via Backend `/internal/stream-auth` JWT webhook.
4. **Encrypted Ephemeral Media**: Only 10–15s privacy-blurred clips reach MinIO with AES-256 server-side encryption and a 30-day automatic lifecycle purge.

---

## 4. Frozen Cross-Repo Contracts Hub (`infrastructure/contracts/`)
All 6 standalone repositories synchronize strictly against four versioned contract directories so squads never block each other:
- `contracts/openapi/` — REST API v1 paths, status codes, Pydantic/TypeScript/Dart models
- `contracts/websockets/` — Live alert events, telemetry ticks, and Desktop canvas AI bounding-box streams
- `contracts/mqtt/` — Topic hierarchy + Wearable, Environment, Vision, Heartbeat, and Siren command JSON schemas
- `contracts/mediamtx/` — Stream path pattern & JWT auth webhook schema
