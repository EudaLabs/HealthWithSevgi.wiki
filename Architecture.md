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
| Frontend | React 18 + Vite | 7-step wizard UI, domain selector, charts |
| Backend | FastAPI | REST API, data processing, model orchestration |
| ML Engine | scikit-learn | 6 model implementations |
| Explainability | SHAP | Feature importance, patient explanations |
| Balancing | imbalanced-learn | SMOTE for class imbalance |
| Certificates | ReportLab | PDF certificate generation |

## API Endpoints (Planned)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Health check |
| GET | `/datasets` | List built-in datasets |
| GET | `/datasets/{domain}` | Get dataset for a domain |
| POST | `/datasets/upload` | Upload custom CSV |
| POST | `/preprocess` | Apply preprocessing |
| POST | `/train` | Train model |
| GET | `/results/{session_id}` | Get results |
| POST | `/explain` | SHAP explanations |
| POST | `/certificate` | Generate PDF certificate |

## Key Design Decisions

1. **Session-based storage** — All data stays in browser session; no persistent database
2. **Real-time retraining** — Auto-retrain on slider change for interactive learning
3. **Domain-agnostic backend** — Same pipeline for all 20 clinical domains
4. **Privacy-first** — Uploaded data never persists; processed in-memory only
