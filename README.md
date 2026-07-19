# Edumind — AI Teaching Operating System

Not a chatbot. Edumind continuously models a student's knowledge, teaches through a
structured pedagogical framework (intuition → analogy → theory → example →
counter-example → question → summary), tracks misconceptions, schedules spaced
revision, and evolves a versioned **digital twin** of the learner.

## Architecture

```
frontend/  Next.js 16 (App Router, TS) — living knowledge canvas (custom pan/zoom,
           bezier edges, minimap, focus mode), SSE lesson streaming, twin dashboard
backend/   FastAPI + LangGraph — router-classified agent graph (teach / assess /
           branch / diagram / revise / end_session), SQLAlchemy 2 async + Alembic
           Postgres 16 + pgvector (Docker, port 5433)
```

**Cost-aware model routing is enforced structurally**: every LLM call goes through
`backend/app/models/router.py` (task → Poe bot). Vision runs once per image
(regions cached forever; arbitrary crops cached by `hash(image, bbox)`),
simulations cached per concept+cohort, lessons cached per concept+cohort,
twin updates batched once per session end.

> Note: the spec's `Claude-Sonnet-5` / `GPT-5.6-Sol` bots reject Poe API access —
> `Claude-Sonnet-4.5` / `Gemini-2.5-Flash` are substituted in ROUTES (single-line
> revert when Poe enables them; see comment in router.py, verify with
> `python probe_bots.py`).

## Run it

```powershell
# 0. prerequisites: Docker Desktop running, Python 3.13, Node 20

# 1. database
docker compose up -d postgres

# 2. backend
cd backend
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
copy .env.example .env        # put your real POE_API_KEY in .env
.venv\Scripts\alembic upgrade head
.venv\Scripts\python run.py   # run.py, NOT uvicorn CLI — Windows event-loop fix

# 3. frontend (second terminal)
cd frontend
npm install
npm run dev                   # http://localhost:3000

# backend tests (46)
cd backend; .venv\Scripts\python -m pytest -q
```

Optional keys in `backend/.env`: `IMAGE_SEARCH_API_KEY` + `IMAGE_SEARCH_CX`
(Google Programmable Search, image mode) enable web image fetch; without them,
upload + generated-SVG diagrams still work fully.

## What's implemented (all 12 build phases)

| # | Phase | Highlights |
|---|-------|-----------|
| 1 | Schema + migrations | 14 tables incl. `simulation_cache`, `subject_templates`, `crop_cache` |
| 2 | Poe router | task→bot map, async streaming, replace-aware (`Thinking…` handling) |
| 3 | LangGraph | Router node classifies each message → conditional dispatch; checkpointing by thread_id |
| 4 | Onboarding | CS + Physics templates; Dynamic Onboarding Agent generates & persists templates for any subject; per-user concept seeding |
| 5 | Diagnostic | Cheap-model quiz gen, deterministic MCQ grading, LLM short-answer grading, EWMA confidence writes |
| 6 | Teaching engine | 7-block pedagogical lessons (marker format), learner-adaptive, cohort response cache, RAG over uploaded PDFs/slides (Postgres FTS), SSE streaming |
| 7 | Branching | True LangGraph checkpoint forks; nested branches; re-entry resumes the thread |
| 8 | Revision | SM-2 variant (easiness = retention_score), zero LLM calls |
| 9 | Image agent | upload / web-fetch / model-drawn SVG; one-time segmentation; region Q&A is text-only; crop-cache shared across students |
| 10 | Simulations | p5/matter/d3/three chosen per concept; sandboxed `iframe srcdoc` only; cached per cohort |
| 11 | Digital twin | Versioned snapshots, one batched call per session end, diff view (improved/slipped/new + misconception churn) |
| 12 | Knowledge canvas | Custom infinite canvas (no React Flow): pan/zoom, bezier edges, mastery color ramp, confidence rings, branch/diagram/simulation nodes spawn with springs, minimap, focus mode |

**Out of scope by design (v2):** teaching personas, exam mode, assignment mode,
curiosity mode — the graph is structured so they land as new nodes.

## Key flows

- **Learn:** sign up → onboard (pick/type any subject) → canvas seeds → click a
  concept → *Teach me this* streams a lesson → click ⑂ on any block to fork a
  branch → *Simulate* / *Visualize* spawn interactive nodes on the canvas.
- **Assess:** Diagnostic tab → adaptive quiz → canvas recolors as confidence updates.
- **Reflect:** End session → twin snapshot → dashboard (radar, misconception
  ledger, "how you've changed", revision queue).
