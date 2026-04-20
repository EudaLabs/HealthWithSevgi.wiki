# Sprint 1

**Duration:** Feb 19 – Mar 4, 2026
**Goal:** Project setup, product backlog creation, wireframes, architecture diagram, and GitHub Wiki

## Deliverables

| # | Deliverable | Format | Status |
|---|-------------|--------|--------|
| 1 | Team Charter | [Google Form](https://forms.gle/VUDfi3rfnR4o8dCr6) | DONE |
| 2 | Domain Coverage Plan | 1-page PDF (20 domains, dataset URLs, target variables) | DONE |
| 3 | Jira Product Backlog | [Jira Board](https://berfindurualkan.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog) — 25 user stories, 102 story points, Gherkin AC | DONE |
| 4 | GitHub Repository | [HealthWithSevgi](https://github.com/EudaLabs/HealthWithSevgi) — `README.md`, `SETUP.md`, branch protection | DONE |
| 5 | GitHub Wiki | [[Home]], [[Team]], [[Meeting Notes]] | DONE |
| 6 | Figma Wireframes | [Figma — All 7 Steps](https://www.figma.com/design/1K1Dw8PC6P98NZAa30DzII/430-HealthWithSevgi?node-id=0-1) — 20 domain pills, Column Mapper modal, confirmation dialog | DONE |
| 7 | Architecture Diagram | [[Architecture]] — frontend ↔ backend ↔ ML layers ↔ session storage | DONE |

## Team

| Role | Name | Student ID |
|------|------|------------|
| Product Owner + Developer | Efe Çelik | 202128016 |
| UX Designer | Burak Aydoğmuş | 202128028 |
| Lead Developer + Scrum Master | Batuhan Bayazıt | 202228008 |
| Developer | Berat Mert Gökkaya | 202228019 |
| QA / Documentation Lead | Berfin Duru Alkan | 202228005 |

## Sprint 1 Metrics

| Metric | Target | Result |
|--------|--------|--------|
| User Story Count | Minimum 20 user stories | 25 stories — PASS |
| Gherkin AC Coverage | All stories have Given/When/Then | 100% — PASS |
| Repository Setup | README + SETUP + branch protection | All configured — PASS |
| Wiki Pages | Home, Team, Meeting Notes | All created — PASS |
| Figma Coverage | All 7 steps designed | All 7 steps + domain pills + Column Mapper — PASS |
| Architecture Diagram | Frontend ↔ Backend ↔ ML layers documented | Documented in Wiki + repo — PASS |

## Repository & Process Setup

- **Branch strategy:** `main` (protected) → `develop` (integration) → `feature/US-XXX` (per story)
- **PR template:** Linked to Jira user stories (`.github/pull_request_template.md`)
- **Tech stack confirmed:** React 18 + Vite (frontend), FastAPI (backend), scikit-learn (ML engine)
- **Deployment target:** Docker + HuggingFace Spaces

## Jira Product Backlog

- 25 user stories across all 7 steps of the ML pipeline
- Total: 102 story points
- All stories derived from the course User Manual
- Acceptance criteria in Gherkin format (`Given / When / Then`)
- Prioritised using MoSCoW method

## Architecture Overview

```
Browser (Client)
  └─ React 18 + Vite Frontend (7-step wizard)
       │ REST API (JSON)
       ▼
  FastAPI Backend
  ├─ API Routers (/datasets, /preprocess, /train, /explain, /certificate)
  ├─ ML Services (scikit-learn, imbalanced-learn, SHAP)
  └─ Session Storage (in-memory, no persistent DB)
```

Full architecture details: [[Architecture]]

## Key Decisions Made

- **In-memory session storage** — No external database; all user data processed in-memory for privacy
- **20 clinical domains** — All domains functional across every group's application (course requirement)
- **Jira for PM** — Backlog, sprint planning, velocity tracking, burndown charts
- **Figma for design** — Wireframes and high-fidelity mockups for all 7 steps
- **GitHub Wiki for documentation** — Architecture decisions, meeting notes, sprint reviews

## Week 2 Demo Agenda (5 min)

1. Team introduction — members, roles, Scrum Master, domain coverage plan
2. Jira board — epics, top 5 user stories with acceptance criteria
3. GitHub repo structure + Wiki home page
4. Figma wireframes — all 7 steps, 20 domain pills, Column Mapper modal
5. Architecture diagram — frontend ↔ backend ↔ ML layers

> **Instructor gate:** Wireframes & architecture must be approved before Sprint 2 coding begins.

## User Story Standards

- **Title:** `US-[number]: [short imperative statement]`
- **Story:** `As a [healthcare professional / student], I want to [action], so that [benefit].`
- **Priority:** Must Have / Should Have / Could Have / Won't Have (MoSCoW)
- **Acceptance Criteria:** Gherkin — `Given [context] / When [action] / Then [expected outcome]`

## Retrospective

### Keep
- Full delivery of the Sprint 1 deliverable checklist — all 7 items DONE on the first review pass.
- Gherkin Given/When/Then on 100% of the 25 user stories; no backlog cleanup needed mid-sprint.
- Repo hygiene set **before** coding began — branch protection on `main`, PR template linked to Jira, tech stack confirmed.
- Architecture diagram and Figma wireframes approved by the instructor gate ahead of Sprint 2.

### Improve
- Team communication channel was left as "TBD" in [[Team]] — no single source of truth for async decisions during Week 1.
- Only the Week 1 kickoff was captured in [[Meeting Notes]]; subsequent stand-ups went unrecorded.
- MoSCoW priorities were assigned, but the criteria (what makes a story "Must" vs "Should") were not documented for future sprints.

### Try
- Commit to a single async channel (Discord or WhatsApp) in Week 1 of every sprint and pin the link on [[Team]].
- Log every weekly stand-up on the [[Meeting Notes]] page — even a 4-line summary per meeting beats silence.
- Add a short "Prioritisation rubric" to the wiki so re-prioritising stories mid-sprint has a consistent rule.

## Deadline

Wednesday, March 4, 2026 — 13:00
