# AnchorDraft

A pre-publication brand-governance and content-compliance platform with versioned Brand Kits, deterministic linting, confidentiality-aware redaction, AI-assisted review, and human approval workflows. It gives content teams a traceable review path from draft to approval.

[Live Demo](https://anchordraft.vercel.app/) · [API Health](https://anchordraft.onrender.com/v1/health) · [Repository](https://github.com/SiddharthaOG/AnchorDraft) · [Architecture](docs/ARCHITECTURE.md) · [API Contract](docs/API_CONTRACT.md) · [Review Engine](docs/REVIEW_ENGINE.md) · [Data Model](docs/DATA_MODEL.md) · [Disclosure](docs/DISCLOSURE.md)

## Architecture & Engineering Decisions

### 1. Server-side identity and tenant boundary

The React frontend uses the public Supabase anon/publishable key. The FastAPI engine verifies Supabase access tokens using JWKS, issuer, and audience, then derives organisation membership and roles server-side. Database access is scoped through PostgreSQL Row Level Security and guarded `SECURITY DEFINER` functions; client-supplied roles and organisation IDs are not treated as authority.

### 2. Preview-and-confirm confidentiality flow

Review submissions use `POST /v1/reviews/preview` followed by `POST /v1/reviews/confirm`. The creator sees the redacted outbound payload before external processing and confirms it with a single-use preview token. The short-lived placeholder reverse map is encrypted with `PREVIEW_ENCRYPTION_KEY`; preview records expire after ten minutes.

### 3. Deterministic linting before AI-assisted review

Brand Kit rules run through deterministic linting before the configured provider is asked to interpret nuanced text or visual guidance. Findings pass shared validation before persistence, keeping rule references, approved facts, and quoted draft text connected to the review result.

### 4. Revision-aware review and approval

Reviews are associated with a content revision and the applicable Brand Kit version. Human decisions apply to that review context; a newer revision is re-evaluated before it can proceed through Creator, Reviewer, Manager, and Owner approval steps. Guideline-gap suggestions follow a separate preview/confirm and accept/reject workflow, with kit and policy fingerprints checked before a new version is activated.

### 5. Provider adapters with environment guardrails

The engine supports Groq and Gemini adapters, with configurable fallback behaviour. The fake adapter is reserved for local and test environments; staging and production reject it. Provider credentials remain in the backend environment.

## Tech Stack

| Layer | Technology | Version | Responsibility |
|---|---|---|---|
| Frontend | React, React DOM, React Router | 19.3.1, 19.3.1, ^7.18.5 | Web workspace and routing |
| Language / Build | TypeScript, Vite, Tailwind CSS | 7.0.2, 8.3.5, 4.3.4 | Type checking, bundling, styling |
| Auth / DB client | Supabase JS | ^2.119.0 | Public-key auth and browser session handling |
| Backend | FastAPI, Uvicorn | 0.162.0, 0.54.0 | API, validation, review orchestration |
| Validation / Security | Pydantic, pydantic-settings, PyJWT, cryptography | 2.14.2, 2.16.2, 2.15.1, >=42 <47 | Contracts, JWT verification, encrypted redaction map |
| Data / Documents | asyncpg, supabase, pypdf, python-docx, Pillow, imagehash | 0.29.0, 2.34.1, 3.17.0, 1.1.0, 12.3.0, 4.3.1 | PostgreSQL access, document extraction, image checks |
| AI Providers | groq, google-genai, httpx | 0.13.0, 0.8.0, 0.28.1 | Provider adapters and HTTP transport |
| Testing | pytest, pytest-asyncio, vitest, Testing Library | 9.2.0, 1.4.0, ^5.1.0, ^16.3.3 | Backend and frontend tests |
| Hosting | Vercel, Render, Supabase | Node 22.x, Python 3.12.10 | Web, API engine, Auth and PostgreSQL |

## Local Development

### Prerequisites

- Python >=3.11 and <3.13 (3.12.10 on Render)
- [uv](https://docs.astral.sh/uv/)
- Node.js 22.x and npm
- [Supabase CLI](https://supabase.com/docs/guides/local-development/cli/getting-started)
- Docker-compatible runtime for the local Supabase stack

### 1. Start the local database and Auth stack

From the repository root:

~~~bash
supabase start
supabase status
supabase db reset
~~~

Create the local demo Auth users and run the seed scripts as described in [the Supabase migration guide](supabase/migrations/README.md).

### 2. Configure and start the backend

~~~bash
cd engine
cp .env.example .env
# Configure local Supabase values, PREVIEW_ENCRYPTION_KEY, and provider settings.
uv sync --frozen --extra test
uv run uvicorn app.main:app --reload
~~~

The API is available at http://127.0.0.1:8000. Its health endpoint is http://127.0.0.1:8000/v1/health.

### 3. Configure and start the frontend

In a second terminal:

~~~bash
cd web
cp .env.example .env
# Configure VITE_ENGINE_URL, VITE_SUPABASE_URL, and VITE_SUPABASE_ANON_KEY.
npm ci
npm run dev
~~~

Open http://localhost:5173.

## Testing

Backend, from `engine/`:

~~~bash
uv run pytest -v
~~~

Frontend, from `web/`:

~~~bash
npm test
npm run build
~~~

## Benchmarks & Engineering Impact

The repository does not yet include a fixed, labelled evaluation corpus. These are the measurements to establish before claiming quality or productivity improvements.

| Metric | Baseline | Current | Measurement |
|---|---|---|---|
| Deterministic Brand Kit rule precision / recall | Not benchmarked | Not benchmarked | Label a fixed corpus of policy violations and compliant examples |
| AI-assisted review precision / recall and citation validity | Not benchmarked | Not benchmarked | Score findings and references against human-labelled drafts per provider |
| PII and secret-redaction precision / recall | Not benchmarked | Not benchmarked | Test seeded sensitive strings through preview and encrypted reverse-map flow |
| Review processing latency (p50 / p95) | Not benchmarked | Not benchmarked | Measure preview, confirmation, and completion over repeated runs |
| Human reviewer resolution time | Not benchmarked | Not benchmarked | Time comparable review tasks before and after workflow changes |

## Project Structure

| Path | Purpose |
|---|---|
| `engine/app/` | FastAPI engine, linting, redaction, review orchestration and provider adapters |
| `engine/tests/` | Backend test suite |
| `web/src/` | React frontend workspaces |
| `supabase/migrations/` | Ordered database migrations |
| `supabase/seed/` | Explicit local/demo seed scripts |
| `docs/` | Architecture, API, data model, review engine and disclosure |

## Security

Keep the Supabase service-role key, database URL, JWT verification settings, encryption key, and AI-provider credentials in the engine environment. The browser should contain only the public Supabase key and frontend API configuration.

## License

MIT — see [LICENSE](LICENSE).
