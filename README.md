# SpellSense (`spellSense-NLP_AAT`)

**Side-by-Side NLP Spelling Correction & Algorithm Intelligence (SymSpell vs. TextBlob).**

A full-stack NLP spelling correction web application combining a FastAPI inference backend (`symspellpy` + `textblob`) with a React 19, TypeScript, Vite 8, and Tailwind CSS 4 workspace.

> **Status:** Active public repository (`frontend` TypeScript + Vite build, `backend` Python syntax, live FastAPI `/api/health` & `/api/correct`, and desktop/mobile UI captures verified).

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement & Motivation](#2-problem-statement--motivation)
3. [Proposed Solution & Objectives](#3-proposed-solution--objectives)
4. [Innovation & Product Differentiators](#4-innovation--product-differentiators)
5. [Scope & Functional / Nonfunctional Requirements](#5-scope--functional--nonfunctional-requirements)
6. [Requirements Traceability Matrix](#6-requirements-traceability-matrix)
7. [Complete Feature List & Routes](#7-complete-feature-list--routes)
8. [Technology Stack & Selection Rationale](#8-technology-stack--selection-rationale)
9. [System Architecture & Trust Boundaries](#9-system-architecture--trust-boundaries)
10. [Diagrams](#10-diagrams)
11. [Folder Structure & Module Descriptions](#11-folder-structure--module-descriptions)
12. [Core Algorithms & Mathematical Formulas](#12-core-algorithms--mathematical-formulas)
13. [Worked Examples & Measured Output](#13-worked-examples--measured-output)
14. [User Guide & Screenshots](#14-user-guide--screenshots)
15. [Network, Runtime & Offline Behavior](#15-network-runtime--offline-behavior)
16. [API Reference & Data Model](#16-api-reference--data-model)
17. [Authentication, Authorization & Secret Management](#17-authentication-authorization--secret-management)
18. [Threat Model & Security Evidence](#18-threat-model--security-evidence)
19. [Privacy, Retention & Error Handling](#19-privacy-retention--error-handling)
20. [Installation, Development & Deployment](#20-installation-development--deployment)
21. [Testing & Measured Performance Results](#21-testing--measured-performance-results)
22. [Algorithmic Comparison (TextBlob vs. SymSpell)](#22-algorithmic-comparison-textblob-vs-symspell)
23. [Evaluator Walkthrough & 5-Minute Demo Script](#23-evaluator-walkthrough--5-minute-demo-script)
24. [Evaluation Summary & Viva Guide](#24-evaluation-summary--viva-guide)
25. [Scalability & Future Use Cases](#25-scalability--future-use-cases)
26. [Limitations, Residual Risks & Troubleshooting](#26-limitations-residual-risks--troubleshooting)
27. [Contributing, License & Attribution](#27-contributing-license--attribution)

---

## 1. Executive Summary

`spellSense-NLP_AAT` lets users enter misspelled English sentences and compare two spelling correction engines side by side: **SymSpell** (Symmetric Delete spelling correction with an 82,834-term frequency dictionary) and **TextBlob** (Norvig-style probabilistic spelling correction). The FastAPI backend returns per-token candidates, edit distances, confidence scores, consensus recommendations, and millisecond latency metrics, rendered in an interactive React workspace.

---

## 2. Problem Statement & Motivation

Standard spell-checkers typically hide *why* a correction was chosen and obscure the latency/accuracy trade-offs between candidate-generation algorithms. `spellSense-NLP_AAT` makes both engines inspectable for students, NLP learners, and evaluators.

---

## 3. Proposed Solution & Objectives

1. **Dual-Engine Execution (`backend/app/nlp/`):** Run `symspell_engine.py` and `textblob_engine.py` on identical tokenized input.
2. **Consensus & Confidence Scoring (`backend/app/nlp/comparison.py`):** Combine both engines' outputs into a `recommended_result` with per-token `textblob_confidence`, `symspell_confidence`, `symspell_distance`, and `confidence_level`.
3. **Interactive Visual Workspace (`frontend/src/pages/CorrectorPage.tsx`):** Present highlighted diffs, candidate lists, latency speedup ratios, and a 5-step pipeline trace.

---

## 4. Innovation & Product Differentiators

- **Live Consensus Diffing:** Highlights replaced tokens in red/green with engine attribution (`Both (Consensus)`, `SymSpell`, or `Dictionary Verified`).
- **Per-Token Candidate & Confidence Inspector:** Displays candidate terms, edit distances, and numeric confidence scores produced by the live FastAPI engine.
- **Built-in Educational Pages (`/how-it-works`, `/algorithms`, `/examples`, `/about`):** Includes `SymSpellDeepDive.tsx` and `VivaGuide.tsx`.

---

## 5. Scope & Functional / Nonfunctional Requirements

- **Functional:** Text correction (`/api/correct`, `/api/correct/symspell`, `/api/correct/textblob`), single-word analysis (`/api/analyze-word`), preset examples (`/api/examples`), and health telemetry (`/api/health`).
- **Nonfunctional:** Sub-millisecond SymSpell inference (`0.699 ms` measured on a 9-word sentence), strict Pydantic request/response schemas (`backend/app/models/schemas.py`), and zero runtime external LLM API calls.

---

## 6. Requirements Traceability Matrix

| Req ID | Requirement | Implementing Module | Verification |
|---|---|---|---|
| `REQ-01` | FastAPI health & dictionary readiness | `backend/app/api/endpoints.py` (`/api/health`) | Verified `200 OK` (`82,834` dictionary terms loaded) |
| `REQ-02` | SymSpell + TextBlob side-by-side correction | `backend/app/services/spelling_service.py`, `nlp/*.py` | Verified via `POST /api/correct` & Playwright `/corrector` |
| `REQ-03` | Per-token confidence & edit distance | `backend/app/nlp/comparison.py`, `models/schemas.py` | Verified in live JSON (`textblob_confidence`, `symspell_confidence`) |
| `REQ-04` | Frontend SPA build & routing | `frontend/src/App.tsx` | `npm run build` (`tsc && vite build`) passed in `3.02s` |

---

## 7. Complete Feature List & Routes

| Route | Component | Purpose |
|---|---|---|
| `/` | `HomePage.tsx` | Product landing page, hero, and overview |
| `/corrector` | `CorrectorPage.tsx` | Interactive spelling workspace, diff view, and latency stats |
| `/how-it-works` | `HowItWorksPage.tsx` | Step-by-step NLP pipeline explanation |
| `/algorithms` | `AlgorithmsPage.tsx` | SymSpell vs. TextBlob algorithmic deep dive |
| `/examples` | `ExamplesPage.tsx` | Preset misspelled sentences |
| `/about` | `AboutPage.tsx` | Tech stack and viva preparation guide |
| `*` | `Navigate to="/"` | Redirects unknown routes to `/` |

---

## 8. Technology Stack & Selection Rationale

| Layer | Technology (Verified in manifests) | Rationale |
|---|---|---|
| Frontend | React `^19.3.0`, React Router `^7.18.4`, TypeScript `~6.0.2`, Tailwind CSS `^4.3.3`, `lucide-react` `^1.49.0`, Vite `^8.3.0` | Fast typed SPA bundling and responsive dark-theme UI |
| Backend | FastAPI `0.142.1`, Uvicorn `0.54.0`, Pydantic `2.13.5` | Typed REST API with automatic OpenAPI docs |
| NLP Engines | `symspellpy` `6.10.0`, `textblob` `0.20.1`, `nltk` `3.10.3` | Contrasts Symmetric Delete O(1)-lookup against Norvig edit-generation |

---

## 9. System Architecture & Trust Boundaries

- **Browser (`frontend/`):** Captures user text (max 5,000 characters in `TextEditor.tsx`) and sends `POST /api/correct` JSON to the FastAPI server.
- **API Server (`backend/`):** Validates payloads with Pydantic (`CorrectionRequest`) and executes deterministic in-memory dictionary/corpus lookups without database persistence.

---

## 10. Diagrams

```mermaid
flowchart LR
  UI[React 19 + Vite Frontend] -->|POST /api/correct| API[FastAPI endpoints.py]
  API --> Svc[SpellingService]
  Svc --> Sym[SymSpellEngine 82,834 terms]
  Svc --> TB[TextBlobEngine]
  Sym --> Cmp[comparison.py Consensus & Confidence]
  TB --> Cmp
  Cmp -->|CorrectionResponse JSON| UI
```

---

## 11. Folder Structure & Module Descriptions

```text
spellSense-NLP_AAT/
├── backend/
│   ├── app/
│   │   ├── api/endpoints.py          # REST routes (/correct, /analyze-word, /examples, /health)
│   │   ├── models/schemas.py         # Pydantic request/response contracts
│   │   ├── nlp/
│   │   │   ├── symspell_engine.py    # SymSpell dictionary loader & lookup
│   │   │   ├── textblob_engine.py    # TextBlob correction wrapper
│   │   │   └── comparison.py         # Consensus ranking & pipeline trace
│   │   ├── services/spelling_service.py
│   │   ├── utils/text_utils.py
│   │   └── main.py                   # FastAPI app & CORS setup
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/               # TextEditor, CorrectionResults, StatisticsPanel, VivaGuide, etc.
│   │   ├── pages/                    # HomePage, CorrectorPage, HowItWorksPage, AlgorithmsPage, ExamplesPage, AboutPage
│   │   ├── services/api.ts
│   │   └── App.tsx
│   └── package.json
├── docs/screenshots/                 # Verified desktop & mobile captures
├── SpellSense_Deployment_Guide.html
├── SpellSense_Deployment_Guide.pdf
└── README.md
```

---

## 12. Core Algorithms & Mathematical Formulas

- **SymSpell Symmetric Delete:** Precomputes deletes up to edit distance $d \le 2$ in the dictionary so lookup compares only deletes of the query term against indexed dictionary deletes.
- **Speedup Ratio (`comparison.py`):**
  $$\text{Speedup Ratio} = \frac{t_{\text{TextBlob (ms)}}}{t_{\text{SymSpell (ms)}}}$$

---

## 13. Worked Examples & Measured Output

Live `POST /api/correct` call on `http://127.0.0.1:8000/api/correct` with input:
`"Thiss sentnce has sevral speling misstakes in algoritm comparision."`

- **TextBlob Result (`178.823 ms`):** `"This sentence has several spelling mistakes in algoritm comparison."` (missed `"algoritm"` with `textblob_confidence: 0.0`).
- **SymSpell Result (`0.699 ms`):** `"This sentence has several spelling mistakes in algorithm comparison."` (corrected `"algoritm"` → `"algorithm"` with `symspell_confidence: 0.8139`, `symspell_distance: 1`, `confidence_level: "Medium"`).
- **Recommended Consensus:** `"This sentence has several spelling mistakes in algorithm comparison."` (`agreement_percentage: 88.9%`, `speedup_ratio: 255.8`).

---

## 14. User Guide & Screenshots

### 1. Landing Overview (`/`)
![SpellSense Home Overview](docs/screenshots/overview-desktop.png)
*Desktop (`1440×900`) view of `/` showing navigation and the live `API Ready` status indicator (`vite preview` + `uvicorn`).*

### 2. Interactive Spelling Corrector (`/corrector`)
![SpellSense Corrector Result](docs/screenshots/corrector-desktop.png)
*Desktop (`1440×900`) result after submitting `"Thiss sentnce has sevral speling misstakes in algoritm comparision."` — notice the `7` detected corrections, `952.46ms` round-trip latency, and consensus diff highlights.*

### 3. Mobile Corrector Layout (`390px`)
![SpellSense Corrector Mobile 390px](docs/screenshots/corrector-mobile-390.png)
*Mobile (`390×844`) capture of `/corrector` — note horizontal overflow (`scrollWidth: 707px`) on the method/action button rows.*

---

## 15. Network, Runtime & Offline Behavior

- The frontend communicates with `backend/` over HTTP (`services/api.ts`). When the FastAPI backend is offline, correction calls fail cleanly rather than fabricating suggestions. No Service Worker offline mode is implemented.

---

## 16. API Reference & Data Model

- `GET /api/health` — Returns `{ status, service, version, textblob_ready, symspell_ready, dictionary_terms_loaded }`.
- `POST /api/correct` — Accepts `{ text, algorithm: "compare" | "textblob" | "symspell" }`, returns `CorrectionResponse`.
- `POST /api/correct/textblob` / `POST /api/correct/symspell` — Single-engine endpoints.
- `POST /api/analyze-word` — Single-word candidate breakdown.
- `GET /api/examples` — Preset sample inputs.
- **Database:** Not applicable — all dictionary lookups run in memory with no database.

---

## 17. Authentication, Authorization & Secret Management

Not applicable — `spellSense-NLP_AAT` is an unauthenticated educational NLP tool with no user accounts, tokens, or `.env` secrets required.

---

## 18. Threat Model & Security Evidence

- Input length is capped in the editor (`5,000` characters) and validated via Pydantic (`CorrectionRequest`), rejecting empty/whitespace strings with HTTP `400`. No automated SAST/DAST scan was run in this audit.

---

## 19. Privacy, Retention & Error Handling

- Submitted text is processed transiently in memory and is not persisted to disk or a database. Empty submissions return HTTP `400` (`"Input text cannot be empty."`).

---

## 20. Installation, Development & Deployment

### Backend
```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

### Frontend
```bash
cd frontend
npm ci
npm run dev
```

See [SpellSense_Deployment_Guide.pdf](SpellSense_Deployment_Guide.pdf) for deployment notes.

---

## 21. Testing & Measured Performance Results

- `frontend`: `npm ci` and `npm run build` (`tsc && vite build`) — **Passed** (`dist/` built in `3.02s`).
- `backend`: `python -m py_compile` on all `.py` files under `backend/app/` — **Passed** (`0` errors).
- Live API (`/api/health` & `/api/correct`) in isolated Python venv — **Passed** (`82,834` SymSpell terms loaded; `SymSpell 0.699 ms` vs. `TextBlob 178.823 ms`, `255.8x` speedup).
- Playwright browser check (`/`, `/corrector`) — **Passed** with `0` console errors; mobile `390px` on `/corrector` showed `scrollWidth: 707px` overflow.

---

## 22. Algorithmic Comparison (TextBlob vs. SymSpell)

| Metric (Measured on 9-word input) | TextBlob | SymSpell |
|---|---|---|
| Inference Time | `178.823 ms` | `0.699 ms` |
| Errors Corrected | `6 / 7` (missed `algoritm`) | `7 / 7` |
| Confidence Reported | `textblob_confidence` (`0.0`–`1.0`) | `symspell_confidence` (`0.8139`–`1.0`) |

---

## 23. Evaluator Walkthrough & 5-Minute Demo Script

1. Start the backend (`uvicorn app.main:app --port 8000`) and frontend (`npm run dev`).
2. Open `/` and confirm the top-right **API Ready** indicator is green.
3. Navigate to `/corrector` and enter `"Thiss sentnce has sevral speling misstakes in algoritm comparision."`.
4. Click **Correct Text** with **Compare Both** selected.
5. Inspect **Corrected Text** (diffs), **Detected Corrections (7)** (per-token confidence), and **Statistics & Latency**.

---

## 24. Evaluation Summary & Viva Guide

Interactive viva Q&A cards are built into `/about` via `frontend/src/components/VivaGuide.tsx`.

---

## 25. Scalability & Future Use Cases

- **Implemented now:** Stateless FastAPI REST endpoints suitable for horizontal scaling behind a reverse proxy.
- **Future scope:** Custom domain dictionaries (medical/legal) and batch document upload.

---

## 26. Limitations, Residual Risks & Troubleshooting

- **Mobile overflow on `/corrector`:** Measured `scrollWidth: 707px` at `390px` viewport width due to wide button/tab rows.
- **Troubleshooting:** If the UI shows `API Offline`, verify `uvicorn app.main:app --port 8000` is running.

---

## 27. Contributing, License & Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
