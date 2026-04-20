# Architecture

## System Overview

```
┌───────────────────────────────────────────┐
│              Browser (Client)              │
│  ┌───────────────────────────────────────┐ │
│  │       React 18 + Vite Frontend        │ │
│  │  Step1 │ Step2 │ Step3 │ ... │ Step7  │ │
│  └───────────────┬───────────────────────┘ │
│                  │ REST API (JSON)          │
└──────────────────┼─────────────────────────┘
                   │
┌──────────────────┼─────────────────────────┐
│           FastAPI Backend                   │
│  ┌───────────────┼───────────────────────┐  │
│  │         API Routers                    │  │
│  │ /datasets /preprocess /train /explain  │  │
│  └───────────────┬───────────────────────┘  │
│  ┌───────────────┼───────────────────────┐  │
│  │       ML Services Layer                │  │
│  │ scikit-learn │ imbalanced-learn │ SHAP │  │
│  └───────────────────────────────────────┘  │
│  ┌───────────────────────────────────────┐  │
│  │     Session Storage (in-memory)        │  │
│  └───────────────────────────────────────┘  │
└───────────────────────────────────────────┘
```

## Layers

| Layer | Technology | Responsibility |
|-------|-----------|----------------|
| Frontend | React 18 + Vite + TypeScript | 7-step wizard UI, domain selector, charts (Recharts) |
| State | TanStack React Query + `useState` | Server cache + single `WizardState` object in `App.tsx` |
| Backend | FastAPI (Python 3.12) | REST API, data processing, model orchestration |
| ML Engine | scikit-learn + XGBoost + LightGBM | **8** model implementations |
| Explainability | SHAP | Global feature importance + single-patient waterfall |
| Balancing | imbalanced-learn | SMOTE for class imbalance |
| Insights | MedGemma / Gemini (via `InsightService`) | LLM-powered clinical interpretation |
| Certificates | ReportLab | PDF certificate generation (EU AI Act) |

## Backend Service Map

Singleton services attached to `app.state` in `backend/app/main.py` and accessed in routers via `request.app.state.<service>`.

| Service | File | Purpose |
|---------|------|---------|
| `DataService` | `services/data_service.py` | CSV upload, explore, preprocess (split/normalise/SMOTE/outliers) |
| `MLService` | `services/ml_service.py` | Train + evaluate 8 models, session storage, comparison list |
| `ExplainService` | `services/explain_service.py` | SHAP global importance, patient waterfall, What-If |
| `EthicsService` | `services/ethics_service.py` | Subgroup fairness, bias detection, EU AI Act checklist |
| `InsightService` | `services/insight_service.py` | LLM clinical insights, case studies, EU AI Act commentary |
| `CertificateService` | `services/certificate_service.py` | ReportLab PDF generation |
| `specialty_registry` | `services/specialty_registry.py` | Static registry of 20 specialties |

## Router Split

All endpoints are prefixed with `/api`:

| Router | File | Endpoints |
|--------|------|-----------|
| Data | `routers/data_router.py` | `/specialties`, `/explore`, `/prepare` |
| ML | `routers/ml_router.py` | `/train`, `/compare/*`, `/models/*` |
| Explain | `routers/explain_router.py` | `/explain/*`, `/ethics/*`, `/insights/*`, `/generate-certificate` |

See **[[API]]** for the full endpoint reference (request/response schemas, error codes, typical flow).

## Key Design Decisions

1. **Session-based in-memory storage** — All data stays in an LRU cache on the backend; no persistent database.
2. **Real-time retraining** — Auto-retrain on slider change, debounced at 300 ms for interactive learning.
3. **Domain-agnostic backend** — Same pipeline for all 20 clinical domains; `specialty_registry` drives UI labels.
4. **Privacy-first** — Uploaded CSVs never persist; processed in-memory only. CORS is locked to the dev frontend origins.
5. **Single-process deployment** — For HuggingFace Spaces, `hf-space/main_hf.py` serves the FastAPI API and the built React SPA from one uvicorn process on port `7860`.
