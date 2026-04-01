# Sprint 2

**Duration:** Mar 5 – Mar 18, 2026
**Goal:** Steps 1–3 fully functional (Clinical Context, Data Exploration, Data Preparation)

## Deliverables

| # | Deliverable | Format | Status |
|---|-------------|--------|--------|
| 1 | Working App — Steps 1–3 | GitHub + Live Demo | DONE |
| 2 | Column Mapper Modal | Validate → Save → Gate Step 3 | DONE |
| 3 | Step 3 Before/After Charts | Normalisation bars + SMOTE bars + green banner | DONE |
| 4 | Test Report — Sprint 2 | PDF (see below) | DONE |
| 5 | Progress Report | [Weekly Progress Report (PDF)](Sprint2_Weekly_Progress_Report.pdf) | DONE |

## Live Demo

- **HuggingFace Space:** https://huggingface.co/spaces/0xBatuhan4/HealthWithSevgi
- **Docker:** `docker run -p 7860:7860 ghcr.io/eudalabs/healthwithsevgi:latest`

## Sprint 2 Metrics

| Metric | Target | Result |
|--------|--------|--------|
| CSV Upload Success Rate | 100% correct handling (5 valid + 5 invalid) | PASS |
| Column Mapper Gate | Step 3 blocked before save; accessible after — 0 bypass bugs | PASS |
| Step 3 Controls | All 4 dropdowns + slider functional | PASS |
| Domain Count (Step 1) | All 20 domains return correct clinical context | PASS |
| Test Coverage | 100% of completed stories have passing tests | PASS |

## Step 3 Controls (4 Dropdowns + Slider)

| Control | Type | Options |
|---------|------|---------|
| Train/Test Split | Slider | 60%–90% (step 5%) |
| Missing Values Strategy | Dropdown | Median / Mode / Remove Patients |
| Normalisation | Dropdown | Z-Score / Min-Max / None |
| SMOTE Oversampling | Dropdown | Disabled / Enabled |
| Outlier Handling | Dropdown | None / IQR Clipping / Z-Score Clipping |

## QA Test Reports

| Report | Date | Tester | Result |
|--------|------|--------|--------|
| [Sprint2 QA Report v1 — Pre-Fix](Sprint2_QA_Report_v1_Pre-Fix.pdf) | 09.03.2026 | Berfin Duru Alkan | 23 PASS / 4 FAIL / 1 PARTIAL |
| [Sprint2 QA Report v2 — Post-Fix](Sprint2_QA_Report_v2_Post-Fix.pdf) | 15.03.2026 | Berfin Duru Alkan | 28 PASS / 0 FAIL |

### Bugs Found & Fixed

| Bug ID | Description | Related Test | Fix Status |
|--------|-------------|-------------|------------|
| BUG-01 | CSV < 10 rows not rejected | TC-S2-011 | FIXED |
| BUG-02 | CSV without numeric columns not blocked | TC-S2-013 | FIXED |
| BUG-03 | Step 3 navigation before column mapping save | TC-S2-015 | FIXED |
| BUG-04 | Step 3 bypass without mapper save confirmation | TC-S2-019 | FIXED |
| BUG-05 | Normalization chart not displayed after apply | TC-S2-026 | FIXED |

## Key Technical Decisions

- **Dropdown controls** — Sprint 2 requires 4 dropdowns + slider; all radio buttons and toggles converted to `<select>` elements
- **Outlier handling** — Added as 4th dropdown (IQR clipping / Z-Score clipping) with backend support
- **Before/After bar charts** — Recharts horizontal BarChart for normalisation and SMOTE comparison
- **HuggingFace deployment** — Docker-based, auto-deployed via GitHub Actions on release

## Deadline

Wednesday, March 18, 2026 — 13:00
