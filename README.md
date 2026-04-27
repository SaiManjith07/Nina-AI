# NINA - Voice AI Agent SDK

NINA is a voice-driven web automation and navigation agent with:
- a FastAPI backend in `backend/`
- a React + Vite frontend in `frontend/`
- static docs console in `docs/`

This README is aligned to the current repo structure and code paths.

## Project Structure

```text
nina/
|- backend/      # FastAPI API, orchestration, data + LLM integration
|- frontend/     # React dev UI for testing flows locally
|- docs/         # static pages mounted by backend at /console
`- README.md
```

## Tech Stack

- Backend: Python, FastAPI, Uvicorn
- Frontend: React, Vite, Axios
- Data: Supabase
- LLM providers in code:
  - Gemini (`google-genai`) for intent parsing
  - Ollama (`qwen2.5:7b`) for selected reasoning flows
- Browser automation: Playwright (optional server-side mode)

## Prerequisites

- Python 3.10+
- Node.js 18+
- Ollama installed and running (for routes that use local model)
  - `ollama pull qwen2.5:7b`
  - keep Ollama daemon running (`ollama serve`)
- Playwright browser binaries:
  - `playwright install chromium`
- Supabase project with schema applied from:
  - `backend/supabase_schema.sql`

## Environment Variables

Set these before starting backend:

- `SUPABASE_URL` (required)
- `SUPABASE_KEY` (required)
- `GEMINI_API_KEY` (required for intent parsing)
- `NINA_USE_PLAYWRIGHT` (optional, default `0`)
  - `0`: client-only execution path
  - `1`: enable server-side Playwright execution

Example (PowerShell):

```powershell
$env:SUPABASE_URL="https://your-project.supabase.co"
$env:SUPABASE_KEY="your-supabase-key"
$env:GEMINI_API_KEY="your-gemini-key"
$env:NINA_USE_PLAYWRIGHT="0"
```

## Run Locally

### 1) Start Backend

```powershell
cd backend
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
playwright install chromium
python start_server.py
```

Backend URLs:
- API: `http://127.0.0.1:8000`
- Swagger docs: `http://127.0.0.1:8000/docs`
- Health: `http://127.0.0.1:8000/health`
- Console (if `docs/` exists): `http://127.0.0.1:8000/console/`

### 2) Start Frontend

In a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

Frontend default dev server: `http://localhost:5173`

## Core API Endpoints

- `POST /run`
- `GET /health`
- `POST /customers`
- `GET /customers`
- `GET /customers/{uid}`
- `POST /customers/{uid}/upload-docs`
- `POST /nfs/{uid}/upload`
- `GET /nfs/{uid}/{domain}`

## Notes

- There is currently no `docker-compose.yml` in this repo.
- There is no `.env.example` checked in currently; set environment variables manually.
- `backend/README.md` provides backend-only setup details if needed.

## Troubleshooting

- `401 Invalid API key` on `/run`:
  - create a customer + API key first and pass it in request payload.
- Supabase errors:
  - verify `SUPABASE_URL`, `SUPABASE_KEY`, and table schema are set correctly.
- LLM errors:
  - ensure `GEMINI_API_KEY` is set.
  - ensure Ollama is running and model `qwen2.5:7b` is available.
- Windows Playwright issues:
  - use `python start_server.py` (already tuned for Windows event loop policy).
