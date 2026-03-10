# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Open WebUI is a self-hosted AI platform (SvelteKit frontend + FastAPI backend) that supports Ollama and OpenAI-compatible LLM backends. In production, FastAPI serves the compiled SvelteKit frontend from `backend/open_webui/static/`.

## Development Commands

### Frontend (SvelteKit + TypeScript)
```bash
npm run dev           # Start dev server
npm run build         # Production build (outputs to backend/open_webui/static/)
npm run lint          # Run ESLint + Svelte type check + Pylint
npm run lint:frontend # ESLint only
npm run lint:types    # svelte-check type checking only
npm run format        # Prettier formatting
npm run check         # Svelte type checking
```

### Backend (FastAPI + Python 3.11-3.12)
```bash
cd backend && bash dev.sh   # Start dev server
```

### Testing
```bash
# Frontend unit tests
npm run test:frontend

# Frontend E2E (requires running app on port 8080)
npm run cy:open                                              # Interactive
npx cypress run --spec "cypress/e2e/chat.cy.ts"            # Single spec

# Backend tests
python -m pytest                                            # All tests
python -m pytest backend/open_webui/test/apps/webui/routers/test_auths.py  # Single file
python -m pytest -v --asyncio-mode=auto                    # Verbose with async
```

## Architecture

### Frontend (`src/`)
- **`src/lib/apis/`** — API client functions, one file per backend router
- **`src/lib/components/`** — Svelte UI components
- **`src/lib/stores/`** — Svelte stores for global state (user, settings, models, chat)
- **`src/lib/utils/`** — Utility functions
- **`src/routes/`** — SvelteKit file-based routing; main app lives under `(app)/`
- **`src/lib/i18n/`** — i18next translations; add new strings via `npm run i18n:parse`

### Backend (`backend/open_webui/`)
- **`main.py`** — FastAPI app initialization; mounts all routers
- **`config.py`** — All configuration (environment variables, feature flags); source of truth for app settings
- **`env.py`** — Environment variable parsing and defaults
- **`routers/`** — API route handlers (one file per domain: auth, chats, models, knowledge, tools, etc.)
- **`models/`** — SQLAlchemy ORM models and database CRUD operations
- **`retrieval/`** — RAG pipeline: document ingestion, chunking, embedding, vector search
- **`socket/`** — Socket.io WebSocket handlers for real-time chat events
- **`storage/`** — Abstracted storage layer (local, S3, Azure Blob, Google Cloud)
- **`internal/`** — Database engine initialization and Alembic migration support
- **`migrations/`** — Peewee database migration scripts

### Data Flow
1. User sends message in SvelteKit frontend
2. Frontend calls REST API (or Socket.io) defined in `src/lib/apis/`
3. FastAPI router in `routers/` handles request, calls model/service layer
4. For AI responses: backend streams from Ollama/OpenAI API back to frontend via SSE or WebSocket
5. For RAG: `retrieval/` pipeline queries vector DB and injects context before LLM call

### Database
- Default: SQLite (auto-created at startup)
- Optional: PostgreSQL with pgvector for production/embeddings
- Migrations run automatically at startup via `internal/`

### Key Configuration
- All env vars documented in `backend/open_webui/config.py`
- `.env.example` shows common vars (Ollama URL, OpenAI key, CORS, telemetry)
- Frontend build config: `svelte.config.js`, `vite.config.ts`, `tailwind.config.js`

## Stack Versions
- Node.js: >=18.13.0 <=22.x.x
- Python: 3.11–3.12
- Svelte: 5.0, SvelteKit, Tailwind CSS 4.0, Vite 5.4+
