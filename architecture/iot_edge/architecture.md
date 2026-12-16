# IoT & Edge Box (`iot_edge`) — Technical Architecture Design

> **Target Repo**: [`../../../iot_edge/`](../../../iot_edge/)  
> **Editable Diagram**: [`iot_edge_architecture.drawio`](./iot_edge_architecture.drawio)  
> **Architecture Pattern**: **3-Stage De-Risked IoT Acquisition + Resilient Offline-First On-Site Edge Agent**.

---

## 1. End-to-End IoT & Offline Edge Architecture

```mermaid
flowchart TB
    subgraph S1["Stage 1: Zero-Hardware Dev Simulator ($0 — Weeks 5-7)"]
        SIM_M["Python MQTT Multi-Farm Simulator<br/>(Replays MmCows / ActBeCalf CSVs)"]
        SIM_F["CLI Fault Injector<br/>(--inject-fever, --inject-fall, --inject-thi)"]
        SIM_C["FFmpeg Virtual RTSP Cameras<br/>(Looped Barn Videos -> MediaMTX)"]
        SIM_F --> SIM_M
    end

    subgraph S2["Stage 2: ESP32 Solderless Bench Prototypes (~$40-$65 — Weeks 8-10)"]
        E_ENV["Barn Env Hub (ESP32)<br/>SHT31 (Temp/RH/THI) + MQ-135 (NH3)"]
        E_COL["Wearable Collar Mockup (ESP32-S3)<br/>MPU6050 (3-Axis IMU ODBA) + DS18B20/TMP117 + Deep Sleep"]
        E_SIR["Local Offline Siren (ESP32)<br/>Active Buzzer + Red Strobe LED (GPIO 25)"]
    end

    subgraph S3["Stage 3: Commercial Farm Scale (LoRaWAN)"]
        LORA["Certified LoRaWAN Ear-Tags (HKT / Herdwize)<br/>AES-128 Radio (2-10km, 1-3yr Battery)"]
        CHIRP["LoRaWAN Gateway + ChirpStack Decoder<br/>(Converts Raw Bytes -> Standard Smart Farm JSON)"]
        LORA --> CHIRP
    end

    subgraph EDGE["Per-Farm On-Site Edge Box (Jetson Orin Nano Super / Local GPU)"]
        ING["Multi-Camera RTSP Ingest + Reconnect Watchdog"]
        CV_RUN["ONNX / TensorRT Species-Adaptive CV Runner<br/>(Includes Stage B Human Privacy Blur)"]
        RING["15s Circular RAM Video Ring Buffer<br/>(Exports 10-15s Blurred MP4 Clips)"]
        LMQTT["Local Barn Mosquitto Bridge"]
        SQLITE[("Local SQLite Offline Queue<br/>(status: pending -> synced)")]
        SYNC["Cloud Auto-Sync Client<br/>(mTLS MQTT + HTTPS Presigned Clips + Idempotency Keys)"]

        ING --> CV_RUN --> RING --> SQLITE
        LMQTT --> SQLITE
        SQLITE -- "WAN Online" --> SYNC
        SQLITE -- "WAN Offline + CRITICAL (<5s)" --> LMQTT
    end

    subgraph CLOUD["Central Backend & MediaMTX"]
        B_MQTT["Central MQTT Broker (mTLS + Per-Farm ACLs)"]
        B_API["FastAPI Clip Upload & Event Ingestion"]
        B_MTX["MediaMTX Streaming Relay"]
    end

    SIM_M -. "Dev JSON" .-> B_MQTT
    SIM_C -. "Virtual RTSP" .-> B_MTX
    E_ENV & E_COL --> LMQTT
    CHIRP --> LMQTT
    LMQTT -- "SIREN_ON Command" --> E_SIR
    SYNC --> B_MQTT & B_API
```

---

## 2. Hardware Pinout & Animal-Welfare Design Rules
- **Barn Env Hub (ESP32)**: `SHT31` via I2C (`3.3V`, `GND`, `SDA -> GPIO 21`, `SCL -> GPIO 22`) + `MQ-135` via ADC (`5V`, `GND`, `AOUT -> GPIO 34` with 3.3V-safe divider).
- **Wearable Collar Mockup (ESP32-S3)**: `MPU6050` via I2C (`GPIO 21/22`) + `DS18B20`/`TMP117` + 3.7V protected BMS LiPo + 60s `esp_deep_sleep` duty cycle (computes `ODBA` & tilt angle on-chip to save radio power).
- **Local Offline Siren (ESP32)**: Active Buzzer + Red LED (`+ -> GPIO 25`, `- -> GND`).
- **Animal Welfare Mandate**: Zero swallowed boluses; rounded, lightweight, thermally protected enclosures reviewed by **Dr. Mona Arafa** and a **licensed veterinarian** before any live-animal mounting.

---

## 3. Unified Wire Contract & Offline Resilience Guarantee
1. **Identical JSON Across All 3 Stages**: Virtual Simulator, ESP32 prototypes, and ChirpStack LoRaWAN decoders all publish to `smartfarm/{farm_id}/{edge_node_id}/telemetry/{wearable|environment}/{device_uid}` using the exact frozen schema in `../../infrastructure/contracts/mqtt/`.
2. **Pull-the-Internet-Cable Guarantee**:
   - All Edge CV inference runs 100% locally on the barn LAN.
   - Every event persists into **Local SQLite** BEFORE attempting cloud upload.
   - If rural 4G/fiber drops during a `CRITICAL` event, the Edge Agent publishes `{"action":"SIREN_ON","duration_sec":30}` over local LAN Mosquitto to activate the barn siren in `< 5 seconds`.
   - When WAN returns, pending rows and 10–15s clips replay chronologically using `idempotency_key` with **zero lost or duplicated alerts**.
