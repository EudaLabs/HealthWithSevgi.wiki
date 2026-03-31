# Sprint 4

**Duration:** Mar 31 – Apr 15, 2026
**Goal:** Step 6 (Explainability) and Step 7 (Ethics & Bias) fully functional

## Deliverables

| # | Deliverable | Format | Status |
|---|-------------|--------|--------|
| 1 | Feature Importance Chart | GitHub — horizontal bars, clinical names, sorted descending | DONE |
| 2 | Clinical Sense-Check Banner | GitHub — domain-specific text for all 20 domains | DONE |
| 3 | Patient Selector + Waterfall | GitHub — dropdown with 3 test patients, SHAP waterfall | DONE |
| 4 | Caution and Info Banners | GitHub — amber caution + blue what-if banner | DONE |
| 5 | Domain Clinical Review | GitHub Wiki — 20-domain table | DONE |
| 6 | Subgroup Table | GitHub — gender/age rows, Fairness column | DONE |
| 7 | Bias Auto-Detection Banner | GitHub — red banner when sensitivity gap >10pp | DONE |
| 8 | EU AI Act Checklist | GitHub — 8 items, 2 pre-checked, toggleable | DONE |
| 9 | Training Data Chart | GitHub — dataset vs population bars, >15pp warning | DONE |
| 10 | AI Failure Case Studies | GitHub — 3 cards: red/amber/green | DONE |
| 11 | PDF Certificate Generation | GitHub — POST /api/generate-certificate | DONE |
| 12 | Backend Tests | 3 test files, 28 test cases | DONE |

## Live Demo

- **HuggingFace Space:** https://huggingface.co/spaces/0xBatuhan4/HealthWithSevgi
- **Docker:** `docker run -p 7860:7860 ghcr.io/eudalabs/healthwithsevgi:latest`

## Sprint 4 Metrics

| Metric | Target | Result |
|--------|--------|--------|
| Bias Detection Accuracy | Banner hidden ≤10pp; visible >10pp | PASS |
| Checklist Toggle | 8 items, 2 pre-checked, all toggleable | PASS |
| Certificate Content | Correct domain, model, 6 metrics for 3 domains | PASS |
| Certificate Generation Time | < 10 seconds | PASS |
| End-to-End Flow | Steps 1–7, no reload, zero crashes | PASS |
| Clinical Language Audit | 0 raw column names visible | PASS |
| Domain Count (Steps 6–7) | Explainability and bias update for all 20 domains | PASS |
| Backend Test Coverage | All tests passing | 178/178 — PASS |

## Step 6 — Explainability

### Global Feature Importance

- SHAP-based horizontal bar chart sorted by importance (descending)
- Clinical display names only — zero raw column names visible to end user
- Values displayed in 0.00–1.00 range
- Colour-coded: blue bars for risk-increasing features, teal for risk-decreasing
- "Show All Features" toggle to expand beyond top 10
- Method label (shap_tree, shap_linear, shap_kernel, permutation)

### Clinical Sense-Check Banner

- Green banner below the chart with domain-specific top-feature explanation
- Updates correctly when switching between all 20 medical specialties
- Example: "Ejection fraction is a well-established predictor of heart failure outcomes — values below 35% indicate severely reduced cardiac function."
- Shows percentage of model decisions explained by top 5 features

### Patient Selector + Waterfall

| Component | Spec | Implementation |
|-----------|------|----------------|
| Selector type | Dropdown with 3 test patients | `<select>` with low/medium/high risk |
| Patient selection | Risk-stratified | Lowest prob (low), closest to 0.5 (medium), highest prob (high) |
| Auto-explain | On selection change | Dropdown onChange triggers fetchPatientExplanation |
| Waterfall bars | Red/green colour-coded | Red = increases risk, green = decreases risk |
| Labels | Plain language | "Fasting Glucose elevated (148.00)" style |
| Clinical summary | Auto-generated text | "This patient was classified as '1' with probability of 78.3%..." |

### What-If Analysis Banner

- Blue info banner (`borderLeft: 4px solid var(--info)`)
- Feature dropdown populated from top 5 global importance features
- Numeric input for new value
- "Simulate" button triggers `POST /api/explain/what-if`
- Result shows probability shift with directional colour coding:
  - Red background + "▲ Risk Increased" when shift > 0
  - Green background + "▼ Risk Decreased" when shift < 0
  - Neutral for no change
