# AnchorDraft

Pre-publication brand-governance platform for startups.

## Repository Structure

```
anchordraft/
├── docs/                 # Design documents and AI logs
├── supabase/migrations/  # Database migrations
├── engine/               # FastAPI review service
│   ├── app/
│   └── tests/
└── web/                  # Vite + React + TypeScript + Tailwind CSS 4
    └── src/
```

## Quick Start

### Prerequisites

- Node.js 20.19+ or 22.12+
- Python 3.11+
- uv (recommended) or pip

### Engine (FastAPI)

```bash
cd engine
cp .env.example .env
# Edit .env with your values
uv sync --extra test  # or: pip install -e ".[test]"
uv run uvicorn engine.app.main:app --reload
```

The engine will be available at `http://localhost:8000/v1/health`.

### Web (Vite + React)

```bash
cd web
cp .env.example .env
# Edit .env with your values
npm install
npm run dev
```

The web app will be available at `http://localhost:5173` and will call the engine at `VITE_ENGINE_URL`.

### Running Tests

```bash
# Engine tests
cd engine
uv run pytest -v

# Web tests
cd web
npm run test
```

## Deployment

### Vercel (Web)

1. Connect this repository to Vercel
2. Set root directory to `web/`
3. Add environment variables from `web/.env.example`
4. Deploy

### Render (Engine)

1. Create a new Web Service on Render
2. Connect this repository
3. Set root directory to `engine/`
4. Build command: `uv sync --extra test` (or `pip install -e ".[test]"`)
5. Start command: `uv run uvicorn engine.app.main:app --host 0.0.0.0 --port $PORT`
6. Add environment variables from `engine/.env.example`
7. Deploy

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Data Model](docs/DATA_MODEL.md)
- [API Contract](docs/API_CONTRACT.md)
- [Review Engine](docs/REVIEW_ENGINE.md)
- [AI Log](docs/ai-log/log.md)
- [Decisions](docs/ai-log/decisions.md)
- [Disclosure](docs/DISCLOSURE.md)

## License

MIT