# AI Models (`ai_models`) — Technical Architecture Design

> **Target Repo**: [`../../../ai_models/`](../../../ai_models/)  
> **Editable Diagram**: [`ai_models_architecture.drawio`](./ai_models_architecture.drawio)  
> **Scope**: Dual-Stream AI Architecture uniting **Layer 2 Computer Vision (Edge Real-Time)**, **Layer 3 Sensor Time-Series ML (Cloud/Backend)**, **Multimodal Alert Fusion**, **Anti-Leakage Data Governance**, and **Active Learning**.

---

## 1. End-to-End Multi-Species AI Pipeline

```mermaid
flowchart TB
    subgraph DATA["Data Engineering & Anti-Leakage Governance"]
        D1["Public + Partner Farm Datasets<br/>(Five Herbivores, MmCows, ActBeCalf, AP-10K, ChickenVerse)"]
        D2["Format Harmonizers & EDA<br/>(Unified 9-Class Taxonomy + Sensor Parquet)"]
        D3["Strict Anti-Leakage Splits<br/>(Grouped ONLY by animal_id & recording_day)"]
        D4["PostgreSQL datasets & dataset_records + CVAT"]
        D1 --> D2 --> D3 --> D4
    end

    subgraph CV["Layer 2: On-Edge Computer Vision Pipeline (ONNX / TensorRT)"]
        VA["Stage A: Unified 9-Class Detector + Tracker<br/>RT-DETR / RF-DETR (Apache-2.0) or YOLO11 + ByteTrack"]
        VB["Stage B: Mandatory On-Edge Privacy Filter<br/>Gaussian-Blur Human Boxes in RAM BEFORE Clip Save"]
        VR{"Species-Adaptive<br/>AI Router"}
        VC1["Quadruped Branch<br/>(Cow, Buffalo, Sheep, Goat, Camel, Horse, Pig)<br/>1. Posture + Fallen Recumbency Timer<br/>2. SuperAnimal Pose -> Bi-LSTM Lameness<br/>3. Pairwise Proximity/Velocity -> Fighting"]
        VC2["Flock & High-Density Branch<br/>(Poultry & Crowded Pens)<br/>Dense Optical Flow + Clustering Heatmaps<br/>(Huddling / Dispersion / Immobile Bird)"]
        VA --> VB --> VR
        VR --> VC1 & VC2
    end

    subgraph SENSOR["Layer 3: Per-Animal Sensor Time-Series ML"]
        SF["Feature Engineering (15m / 1h Windows)<br/>IMU ODBA, Temp Compensation, Barn THI"]
        S1["Tier 1 (Day-1 Ready)<br/>14d Per-Animal EWMA & Z-Score<br/>Normalized by species_profiles"]
        S2["Tier 2 (Unsupervised ML)<br/>Isolation Forest + PyTorch LSTM Autoencoder"]
        S3["Tier 3 (Supervised Risk)<br/>LightGBM / XGBoost (Healthy / Suspected / High)"]
        SF --> S1 & S2 & S3
    end

    subgraph FUSION["Multimodal Fusion & Active Learning"]
        MF["Multimodal Rules & Escalation Engine<br/>Correlates CV + Sensor + THI + Persistence & Cooldown"]
        EX["Non-Diagnostic Explainability Prompt<br/>('Early-Warning Screening — Inspect Animal')"]
        AL["Active Learning Feedback Loop<br/>True / False / Vet Confirmed -> Retrain Local Breeds"]
        MF --> EX
    end

    VC1 & VC2 --> MF
    S1 & S2 & S3 --> MF
    AL --> D4
```

---

## 2. Clean Squad Ownership Boundary
- **Computer Vision (`computer_vision/` + Vision `evaluation/`)** — *Abdallah Alaa & Shady*: Consumes RTSP frames on Edge Box, enforces Stage B privacy blur in RAM, routes detections to Quadruped or Flock branch, and emits standardized Vision Event JSON over MQTT.
- **Data Eng, Sensor ML & Multimodal Fusion (`data_pipeline/` + `sensor_ml/` + `multimodal_fusion/`)** — *Ahmed Tarek & Abdelhady*: Cleans & versions datasets, enforces anti-leakage splits, maintains per-animal personal baselines & anomaly models, and fuses CV + Sensor + THI into prioritized alerts.

---

## 3. Core Scientific & Engineering Guardrails
1. **Zero Data Leakage**: Every dataset split in `data_pipeline/splits/` groups strictly by **`animal_id` and `recording_day/camera`** — never random frame shuffling.
2. **Commercial-Safe Licensing**: Prefer **Apache-2.0 RT-DETR / RF-DETR** + CC BY 4.0 datasets for commercial builds; isolate AGPL-3.0 / CC BY-NC datasets strictly to academic benchmarks in `data_pipeline/audit/`.
3. **Mandatory Privacy Before Persistence**: Unit tests verify zero unblurred `human` detections pass out of Stage B into any 10–15s MP4 ring-buffer clip.
4. **Honest Evaluation Protocol**: Always report metrics **per species** AND split by **Daytime vs. IR-Night**, plus **False Alarms per Camera per Day**, **Early Warning Lead Time**, and **Edge TensorRT FPS / VRAM**.
5. **Non-Diagnostic Output Contract**: Every model emits screening scores and plain-English prompts (`"Inspect Animal"`), never medical diagnoses.
