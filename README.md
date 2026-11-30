> **Public Architecture & Product Showcase** — Source code is maintained in a private commercial repository (available for technical verification or full IP acquisition).  
> **Portfolio & Demo:** [nathaniellabs.vercel.app](https://nathaniellabs.vercel.app) · **Contact:** `narennathaniel3@gmail.com`

---

# Universal Data Cleaner & Analyzer (UCDA)
### Self-Hostable Autonomous Data Quality & AI-Powered Intelligence Platform

[![Live Showcase](https://img.shields.io/badge/Live%20Showcase-nathaniellabs.vercel.app-6366F1?style=flat)](https://nathaniellabs.vercel.app)
![Automated Tests](https://img.shields.io/badge/Automated%20Tests-770%20Total%20(709%20Pytest%20%7C%2061%20Frontend)-brightgreen)
![UI Language](https://img.shields.io/badge/UI-English--Only%20%7C%20International--Ready-informational)
![Python](https://img.shields.io/badge/Python-3.11.9-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.162.0-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18.3.1-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-6.4.5-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.4.17-06B6D4?logo=tailwindcss&logoColor=white)
![Database](https://img.shields.io/badge/Database-SQLite%20WAL%20%7C%20PostgreSQL%2016-336791?logo=postgresql&logoColor=white)

> **Live Portfolio & Product Showcase:** [https://nathaniellabs.vercel.app](https://nathaniellabs.vercel.app)

---

## Executive Overview

**Universal Data Cleaner & Analyzer (UCDA)** is an English-only, international-ready, self-hostable web platform engineered to transform messy tabular datasets into verified, audit-ready analytical assets.

Rather than streaming raw tables into black-box LLMs, UCDA enforces a **Two-Stage Decoupled Intelligence Architecture**:

1. **Deterministic Calculation Core (Vectorized Python):** All ingestion, type profiling, quality scoring, multi-currency attribution, structural-null awareness, 15 cleaning rules, statistical aggregations, and exports execute locally in memory using vectorized **Pandas `2.2.3`** and **NumPy `2.4.6`** with zero network calls in core data processing modules.
2. **Zero-Leakage Bounded AI Reasoning (`EvidencePack`):** Raw dataset rows never leave the deterministic engine. Stage 1 (`AIPlanner`) emits a schema-bounded JSON `AnalysisPlan` checked by `PlanValidator` against column allowlists and prompt-injection guards; `PlanAdapter` computes all statistics locally on Pandas; Stage 2 (`AIAnalyst`) synthesizes narrative insights strictly from a token-capped `EvidencePack` (`[cite:ev_...]` provenance tracking), with full **Offline Deterministic Fallback** when `AI_PROVIDER=offline_mock` or `GEMINI_API_KEY` is omitted.

Designed around a pitch-black workstation UI (`#050507` primary canvas, `#0E0F14` surface cards, `#12131A` elevated controls, `#6366F1` accent), UCDA supports multi-tenant workspace isolation, background worker execution, and turnkey Docker or bare-metal self-hosting.

---

## Core Capabilities & Architectural Pillars

### 1. Multi-Format Ingestion, Profiling & Quality Scoring
- **Universal File Ingestion:** Parses CSV, Excel (`.xlsx`, `.xls`), OpenDocument Spreadsheet (`.ods`), and structured JSON via `ImportService`, with automatic encoding detection (`chardet`).
- **Dominant Type Inference & International Fidelity:** Automatically classifies numeric, integer, text, date/datetime, boolean, and categorical columns (`backend/utils/type_detector.py`) while preserving ISO `HH:MM:SS` timestamp fidelity, 3-decimal float precision, and native zero-padded / fixed-width primary IDs.
- **5-Dimension Quality Engine:** Computes weighted dataset quality (`0–100`) across `Completeness` (`0.25`), `Validity` (`0.25`), `Consistency` (`0.20`), `Uniqueness` (`0.15`), and `Conformity` (`0.15`), enforcing a strict **99-cap** whenever unresolved validity or conformity defects remain.

### 2. Multi-Currency Attribution Sidecar & Currency-Scoped Analytics
- **Non-Polluting Currency Sidecar (`backend/services/currency_attribution_service.py`):** Tracks per-field and per-row currency metadata across **14+ global currencies** (`USD`, `IDR`, `EUR`, `GBP`, `JPY`, `SGD`, `AUD`, `CAD`, `CHF`, `CNY`, `INR`, `MYR`, `THB`, `KRW`) without mutating dataset columns.
- **5-Level Evidence Hierarchy:** Resolves monetary units cleanly via `EXPLICIT_CELL_TOKEN` → `EXPLICIT_CURRENCY_COL` → `COLUMN_HEADER_TOKEN` → `COUNTRY_CONTEXT_INFERRED` → `UNRESOLVED / AMBIGUOUS`.
- **End-to-End Currency Isolation:** `CurrencyOverviewBar` and backend analytical services scope KPIs, univariate histograms, geographic maps, and Two-Stage AI Ask Engine answers by active currency to prevent cross-currency summation corruption.

### 3. Domain-Aware Structural Null & Conditional Outlier Awareness
- **Disjoint Tri-State Completeness (`backend/services/structural_awareness.py`):** Separates structural nulls and structural zeros from genuine missing values and placeholder/sentinel tokens (`N/A`, `TBD`, `???`, `-999`, etc.), preventing false missingness penalties and unsafe imputations.
- **Protected Field & Anchor-Date Guards:** Automatically protects non-imputable sensitive/clinical/identity attributes (blood type, ICD-10 codes, emails, phone numbers, national IDs) and generalizes conditional date rules with core anchor-date exclusions.
- **8 Domain Intelligence Profiles:** `universal`, `finance`, `ecommerce`, `property`, `hr`, `supply_chain`, `healthcare`, and `marketing` surfaced through `DomainDiagnosticGate`.

### 4. Diagnostic Engine, "Doctor's Control" Cleaning Studio & Export Parity
- **15 Vectorized Cleaning Rules (`backend/rules/cleaning/`):** Trim whitespace, remove empty rows, deduplicate exact and entity-corroborated primary-key records, normalize case/booleans/dates/numbers/percentage scales, standardize categories and primary IDs, find & replace, handle outliers, impute missing values, apply column transforms, and run `RelationalDomainHealerRule` cross-column repairs.
- **"Doctor's Control" User-Choice Sovereignty:** Pairs automated diagnostic recommendations with explicit per-column rule overrides (`frontend/src/utils/cleaningParams.js`), enforcing statistical parity across **Preview → Apply → Export**.
- **Async Job & Concurrency Hardening:** Weakref monotonic series cache tokens, thread-safe immutable caches, idempotent `cleaning_apply` guards, Stage 4–5 async job synchronization (`PreviewBackgroundBanner`, `JobContext`), and streaming 4-sheet OOXML `.xlsx` export (`backend/exporters/excel_exporter.py`) with `yyyy-mm-dd hh:mm:ss` timestamp formatting alongside CSV, JSON, and ODS exports.

### 5. Zero-Leakage Two-Stage AI Analyst & Interactive Analytics
- **Seven-Pillar Group Comparison & Citation-Grounded `EvidencePack`:** Computes currency-scoped group counts, full-spectrum finding consolidation, and seven-pillar comparative statistics locally before passing compact, citation-indexed evidence (`[cite:ev_...]`) to the LLM or Offline Deterministic Fallback.
- **Prompt Injection Defense:** `AISanitizer.scan_for_prompt_injection()` blocks override/jailbreak patterns, and output parsing validates every citation strictly against generated `EvidencePack` IDs.
- **High-Density Exploration & Geospatial Visualization:** Virtualized data grids (`@tanstack/react-table` + `@tanstack/react-virtual`) paired with interactive choropleth/point geographic maps (`d3-geo`, `topojson-client`, `world-atlas`, Canvas/SVG).

### 6. Dual-Database Architecture
- **Zero-Config SQLite WAL (Default):** Auto-initializes all **8 SQLAlchemy tables** (`ai_analysis_usage`, `ai_analysis_reservations`, `jobs`, `revoked_tokens`, `user_accounts`, `dataset_records`, `saved_analyses`, `audit_events`) with Write-Ahead Logging.
- **Production PostgreSQL 16 Ready:** Switch seamlessly via `DATABASE_URL=postgresql://...` with `psycopg2-binary` connection pooling (`pool_pre_ping=True`) and dedicated background worker containers.

---

## Workflow & UI Screens

UCDA organizes the workstation into a deterministic, route-driven pipeline (`frontend/src/router.jsx` & `frontend/src/pages/DatasetWorkspace.jsx`):

### Public, Auth & Sharing Routes
- **Landing & Product Hub:** `/`, `/hub`, `/hub/features`, `/hub/how-it-works`, `/hub/about` (`LandingPage`)
- **Authentication:** `/login` (`LoginPage`), `/register` (`RegisterPage`)
- **Read-Only Shared Reports:** `/shared/:shareToken`, `/app/shared/:shareToken` (`SharedAnalysisView`)

### Main Application Shell (`/app` — `AppShell`)
- **Workspace Management:** Workspace Overview (`/app`, `/app/overview`), Dataset Library (`/app/datasets`), Saved Analyses (`/app/saved`).
- **5-Stage Analytical Pipeline:**
  1. **`Data` (`/app/upload`):** `UploadView` — multi-format ingestion with client/server validation.
  2. **`Clean` (`/app/clean`):** 5-step gated sub-workflow with prerequisite guards:
     - `Profile` (`OverviewView` / `PreviewView`) → `Quality` (`QualityView`) → `Clean` (`CleaningView` with Doctor's Control overrides) → `Review` (`PreviewChangesView` with async job progress banner) → `Ready` (`ReadyToUseView` with 4-sheet XLSX / CSV / JSON / ODS export).
  3. **`Analyze` (`/app/analyze`, `/app/analyze/:analysisId`):** `AnalysisView` with `DomainDiagnosticGate`, `CurrencyOverviewBar`, and **8 interactive tabs**:
     - `Executive Dashboard` · `Findings` · `Univariate Explorer` · `Bivariate & Correlations` · `Outliers` · `Filter & Slice` · `AI Co-Pilot` · `Reporting & Export`
  4. **`Dashboard` (`/app/dashboard`):** `AnalysisDashboardView` — async HTTP 202 baseline KPI and visual summary workspace.
  5. **`Compare` (`/app/compare`):** `ComparisonView` — side-by-side dataset and before/after comparison.

### Admin Console (`/admin` — `AdminShell`)
- **System Administration:** `AdminDashboard` (`/admin`, `/admin/dashboard`), `UserManagement` (`/admin/users`), and `SecurityEvents` (`/admin/security`).

---

## Defensive Security Controls

| Security Layer | Implementation Detail |
| :--- | :--- |
| **Formula Injection Defense** | CSV and Excel exporters neutralize spreadsheet formula triggers (`=`, `@`, `+`, `-`, `\t`, `\r` after leading whitespace strip) while preserving legitimate numeric types and negative values (`backend/exporters/`). |
| **File Upload & Archive Guards** | Magic-bytes inspection for binary/office/archive formats, strict extension whitelist (`xlsx`, `xls`, `ods`, `csv`, `json`), UUID physical storage names, `25 MB` payload cap, and ZIP bomb protection (`200 MB` max uncompressed, `100x` ratio cap, `1,000` max entries). |
| **Zero Raw-Row AI Leakage** | Zero network imports in core data processing modules; Two-Stage AI receives only schema metadata and bounded `EvidencePack` summaries capped at `4,000` soft / `8,000` hard tokens. |
| **Tenant & BOLA/IDOR Isolation** | Session ownership guards (`backend/auth/session_guard.py`), per-owner session quotas, and path canonicalization isolate user and guest workspaces. |
| **Auth, CSRF & Rate Limiting** | `HS256` JWT algorithm pinning (`backend/auth/tokens.py`), persistent `RevokedToken` table, double-submit CSRF protection, bcrypt password hashing, startup secret guards, audit logging, and sliding-window IP rate limiting. |

---

## Technology Stack

| Layer | Technologies & Versions |
| :--- | :--- |
| **Backend Runtime** | Python `3.11.9`, FastAPI `0.162.0`, Starlette `1.10.0`, Uvicorn `0.54.0`, `python-multipart 0.0.32` |
| **Data Processing** | Pandas `2.2.3`, NumPy `2.4.6`, OpenPyXL `3.1.5`, xlrd `2.0.1`, odfpy `1.4.1`, chardet `5.2.0`, `python-dateutil 2.9.0` |
| **Validation & ORM** | Pydantic `2.13.5`, SQLAlchemy `2.0.36`, `email-validator 2.2.0`, `psycopg2-binary >= 2.9.9` |
| **Security & HTTP** | `python-jose[cryptography] 3.5.0`, `passlib[bcrypt] 1.7.4`, `bcrypt >= 4.0.0` (`5.0.0` installed), `httpx 0.28.1`, `certifi >= 2026.10.19` |
| **Frontend Core** | React `18.3.1`, React DOM `18.3.1`, React Router DOM `6.27.0` (`6.30.6` lock), Vite `6.4.5`, Tailwind CSS `3.4.17` (`3.4.19` lock), Axios `1.7.9` (`1.20.0` lock) |
| **Data Grid & Viz** | `@tanstack/react-table 8.21.2`, `@tanstack/react-virtual 3.14.13`, `d3-geo 3.1.1`, `topojson-client 3.1.0`, `world-atlas 2.0.2`, `lucide-react 1.46.0`, Native Canvas/SVG |
| **AI Engine** | Google GenAI SDK (`google-genai >= 1.0.0`, `2.25.0` installed; default `gemini-3.5-flash-lite` via `AI_MODEL` / `GEMINI_*_MODEL`) + Offline Deterministic Fallback |
| **Testing & Containers** | `pytest 8.3.3`, `pytest-asyncio 0.24.0`, Node `node:test`, Multi-stage Docker (`node:22-alpine` + `python:3.11-slim`), PostgreSQL `16-alpine` |

---

## Codebase Inventory & Automated Test Coverage

### Architecture Metrics

| Scope / Directory | File Count | Total Lines | Net Code (SLOC) | Architectural Entities |
|---|---:|---:|---:|---|
| **`backend/`** (`*.py`) | `139` | `43,214` | **`37,680`** | `75` FastAPI endpoints (`main.py` + `17` routers), `72` Pydantic `BaseModel`, `214` classes, `816` functions (`797` `def`, `19` `async def`), `8` SQLAlchemy tables, `15` cleaning rules, `8` domain profiles |
| **`frontend/src/`** (`*.js`, `*.jsx`, `*.css`) | `97` *(+2 PNG)* | `29,605` | **`27,117`** | `51` components, `12` pages, `10` views, `6` contexts, `8` utils, `2` layouts, `1` API service, `1` constants, `1` hook, `3` root files |
| **`tests/`** (`*.py`) | `90` | `23,388` | **`18,414`** | `85` `test_*.py` modules (`72` unit, `8` integration, `3` performance, `2` root) + `5` helper/suite files |
| **`frontend/tests/`** (`*.mjs`) | `5` | `2,303` | **`1,970`** | `citation_remediation`, `geoMap`, `multicurrency`, `pilar3_cleaning_controls`, `regression` |

### Automated Test Suite (**770 Total Tests**)

| Suite | Command | Verified Coverage |
|---|---|---|
| **Backend Unit Tests** | `python -m pytest tests/unit -q -p no:cacheprovider` | **`606`** tests (`72` modules) |
| **Backend Integration Tests** | `python -m pytest tests/integration -q -p no:cacheprovider` | **`35`** tests (`8` modules) |
| **Backend Root E2E & Geo Tests** | `python -m pytest tests/test_country_geography.py tests/test_e2e_analyst_suite.py -q -p no:cacheprovider` | **`56`** tests (`2` modules) |
| **Backend Performance Suite** | `python -m pytest tests/performance -q -p no:cacheprovider` | **`12`** tests (`3` modules) |
| **Backend Combined (`pytest`)** | `python -m pytest -q -p no:cacheprovider` | **`709` tests collected** (`85` test modules) |
| **Frontend Unit & Regression** | `cd frontend && node --test tests/*.mjs` | **`61/61 passed`** (`5` `.mjs` modules) |

---

## Performance Benchmarks

### 1. Vectorized Engine Optimization (100K Synthetic CSV Pipeline)
Replacing row-wise Python loops with vectorized Pandas/NumPy execution across a `100,000`-row (`4.34 MB`) synthetic CSV delivered a **14.1x end-to-end speedup**:

| Pipeline Stage (100K Rows) | Pre-Optimization | Vectorized Engine | Speedup |
|---|---:|---:|---:|
| **Ingestion & Type Detection** | `44.45s` | **`1.08s`** | `41.1x` |
| **Profiling & Date Parsing** | `15.08s` | **`1.17s`** | `12.9x` |
| **Quality Assessment** | `10.03s` | **`0.71s`** | `14.2x` |
| **Data Cleaning** | `9.21s` | **`1.55s`** | `5.9x` |
| **CSV Export & Formula Sanitization** | `8.12s` | **`1.64s`** | `4.9x` |
| **Total End-to-End Pipeline** | **`86.88s`** | **`6.15s`** *(~`75 MB` peak RAM)* | **`14.1x`** |

### 2. Documented 19-Dataset Baseline Benchmark Matrix
*Note: The figures below come from UCDA's documented 19-dataset baseline benchmark suite across 8 enterprise domains and dirty stress profiles (recorded prior to the latest multi-currency, structural-null, and UI hardening commits).*

| Benchmark Tier | Cold Core E2E *(Ingest + Clean + Prep + Analysis)* | Warm Core E2E | Pure Cleaning | CSV Export | 4-Sheet OOXML XLSX Export | Bivariate JSON Payload |
|---|---:|---:|---:|---:|---:|---:|
| **15K Enterprise (7 Domains)** | `9.21s – 15.17s` | `7.87s – 14.30s` | `4.14s – 9.17s` | `0.26s – 0.59s` | `1.65s – 2.38s` | `3.2 KB – 15.6 KB` |
| **50K Enterprise (8 Domains)** | `13.61s – 23.67s` | `13.60s – 25.22s` | `6.76s – 12.24s` | `0.91s – 1.36s` | `5.15s – 7.88s` | `5.9 KB – 19.2 KB` |
| **100K Dirty Stress (4 Domains)** | `34.40s – 47.97s` | `35.07s – 43.09s` | `17.94s – 27.38s` | `1.96s – 3.63s` | `10.50s – 15.47s` | `13.3 KB – 26.7 KB` |

*Compared against UCDA's early pre-optimization baseline on 50K–100K multi-column datasets, core pipeline runtime dropped from `159.06s` (50K) / `296.43s` (100K) to `< 24s` / `< 48s`, 4-sheet XLSX export dropped from `432.40s` (50K) / `887.54s` (100K) to `5.15s – 7.88s` (50K) / `10.50s – 15.47s` (100K) across the multi-dataset matrix (with standalone single-dataset export runs reaching `1.33s` at 15K, `5.04s` at 50K, and `9.58s` at 100K), and bivariate JSON payloads shrank by **>99.8%** (`13.9–26.4 MB` → `3.2–26.7 KB`).*

---

## Quick Start & Self-Hosting

Complete local and production setup guides (**`INSTALL_GUIDE.md`** and **`DEPLOYMENT.md`** for Docker Compose & Linux VPS) are included in the private commercial repository.
### Local Development
```bash
# 1. Configure Environment
cp .env.example .env

# 2. Backend (Terminal 1)
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000

# 3. Frontend (Terminal 2)
cd frontend
npm install
npm run dev
```
Open **`http://localhost:5173`** in your browser.

### Docker Compose (Production Stack: PostgreSQL 16 + Web + Worker)
```bash
cp .env.example .env
# Set POSTGRES_PASSWORD, JWT_SECRET_KEY (32+ chars), ADMIN_PASSWORD, and optional GEMINI_API_KEY
docker compose up -d --build
```
The unified production server listens on **`http://localhost:8000`** with health checks on `/api/health` and a dedicated background worker container (`backend.worker`).

---

## Repository Structure

```text
├── backend/                  # FastAPI backend (139 .py files, 37,680 Net SLOC)
│   ├── auth/                 # JWT HS256 tokens, bcrypt hashing, BOLA/IDOR session guards
│   ├── exporters/            # CSV, streaming 4-sheet XLSX, JSON, ODS exporters
│   ├── importers/            # Multi-format ingest parsers (CSV, XLSX/XLS, ODS, JSON)
│   ├── models/               # 8 SQLAlchemy ORM tables & 72 Pydantic BaseModel contracts
│   ├── routers/              # 17 FastAPI router modules + main.py (75 endpoints total)
│   ├── rules/                # 15 deterministic cleaning & relational healing rules
│   ├── security/             # CSRF, rate limiter, secret guard, token revocation, audit log
│   ├── services/             # Profiling, Quality, Multi-Currency Sidecar, Structural Awareness, Analysis Engine & Two-Stage AI
│   └── validators/           # FileValidator (magic bytes, size, zip-bomb checks)
├── frontend/                 # React 18.3.1 + Vite 6.4.5 + Tailwind 3.4.17 SPA (English-only UI)
│   ├── src/                  # 97 code files (27,117 Net SLOC) + 2 PNG assets
│   ├── public/               # Static visual assets
│   ├── tests/                # 5 Node test modules (61/61 passing)
│   └── package.json          # Node manifest + package-lock.json
├── tests/                    # 90 Python test & benchmark files (709 pytest tests across 85 test modules)
├── deployment/               # Systemd (ucda.service) & Nginx (nginx-ucda.conf) templates
├── docker-compose.yml        # PostgreSQL 16 + Web API + dedicated Worker orchestration
├── Dockerfile                # Multi-stage production container build (node:22-alpine + python:3.11-slim)
├── requirements.txt          # Python dependencies (17 exact pinned ==, 4 minimum >=)
├── INSTALL_GUIDE.md          # Complete Local & Environment Setup Guide
├── DEPLOYMENT.md             # Docker & Bare-Metal VPS Deployment Guide
└── README.md                 # Product documentation
```

---

## License & Commercial Distribution

**Universal Data Cleaner & Analyzer (UCDA)** is a self-hostable software platform distributed under commercial turnkey license terms. Visit **[nathaniellabs.vercel.app](https://nathaniellabs.vercel.app)** for product showcase details and licensing inquiries.