- Displays: "If [Clinical Name] changed from [old] to [new], the predicted probability would shift from X% to Y% (±Z pp)"

### Caution Banner

- Amber warning: "Individual explanations reflect statistical associations only — always apply clinical judgement."
- Bottom reminder: "These explanations show associations between measurements and outcomes in the training data — they do not prove causation."

### Continue to Step 7

- Green CTA button: "Continue to Step 7 — Ethics & Bias →"
- Uses `onNext` prop for navigation

## Step 7 — Ethics & Bias

### Subgroup Performance Table

| Column | Description |
|--------|-------------|
| Patient Group | Male, Female, 18–60, 61–75, 76+ |
| Sample n | Number of test patients in subgroup |
| Accuracy | Colour-coded: green ≥65%, amber ≥50%, red <50% |
| Sensitivity | Colour-coded with same thresholds |
| Specificity | Colour-coded |
| Precision | Colour-coded |
| F1 | Colour-coded |
| Fairness | ✓ OK / ⚠ Review / ✗ Action Needed |

### Bias Auto-Detection Banner

- **Red full-width alert** appears when any subgroup sensitivity is >10pp below overall
- **Green success banner** appears when all groups are within threshold
- Message format: "Bias Detected: Sensitivity for [Group] patients (X%) is Y percentage points lower than the overall sensitivity (Z%). This model should NOT be deployed until this gap is addressed."
- Threshold: `BIAS_SENSITIVITY_GAP_THRESHOLD = 0.10` (10pp)

### EU AI Act Compliance Checklist

| # | Item | Pre-checked |
|---|------|-------------|
| 1 | Model outputs include explanations (completed in Step 6) | ✅ Yes |
| 2 | Training data source is documented (shown in Step 2) | ✅ Yes |
| 3 | Subgroup bias audit completed | No |
| 4 | Human oversight plan defined | No |
| 5 | Patient data privacy protected (GDPR) | No |
| 6 | Plan to monitor model performance over time | No |
| 7 | Pathway defined for reporting AI-related incidents | No |
| 8 | Clinical validation completed before real-world use | No |

- Progress bar showing completion percentage
- "All complete" badge when 8/8 checked
- Toggle state persisted via `POST /api/ethics/checklist`

### Training Data Representation

- Grouped bar chart: dataset gender distribution vs. population norms (50/50)
- **Amber warning banner** below chart when any group deviates >15pp from population norm
- Threshold: `REPRESENTATION_GAP_THRESHOLD_PP = 15.0`
- Warning format: "[Group] representation (X%) deviates from population norm (Y%) by Zpp"

### AI Failure Case Studies

| Case | Severity | Border | Badge |
|------|----------|--------|-------|
| Pulse Oximeter Bias in COVID-19 Patients | failure | Red (`var(--danger)`) | badge-danger |
| Sepsis Alert Algorithm Over-Alerting | near_miss | Amber (`#b36800`) | badge-warning |
| Dermatology AI Underperforming on Dark Skin | prevention | Green (`var(--success)`) | badge-success |

- Expandable cards with "FULL DETAILS" toggle
- Each expanded view shows: What Happened, Impact, Lesson Learned

### PDF Certificate Generation

- Endpoint: `POST /api/generate-certificate`
- Inputs: model_id, session_id, checklist_state, clinician_name, institution
- Output: PDF download via ReportLab
- Content: domain, model type, 6 performance metrics, bias findings, checklist status
- Gated: requires Steps 1–6 completed before download enabled

## Key Technical Decisions

- **What-If uses predict_proba only** — no SHAP recalculation needed, instant response for live demo
- **Sample patients selected by risk stratification** — low (min prob), medium (closest to 0.5), high (max prob)
- **Two separate thresholds** — 10pp for bias detection, 15pp for representation gap
- **Case study severity drives card colour** — failure → red, near_miss → amber, prevention → green
- **Certificate generated server-side** — ReportLab PDF, no client-side rendering

## Backend Test Coverage

| Test File | Test Cases | Coverage |
|-----------|------------|----------|
| test_step6_explainability.py | 14 | Global importance, patient explanation, What-If, sample patients |
| test_step7_ethics.py | 9 | Ethics endpoint, case study severity, checklist toggle |
| test_certificate.py | 5 | PDF generation, content type, magic bytes, checklist state |
| **Total** | **28** | Steps 6, 7, Certificate |
| **Full Suite** | **178** | All passing |

## Deadline

Tuesday, April 15, 2026
