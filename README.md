# SpellSense (`spellSense-NLP_AAT`)

A full-stack NLP spelling correction and algorithm comparison web application combining a FastAPI backend (SymSpell + TextBlob) with a React 19 + TypeScript + Vite 8 + Tailwind CSS 4 frontend.

> **Status:** Full-stack NLP application (`frontend` TypeScript + Vite build and `backend` Python syntax checks verified passing).

---

## Table of Contents

- [Overview](#overview)
- [Implemented Routes](#implemented-routes)
- [Backend Architecture](#backend-architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Setup & Run](#setup--run)
- [Verification & Blockers](#verification--blockers)
- [Attribution](#attribution)

---

## Overview

`spellSense-NLP_AAT` compares SymSpell (`symspellpy`) and TextBlob (`textblob`) spelling correction engines through an interactive editor, statistics panel, algorithm deep-dive pages, and a viva preparation guide.

---

## Implemented Routes

| Route | Component | Purpose |
|---|---|---|
| `/` | `HomePage.tsx` | Landing page and overview |
| `/corrector` | `CorrectorPage.tsx` | Interactive spelling corrector and comparison |
| `/how-it-works` | `HowItWorksPage.tsx` | Pipeline explanation |
| `/algorithms` | `AlgorithmsPage.tsx` | SymSpell vs. TextBlob deep dive |
| `/examples` | `ExamplesPage.tsx` | Sample inputs and results |
| `/about` | `AboutPage.tsx` | Project, tech stack, and viva guide |
| `*` | `Navigate to="/"` | Redirects unknown routes to `/` |

---

## Backend Architecture

```mermaid
flowchart LR
  FE[React 19 + Vite Frontend] -->|REST API| API[FastAPI app/api/endpoints.py]
  API --> Svc[app/services/spelling_service.py]
  Svc --> Sym[app/nlp/symspell_engine.py]
  Svc --> TB[app/nlp/textblob_engine.py]
  Svc --> Cmp[app/nlp/comparison.py]
```

---

## Technology Stack

| Layer | Technology (Verified in manifests) |
|---|---|
| Frontend | React `^19.3.0`, React Router `^7.18.4`, TypeScript `~6.0.2`, Tailwind CSS `^4.3.3`, `lucide-react` `^1.49.0`, Vite `^8.3.0` |
| Backend | FastAPI `0.142.1`, Uvicorn `0.54.0`, Pydantic `2.13.5`, `symspellpy` `6.10.0`, `textblob` `0.20.1`, `nltk` `3.10.3` |

---

## Project Structure

```text
spellSense-NLP_AAT/
├── backend/
│   ├── app/
│   │   ├── api/endpoints.py
│   │   ├── models/schemas.py
│   │   ├── nlp/                # symspell_engine, textblob_engine, comparison
│   │   ├── services/spelling_service.py
│   │   ├── utils/text_utils.py
│   │   └── main.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/api.ts
│   │   └── App.tsx
│   └── package.json
├── SpellSense_Deployment_Guide.html
├── SpellSense_Deployment_Guide.pdf
└── README.md
```

---

## Setup & Run

### Backend
```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Frontend
```bash
cd frontend
npm ci
npm run dev
```

---

## Verification & Blockers

- `frontend`: `npm ci` and `npm run build` (`tsc && vite build`) — **Passed** (`dist/` built in `3.02s`).
- `backend`: `python -m py_compile` on all `.py` files under `backend/app/` — **Passed** (`0` syntax errors).
- Live FastAPI runtime smoke test — **Blocked** in this environment because `fastapi`, `symspellpy`, and `textblob` are not installed in the global Python environment.

---

## Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
