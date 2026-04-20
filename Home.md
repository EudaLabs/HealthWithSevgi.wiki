# HealthWithSevgi — Wiki Home

> **ML Visualization Tool for Healthcare Professionals**
> SENG 430 · Software Quality Assurance · Çankaya University · Spring 2025-2026

Welcome to the project wiki! This is the central hub for all documentation, meeting notes, architecture decisions, and sprint retrospectives.

## 📚 Pages

| Page | Description |
|------|-------------|
| [[Home]] | This page — project overview and navigation |
| [[Team]] | Team members, roles, and contact info |
| [[Architecture]] | System architecture, service map, tech decisions |
| [[API]] | REST API reference — endpoints, request/response schemas, error codes |
| [[Meeting Notes]] | Weekly meeting notes and stand-up summaries |
| [[Sprint 1]] | Sprint 1 — backlog, goals, deliverables, retrospective |
| [[Sprint 2]] | Sprint 2 — Steps 1–3, QA reports, metrics, retrospective |
| [[Sprint 3]] | Sprint 3 — Steps 4–5, 8 ML models, QA (46 TC), retrospective |
| [[Sprint 4]] | Sprint 4 — Steps 6–7, Explainability, Ethics & Bias, PDF Certificate, retrospective |
| [[Sprint 5]] | Sprint 5 — Polish, Lighthouse 93/100, Docker, Gemma 4 insights, user testing, jury |
| [[Final Submission]] | Week 11 jury showcase — checklist, live surfaces, 10-min deck outline, FE prep |
| [[Accessibility Log]] | Sprint 5 WCAG 2.1 AA fix log — 91 → 100 with before/after diffs |
| [[Domain Clinical Review]] | Clinical justification table for all 20 medical specialties |
| [[Clinical Tooltip Review]] | Sprint 3 deliverable — clinical tooltips for all 8 model parameter panels |

## 🏥 Project Overview

An interactive, browser-based tool that guides healthcare professionals through a **7-step ML pipeline**:

1. **Clinical Context** — Choose a medical specialty (20 domains)
2. **Data Exploration** — Upload CSV or use built-in datasets
3. **Data Preparation** — Handle missing values, normalise, split
4. **Model & Parameters** — Select from 8 ML models, tune via sliders
5. **Results** — Performance metrics, confusion matrix, ROC curve
6. **Explainability** — Feature importance + SHAP explanations
7. **Ethics & Bias** — Subgroup fairness audit + EU AI Act checklist

## 🛠 Tech Stack

- **Frontend:** React 18 + Vite + TypeScript
- **Backend:** FastAPI (Python 3.12)
- **ML Engine:** scikit-learn + XGBoost + LightGBM (8 classifiers)
- **Explainability:** SHAP
- **PM:** Jira
- **Design:** Figma

## 🔗 Quick Links

- [GitHub Repository](https://github.com/EudaLabs/HealthWithSevgi)
- [SETUP.md](https://github.com/EudaLabs/HealthWithSevgi/blob/main/SETUP.md)
- [Jira Board](https://berfindurualkan.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog)
- [Figma Designs](https://www.figma.com/design/1K1Dw8PC6P98NZAa30DzII/430-HealthWithSevgi?node-id=0-1)
- [Live Demo](https://huggingface.co/spaces/0xBatuhan4/HealthWithSevgi)
