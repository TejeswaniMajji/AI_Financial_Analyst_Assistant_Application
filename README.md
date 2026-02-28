# AI FINANCIAL ANALYST ASSISTANT APPLICATION

## 1) Project Overview
This application is a Flask-based financial analysis platform that combines live market data with AI-generated investment insights.
It solves a common workflow gap for individual investors and learners: fetching market fundamentals, generating a concise analysis narrative, tracking holdings, and exporting portfolio summaries in one place.
Target users include retail investors, finance students, and analysts who want quick, structured stock intelligence without building custom scripts.

## 2) Key Features
- Live stock snapshot for a curated list of tickers (price, daily change, P/E ratio, beta, sector)
- On-demand AI financial analysis via `/api/analyze`
- Portfolio CRUD workflows with persistent storage (add/update/delete holdings)
- Portfolio valuation with live market pricing
- PDF portfolio report generation (`/report/portfolio.pdf`)
- Analysis history view for previously generated outputs
- Graceful fallback path when AI providers are unavailable
- Environment-driven configuration (`OPENAI_API_KEY`, `SECRET_KEY`, `DATABASE_URL`, `PORT`)

## 3) System Architecture
### High-level architecture
- **Presentation layer:** Server-rendered HTML (Jinja2 templates) + Bootstrap + custom CSS + vanilla JavaScript
- **Application layer:** Flask routes orchestrating AI calls, market data retrieval, persistence, and report generation
- **Data layer:** SQLAlchemy models backed by SQLite by default
- **AI layer:** DSPy-first generation path, OpenAI chat fallback, heuristic fallback
- **External data provider:** Yahoo Finance via `yfinance`

### Why this stack
- **Flask + Jinja2** keeps the app simple and fast to iterate for a full-stack prototype
- **SQLAlchemy** provides ORM flexibility with minimal complexity for local persistence
- **DSPy + OpenAI** enables prompt-programmable financial analysis with deterministic fallback behavior
- **yfinance** gives rapid access to public market data without custom ingestion infrastructure
- **ReportLab** supports operational reporting (downloadable PDF) directly from application state

### Architecture flow
1. User submits a ticker from the Home page
2. Backend fetches market data from Yahoo Finance
3. AI module generates analysis (DSPy → OpenAI fallback → heuristic fallback)
4. Insight is stored in Flask session and rendered in summary page
5. Portfolio operations persist to database and are enriched with live prices at read time

## 4) Tech Stack
- **Frontend:** HTML, Jinja2 templates, Bootstrap 5, custom CSS, vanilla JavaScript
- **Backend:** Python, Flask
- **Database:** SQLite (default), SQLAlchemy ORM
- **AI/ML:** DSPy, OpenAI API
- **Financial Data:** yfinance
- **Reporting:** ReportLab (PDF generation)
- **Config/Env:** python-dotenv
- **Cloud/DevOps:** No container, IaC, or CI/CD config present in repository

## 5) AI & Financial Intelligence Engine
- AI logic is implemented in `ai_module.py` through `dsp_financial_insight(ticker, stock_data)`
- Prompt template requests price action, fundamentals, risk, and investment thesis/time horizon
- Runtime chain:
  1. DSPy LM (`openai/gpt-4`) when available
  2. OpenAI Chat Completions fallback (`gpt-4o-mini`)
  3. Deterministic heuristic response if API access fails
- Data passed into the model includes company, sector, price, daily change, P/E, and beta
- No RAG, embeddings, vector database, or retrieval pipeline is implemented in current codebase

## 6) API Design
### Core endpoints
- `POST /api/analyze`
  - Request: `{ "ticker": "AAPL" }`
  - Response: `{ "status": "ok", "stock": {...}, "insight": "..." }` or an error payload
- `POST /api/portfolio`
  - Request: `{ "ticker": "AAPL", "quantity": 10 }`
  - Adds or updates holding quantity
- `POST /api/portfolio/delete`
  - Request: `{ "ticker": "AAPL" }`
  - Deletes holding
