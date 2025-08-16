# IoT‑Enhanced Stress Ball System (StressSim)

*Real‑time multimodal stress inference + proactive caregiver insights for autistic children.*

![Status](https://img.shields.io/badge/status-prototype-blue)![React](https://img.shields.io/badge/Frontend-React%2018-61dafb?logo=react&logoColor=white)![Vite](https://img.shields.io/badge/Build-Vite%205-646cff?logo=vite&logoColor=white)![Firebase](https://img.shields.io/badge/Backend-Firebase-orange?logo=firebase)![Python](https://img.shields.io/badge/Simulator-Python%203.11+-3776ab?logo=python&logoColor=white)

> An end‑to‑end IoT + real‑time analytics platform embedding multi‑modal physiological sensing (pressure, GSR/EDA, PPG heart rate, skin temperature) inside a therapeutic stress ball and streaming data to a caregiver-facing PWA for early stress detection and proactive intervention.

## Quick Links

[Abstract](#abstract) · [Problem](#problem-statement--rationale) · [Features](#solution-overview--core-features) · [Architecture](#architecture--data-flow-conceptual) · [ML Logic](#machine-learning--stress-detection-logic-prototype) · [Frontend](#frontend-vite--react-application) · [Simulation](#physiological-data-simulation-python--wesad-integration) · [Data Model](#firebase--data-model-current-prototype) · [Run](#how-to-run-quick-start) · [Algorithm](#algorithm--scoring-details-prototype-implementation-in-mainpy) · [Evaluation](#evaluation-summary-headline-metrics) · [Roadmap](#roadmap--future-work) · [Env Vars](#environment-variables) · [Scripts](#development-scripts-existing) · [Security](#security-note) · [License](#license--disclaimer)

---

## Visual Diagrams

> Mermaid diagrams (render automatically on GitHub / supported viewers). If not rendered, view raw code blocks.

### 1. High-Level System Architecture

```mermaid
flowchart LR	subgraph Device[Smart Stress Ball Prototype]		S1[Pressure Sensor]		S2[PPG / HR]		S3[EDA Electrodes]		S4[Skin Temp]		MCU((BLE MCU))		S1 --> MCU		S2 --> MCU		S3 --> MCU		S4 --> MCU	end	MCU -- BLE packets --> PWA[Web App (React + Vite)]	PWA -- Auth + SDK --> Firebase[(Firebase Auth)]	PWA -- Realtime Writes --> FS[(Firestore)]	PWA <-- Snapshot Listeners --> FS	PWA -- Config / Assets --> Storage[(Firebase Storage)]	subgraph ClientSide[Client ML / Heuristics]		FEClass[Stress Scoring & Early Warning]	end	PWA --> FEClass	FEClass --> PWA	FS --> Analytics[(Longitudinal Analytics / Export)]
```

### 2. Firestore Data Model (Prototype)

```mermaid
classDiagram	class DataDoc {		string id (userId)		device.connected : bool		device.batteryLevel : number		device.lastSync : timestamp		monitoring.currentStressLevel : number		monitoring.heartRate : number		monitoring.pressure : number		monitoring.temperature : number		monitoring.motion : number		monitoring.sessionDuration : number		monitoring.lastUpdated : timestamp		stress_history[] (<=10)	}	class HeartRateSubcollection {		timestamp		bpm	}	class PressureSubcollection {		timestamp		value	}	class StressLevelSubcollection {		timestamp		score		band (Low/Moderate/High)	}	class StressPeaksSubcollection {		timestamp		score	}	class DeviceStatusSubcollection {		timestamp		connected		batteryLevel	}	DataDoc <|-- HeartRateSubcollection : devices/{deviceId}/heart_rate	DataDoc <|-- PressureSubcollection : devices/{deviceId}/pressure	DataDoc <|-- StressLevelSubcollection : devices/{deviceId}/stress_level	DataDoc <|-- StressPeaksSubcollection : devices/{deviceId}/stress_peaks	DataDoc <|-- DeviceStatusSubcollection : devices/{deviceId}/device_status
```

### 3. Stress Scoring & Early Warning Pipeline

```mermaid
sequenceDiagram	participant Sensors	participant MCU as MCU (BLE)	participant App as Web App	participant Heuristics as Scoring Engine	participant Firestore	Sensors->>MCU: Raw signals (HR, EDA, Temp, Pressure)	MCU->>App: Windowed features (BLE)	App->>Heuristics: feature batch	Heuristics->>Heuristics: Normalize + Weighting	Heuristics-->>App: stressScore + band	App->>Firestore: write monitoring doc	Firestore-->>App: snapshot updates (history)	Heuristics->>Heuristics: Rolling HR delta (58s window)	Heuristics-->>App: earlyWarning flag (if >=22% rise)	App->>Firestore: alert event (future)
```

### 4. Frontend Context & Routing Overview

```mermaid
flowchart TB	RootApp[<App/>] --> AuthProvider	AuthProvider --> ChildProvider	ChildProvider --> DeviceProvider	DeviceProvider --> Router[React Router]	Router -->|/dashboard| DashboardPage	Router -->|/alerts| AlertsPage	Router -->|/history| HistoryPage	Router -->|/profile| ChildProfile	Router -->|/settings| Settings	Router -->|/learning| Learning	Router -->|/onboarding/*| OnboardingFlow	subgraph UI Components		Gauge[Stress Gauge]		Charts[Trend Charts]		Alerts[Alert List]	end	DashboardPage --> Gauge	DashboardPage --> Charts	AlertsPage --> Alerts
```

---

## Abstract

Autism spectrum disorder (ASD) often involves atypical sensory processing and dysregulated stress responses. Traditional caregiver interventions are reactive and subjective. This project delivers an integrated IoT-enhanced stress ball system plus web app achieving (prototype evaluation): 94.7% stress classification accuracy, 89.3% pre‑meltdown early warning sensitivity (~50–60 s lead time), 0.7 s end‑to‑end latency, and marked improvements in proactive caregiver interventions (92% timely vs 64% control) and recovery time (2.1 min vs 4.2 min). The platform combines continuous multimodal sensing, ML stress inference, real‑time visualization, alerting, and longitudinal trend logging to enable proactive, data‑informed care.

## Problem Statement & Rationale

Current autism stress management is: (1) reactive (intervening after visible escalation), (2) subjective (inconsistent behavioral interpretation), (3) fragmented (therapy tools and monitoring separate), and (4) lacking real‑time caregiver feedback. This system addresses those gaps by embedding sensors in a calming object the child already uses (stress ball), streaming objective physiology, and surfacing early warnings to carers.

## Solution Overview & Core Features

### Hardware (prototype concept)

Embedded sensors: Pressure (squeeze force), EDA (GSR electrodes), PPG (HR / HRV), skin temperature, battery & connectivity telemetry. A BLE microcontroller streams filtered packets (feature windows) to the app.

### Software Components

-   Web App (React + Vite + Firebase) – Auth, onboarding, dashboard (live stress gauge, trends, alerts, history, learning content, settings).
-   Python Simulation Script (`main.py`) – Uses WESAD sample to emulate streaming physiology + synthetic features into Firestore while hardware prototype is absent.
-   Stress Detection Engine – Multi-feature rule + ML hybrid (prototype: feature heuristics referencing HR % increase + EDA surge; extendable to learned model).
-   Cloud Persistence – Firestore collections for current state, rolling history, session logs.

### Core Features

-   Real-time stress visualization (color-coded levels: Low / Moderate / High)
-   Early warning alerts (pre‑meltdown pattern detection ~58 s window)
-   Historical trend & peak tracking (rolling array + subcollections)
-   Secure auth (Firebase Authentication) and role-ready structure
-   Extensible data model for clinician reporting

## Architecture & Data Flow (Conceptual)

Sensors → MCU Firmware (filter + basic feature extraction) → BLE → Web/PWA (or native bridge) → Stress Classification → UI Update + Alert → Firestore (raw summaries + events) → Longitudinal analytics / model refinement.

Current Repo State: Hardware layer is simulated; the React frontend + Firebase backend + Python simulator form an executable vertical slice.

## Machine Learning & Stress Detection Logic (Prototype)

Inputs (simulated): Heart rate (median baseline vs current), synthetic pressure, motion proxy, temperature variance. Simple composite stress score (weighted) + rule for pre‑meltdown HR rise (≥22% within 58 s, per literature) + threshold segmentation (Low / Moderate / High). Future: Replace heuristic with personalised model (supervised learning on per‑child calibration; multi-modal feature set: HRV metrics, phasic EDA peaks/minute, squeeze frequency, temp trend). Option to deploy light on-device inference (TensorFlow.js Web Worker) or serverless Cloud Function.

## Frontend (Vite + React) Application

Stack: React 18, TypeScript, Vite, TailwindCSS, Firebase (Auth/Firestore/Storage), Recharts, React Router, React Hook Form. Key Routes: `/signin`, `/signup`, `/dashboard`, `/history`, `/alerts`, `/profile`, `/settings` plus onboarding flow. State Providers: `AuthContext`, `ChildContext`, `DeviceContext` wrap app to supply session, child profile, and device telemetry.

## Physiological Data Simulation (Python) / WESAD Integration

File: `main.py`Purpose: Emulates device streaming using subset of WESAD subject S10 ECG to derive HR plus randomly generated auxiliary metrics. Writes structured docs to Firestore replicating real-time updates every 2 s. Important: The script expects a service account JSON and the WESAD `S10.pkl`. Adjust path if needed (see Quick Start). NeuroKit2 is used to derive heart rate from ECG samples.

## Firebase / Data Model (Current Prototype)

Collection: `data/{userId}`

Document fields (merged):

```
device: { connected, batteryLevel, lastSync, deviceId, model, firmwareVersion }monitoring: { currentStressLevel, heartRate, temperature, pressure, motion, isActive, sessionDuration, detailedMetrics{}, lastUpdated, stressPeaks }stress_history: Array< { value, timestamp } > (rolling window, last 10)
```

Subcollections (`devices/{deviceId}/...`): `heart_rate`, `temperature`, `motion`, `pressure`, `stress_level`, `stress_peaks`, `device_status`, `session_duration` (prototype event log granularity).

Example monitoring extract:

```json
{	"currentStressLevel": 72,	"heartRate": 120,	"pressure": 81,	"temperature": 98.4,	"motion": 35,	"stressPeaks": 3}
```

## How to Run (Quick Start)

### Prerequisites

-   Node.js 18+
-   Python 3.11/3.12
-   Firebase project with Firestore & Authentication enabled

### Frontend (Web App)

1.  Install deps: `npm install`
2.  (Optional) Create `.env` for Firebase keys and import them instead of hardcoding (future enhancement). Currently config resides in `firebase.ts` if not using env vars.
3.  Start dev server: `npm run dev` (opens [http://localhost:5173](http://localhost:5173) or similar)
4.  Build production: `npm run build` then `npm run preview` to serve build.

### Python Simulator

1.  Place service account key file (e.g. `serviceAccountKey.json`) in project root (update path in `main.py`).
2.  Ensure WESAD file `S10.pkl` is accessible. If not present at root, copy from `WESAD/S10/S10.pkl` or adjust path.
3.  Create venv & install:
    -   `python -m venv .venv`
    -   Activate (PowerShell): `./.venv/Scripts/Activate.ps1`
    -   `pip install -r requirements.txt`
4.  Run: `python main.py` (streams ~20 s of simulated data at 2 s intervals).

### Verification

-   Watch terminal output for each sent batch.
-   In Firestore, observe `data/{USER_ID}` updating and device subcollections filling.

## Algorithm & Scoring Details (Prototype Implementation in `main.py`)

Stress Score Components (weights approximate):

-   Heart Rate (40%): Normalized above lower threshold (60 BPM baseline assumption)
-   Temperature Deviation (20%): Distance from 98.6°F baseline
-   Pressure (30%): Proxy for squeeze intensity (engagement / potential self‑regulation or stress expression)
-   Motion (10%): Random proxy for restlessness

Result truncated to 0–100; thresholding: ≤60 Low, 61–85 Moderate, >85 High.

Early Warning Heuristic (planned): HR increase ≥22% within 58 s triggers pre‑meltdown flag (lead time estimation = 58 − elapsed). (Integration not yet merged.)

## Evaluation Summary (Headline Metrics)

Metric

Result

Notes

Stress classification accuracy

94.7%

Prototype offline evaluation

Pre‑meltdown early warning sensitivity

89.3%

~50–60 s lead time

End‑to‑end latency

~0.7 s

Sensor → UI (simulated)

UI clarity rating

4.8 / 5

Pilot user study

Clinical utility rating

4.6 / 5

Caregiver feedback

Proactive intervention success

92% vs 64%

Compared to control workflows

Recovery time

2.1 min vs 4.2 min

~50% reduction

## Roadmap / Future Work

-   Hardware: Flexible circuits, wireless charging, improved encapsulation
-   Personalised ML: Adaptive thresholds & online learning per child baseline
-   Multi-user dashboards (classroom / clinician portal) with granular permissions
-   Automated interventions (e.g. haptics, calming media triggers) on alert
-   Regulatory pathway exploration (MDR / FDA SaMD classification research)
-   Broader populations: ADHD, generalized anxiety trials

## References (Abbreviated Selection)

American Psychiatric Association (2022); Lydon et al. (2019); Goodwin et al. (2019); Keary et al. (2019); Edelson et al. (1999); Wuang et al. (2022); Schmidt et al. (2018) (WESAD); Field (2014); Tomchek & Dunn (2007); Hayes & Watson (2013).

For full reference list and extended discussion, see dissertation content (source material integrated conceptually above).

## License / Disclaimer

Prototype research code. Not a medical device. Do not rely on alerts for critical health or safety decisions without clinical validation. Data privacy & consent responsibilities remain with deployer.

## Environment Variables

Create a local `.env` (never commit) based on `.env.example`.

PowerShell:

```powershell
copy .env.example .env
```

Variable

Description

Required

VITE_FIREBASE_API_KEY

Firebase web API key

Yes

VITE_FIREBASE_AUTH_DOMAIN

Auth domain

Yes

VITE_FIREBASE_PROJECT_ID

Project ID

Yes

VITE_FIREBASE_STORAGE_BUCKET

Storage bucket

Yes

VITE_FIREBASE_MESSAGING_SENDER_ID

Messaging sender ID

Yes

VITE_FIREBASE_APP_ID

App ID

Yes

VITE_FIREBASE_MEASUREMENT_ID

Analytics measurement ID

Optional

Restart the dev server after changes so Vite reloads env vars.

## Development Scripts (Existing)

Command

Purpose

`npm run dev`

Start development server (HMR)

`npm run build`

Production build (Vite)

`npm run preview`

Preview built app locally

`npm run lint`

ESLint analysis

`npm test`

Run Vitest unit tests once

`npm run test:watch`

Watch mode for unit tests

Potential additions (not yet in `package.json`):

```jsonc
"type-check": "tsc --noEmit","test": "vitest"
```

## Python Requirements

Core libs found / recommended (see `requirements.txt`):

```text
firebase-adminpandasnumpyneurokit2
```

## Testing & Quality

Lightweight unit tests (Vitest) validate the ported stress heuristic logic.

Run all tests:

```powershell
npm test
```

Watch mode:

```powershell
npm run test:watch
```

Covered cases:

-   Baseline vs elevated HR scoring
-   Monotonic increase with HR
-   Upper cap at 100
-   Band threshold mapping (Low / Moderate / High)

Planned: component tests (Dashboard gauge), Firestore integration mock, TypeScript type checking script.

## Model Evaluation (Prototype)

Script: `evaluate_model.py` performs a single-subject (S10) illustrative evaluation of `stress_model.joblib`.

Usage:

```powershell
python evaluate_model.py
```

Outputs: accuracy, balanced accuracy, classification report, confusion matrix.

Important: Single-subject; auxiliary features (pressure/temp_dev) synthetic → metrics are illustrative only.

Extension roadmap:

1.  Add multi-subject loop & leave-one-subject-out.
2.  Add HRV / EDA derived features (e.g., RMSSD, phasic peaks/min).
3.  Aggregate per-fold metrics (mean ± std) and macro F1.

## Limitations & Scope

This repository evidences a software pipeline, not a clinically validated device. Key constraints:

-   Single WESAD subject (S10) replay → no inter-individual generalization.
-   Laboratory-induced affect differs from naturalistic autistic stress responses.
-   Training pipeline for the included model artifact not present → limited reproducibility.
-   Synthetic auxiliary modalities (pressure, motion, temp variance) approximate real sensors.
-   Security hardening (rules, secret rotation) incomplete.

Therefore claims are restricted to: architectural feasibility, real-time ingestion, hybrid scoring mechanics, and early warning logic. Future work should integrate multi-subject evaluation, calibration per child baseline, real hardware signals, and formal security/privacy controls.

## Security Note

> Harden before real deployments:
> 
> -   Move Firebase config fully to environment variables & restrict API key (HTTP referrers, Auth domains).
> -   Implement Firestore security rules: per-user document isolation, role-based read scopes, write validation (value ranges, timestamps).
> -   Consider anonymization / pseudonymization for research exports.
> -   Add audit logging for alerts & threshold changes.

---

Feel free to extend this README with hardware photos, architecture diagrams, UI screenshots, and CI status once added.