- `GET /report/portfolio.pdf`
  - Returns generated PDF report for current holdings

### Authentication method
- No authentication/authorization layer is currently implemented
- Insight state is tracked via Flask session (`latest_insight`)

## 7) Database Design
### Schema overview
- **holdings**
  - `id` (PK)
  - `ticker` (unique, indexed)
  - `quantity` (float)
- **analysis_history**
  - `id` (PK)
  - `ticker` (indexed)
  - `analysis` (text)
  - `created_at` (datetime)

### Relationships
- No explicit foreign-key relationships between current tables

### Optimization techniques in current implementation
- Indexes on frequently queried ticker columns
- Ordered reads and bounded history query (`limit(50)`)

## 8) Security Implementation
Implemented currently:
- Environment-based secret/API key loading (`.env` and `env.txt`)
- Flask `SECRET_KEY` support for signed sessions
- Input validation for ticker and quantity payloads
- Defensive error handling to avoid user-facing crashes

Not yet implemented:
- Authentication/authorization, RBAC, CSRF controls, rate limiting, audit logging

## 9) Scalability & Performance Considerations
Implemented:
- AI fallback chain for reliability
- Defensive handling for unavailable market/AI responses

Current limits:
- Synchronous request handling for AI and market calls
- No caching layer, task queue, or async workers
- No containerization or horizontal deployment config in repository
- SQLite default database is suitable for local/small-scale workloads

## 10) Local Development Setup
### Prerequisites
- Python 3.10+
- OpenAI API key

### Installation
```bash
cd DSPY_GPT
python -m venv ../venv
../venv/Scripts/python -m pip install -r requirements.txt
```

### Environment variables
Use `env_example.txt` as template:
- `FLASK_ENV`
- `FLASK_APP`
- `DATABASE_URL`
- `OPENAI_API_KEY`
- `SECRET_KEY`
- `PORT`

The app loads variables from:
1. `.env`
2. `env.txt`

### Run backend
```bash
cd DSPY_GPT
../venv/Scripts/python app.py
```

### Run frontend
- No separate frontend server is required; templates are served by Flask.

### Docker setup
- No Dockerfile or docker-compose configuration is present.

## 11) Deployment Guide
Current repository state:
- No production deployment manifests (Docker/Kubernetes/Terraform) included
- No CI/CD workflows included

Production setup overview based on current architecture:
- Set production values for `SECRET_KEY`, `OPENAI_API_KEY`, and `DATABASE_URL`
- Replace SQLite with a production-grade RDBMS via `DATABASE_URL`
- Run behind a production WSGI process manager and reverse proxy (not included in repo)
- Disable debug mode in production

## 12) Testing Strategy
Current repository status:
- No formal unit/integration test suite or coverage configuration is included
- Validation currently relies on manual checks and Flask test-client smoke tests

## 13) Future Improvements
- Add authentication and per-user portfolio isolation
- Add async background jobs for AI generation and market sync
- Add caching for repeated ticker snapshots and analyses
- Add migration framework (Alembic) and production database support
- Add Docker + CI pipeline with automated tests/linting
- Add observability (structured logs, metrics, error monitoring)

## 14) Screenshots
> Frontend screenshots from `images/`

### Home / Stock Analysis
![Home Screenshot](images/Screenshot%202026-02-28%20122142.png)

### Portfolio / Holdings
![Portfolio Screenshot](images/Screenshot%202026-02-28%20123506.png)

### Insight Summary
![Insight Screenshot](images/Screenshot%202026-02-28%20123516.png)

### Analysis History / Additional View
![Analysis Screenshot](images/Screenshot%202026-02-28%20123528.png)

## 15) Author
**Tejeswani**

Built as an end-to-end AI-enabled financial analytics application demonstrating practical full-stack engineering across Flask APIs, SQLAlchemy modeling, external market integrations, AI orchestration with fallback strategy, and PDF reporting workflows.
