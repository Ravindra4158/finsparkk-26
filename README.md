# BankGuard Enterprise

> **Finspark '26 Hackathon Prototype** — Behavioral Threat & Insider Fraud Detection Platform for Banking

BankGuard Enterprise is a hackathon prototype exploring multi-signal insider threat and fraud detection in banking (modeled around gaps such as un-reconciled SWIFT/CBS transactions, anomalous employee logins, high-risk loan approvals, and collusion networks).

The repository includes a standalone single-page dashboard UI, a FastAPI backend with JWT RBAC, PostgreSQL ORM models, an APScheduler + MongoDB data-lifecycle/archival service, and interactive architecture diagrams. **Note:** the ML/analytics engines and several API data routes are currently mocked/stubbed for demonstration rather than running trained models or live graph/database queries.

---

## Implementation Status (Honest Overview)

| Component | Status | Details in Codebase |
|---|---|---|
| **Frontend SPA Dashboard** | Implemented (Mock Data) | `frontend/index.html`, `frontend/css/styles.css`, `frontend/js/app.js` — 8 views, role-based nav (`manager` / `employee`), theme toggle, detail modals, and Canvas risk-distribution bar chart backed by in-browser mock arrays (not connected to backend APIs; `#graphCanvas` has no rendering script yet). |
| **FastAPI Core & Auth** | Implemented (Demo Auth) | `backend/main.py`, `backend/routes/auth.py`, `backend/utils/security.py` — JWT (`HS256`) login & role-based access control (`require_role`) using `MOCK_USERS` (`admin`, `manager`, `employee`). |
| **Database Schema & Init** | Implemented | `backend/models/database.py`, `backend/init_db.py`, `backend/db.py` — 10 SQLAlchemy ORM tables (`Branch`, `Employee`, `BehaviorLog`, `Applicant`, `Loan`, `ComplianceCheckpoint`, `SwiftMessage`, `CbsRecord`, `CommunicationLog`, `Alert`) with PostgreSQL indexes created at startup. |
| **Data Lifecycle & Archival** | Implemented | `backend/services/data_lifecycle.py`, `backend/services/scheduler.py` — TTL expiration on `Employee` records (`expires_at`), archival of employee/log/alert records to MongoDB (`employee_archives`), and an APScheduler job running every 5 minutes. |
| **Alerts / Loans / SWIFT Routes** | Stubbed (Mock Payloads) | `backend/routes/alerts.py`, `loans.py`, `swift.py` — enforce JWT role checks and validate Pydantic schemas, but return hardcoded mock lists/scores instead of querying PostgreSQL or calling `risk_engine.py`. |
| **UEBA / Loan ML / NLP / Graph / Compliance Engines** | Stubbed (Mock Scores) | `backend/services/risk_engine.py` returns hardcoded module scores (`ueba=85.0`, `loan=45.0`, `compliance=15.0`, `nlp=91.0`, `graph=60.0`) with a weighted meta-score + correlation bonus; `backend/services/nlg_engine.py` uses template strings. No `ml/` directory, model artifacts, Neo4j queries, or Redis/Celery workers are present. |
| **Architecture Docs** | Implemented | `docs/bankguard-architecture.svg` and `docs/system-architecture-diagrams.html` (10 interactive SVG design diagrams). |

---

## Key Features (Verified in Code)

- **Multi-View Banking Security Dashboard (`frontend/`)**
  - Role switcher (`Manager` vs `Employee`) filtering accessible views in `app.js`.
  - Pages for Dashboard, Alert Management, Loan Monitoring, Employee Behavior, Branch Customers, Relationship Graph (placeholder canvas), SWIFT/CBS Monitor, and Reports & Audit.
  - Interactive detail modals (`detailView`) and animated Canvas bar chart for risk distribution.
- **FastAPI Backend with JWT & RBAC (`backend/`)**
  - OAuth2 password bearer authentication issuing HS256 JWT tokens.
  - Role-based route guards (`admin`, `branch_manager`, `compliance_officer`, `loan_officer`, `teller`).
  - Swagger UI (`/api/docs`), ReDoc (`/api/redoc`), and OpenAPI schema (`/api/openapi.json`).
- **PostgreSQL Schema & Health Checks (`backend/models/database.py`, `backend/db.py`)**
  - Auto-initializes all 10 tables and indexes (`idx_employee_expires_at`, `idx_behavior_log_timestamp`, `idx_behavior_log_employee`, `idx_alert_created_at`) on app startup.
  - Dependency health endpoint (`/api/v1/health/dependencies`) verifying PostgreSQL and optional MongoDB connectivity.
- **TTL Expiration & MongoDB Archival (`backend/services/data_lifecycle.py`, `backend/services/scheduler.py`)**
  - Set expiration windows on employee records, inspect remaining TTL, and archive expired employee profiles along with related `BehaviorLog`, `CommunicationLog`, and `Alert` records into MongoDB before deletion.
- **Cross-Signal Meta-Risk Prototype (`backend/services/risk_engine.py`, `backend/services/nlg_engine.py`)**
  - Weighted scoring across 5 mock module evaluators (`ueba`: 0.25, `loan`: 0.20, `compliance`: 0.20, `nlp`: 0.15, `graph`: 0.20) plus a `+15.0` correlation bonus when 3 or more modules score above `50`.

---

## Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+), HTML5 Canvas
- **Backend:** Python 3.11+, FastAPI (`0.104.1`), Uvicorn, SQLAlchemy (`2.0.23`), Pydantic (`2.5.2`), APScheduler (`3.10.4`)
- **Auth & Security:** `python-jose[cryptography]`, `passlib[bcrypt]`
- **Databases:** PostgreSQL (`psycopg2-binary`), MongoDB (`pymongo`, optional for archival)
- **Declared in `backend/requirements.txt` for planned ML/infra integrations:** `scikit-learn`, `xgboost`, `shap`, `sentence-transformers`, `neo4j`, `redis`, `celery`, `alembic`

---

## Project Structure

```text
finsparkk-26/
├── README.md
├── plan.md                                # Hackathon project plan & roadmap
├── docs/
│   ├── bankguard-architecture.svg         # System architecture overview SVG
│   └── system-architecture-diagrams.html  # 10 interactive SVG architecture diagrams
├── frontend/
│   ├── index.html                         # Single-page dashboard application
│   ├── css/
│   │   └── styles.css                     # Dark/light theme styles
│   └── js/
│       └── app.js                         # SPA routing, mock datasets, charts, modals
└── backend/
    ├── .env.example                       # Sample environment variables
    ├── config.py                          # Pydantic Settings configuration
    ├── db.py                              # SQLAlchemy & optional MongoDB clients
    ├── init_db.py                         # Table & index initialization script
    ├── main.py                            # FastAPI app, startup/shutdown, health & lifecycle routes
    ├── requirements.txt                   # Python dependencies
    ├── models/
    │   ├── database.py                    # 10 SQLAlchemy ORM models
    │   └── schemas.py                     # Pydantic v2 request/response schemas
    ├── routes/
    │   ├── auth.py                        # /api/v1/auth (demo login & /me)
    │   ├── alerts.py                      # /api/v1/alerts (mock alerts)
    │   ├── loans.py                       # /api/v1/loans (mock loans & simulated score)
    │   └── swift.py                       # /api/v1/swift (mock SWIFT messages)
    ├── services/
    │   ├── data_lifecycle.py              # Employee TTL expiration & MongoDB archival
    │   ├── scheduler.py                   # APScheduler 5-minute cleanup job
    │   ├── risk_engine.py                 # Mock 5-module risk & meta-score engine
    │   └── nlg_engine.py                  # Mock template-based explanation generator
    └── utils/
        └── security.py                    # JWT helpers, bcrypt hashing, RBAC dependencies
```

---

## Setup & Running Locally

### Prerequisites

- Python 3.11+
- PostgreSQL (required by `init_database()` on startup and `/api/v1/health/dependencies`)
- MongoDB (optional — required only if testing employee archival to `employee_archives`)

### 1. Clone the repository

```bash
git clone https://github.com/Ravindra4158/finsparkk-26.git
cd finsparkk-26
```

### 2. Configure and run the backend

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Edit `backend/.env` with your database connection details. Environment variables defined in `backend/.env.example`:

- `DEBUG` — Set to `false` (or `true` for debug mode)
- `DATABASE_URL` — PostgreSQL connection string (e.g., `postgresql://USER:PASSWORD@HOST/dbname?sslmode=require`)
- `MONGODB_URI` — Optional MongoDB connection URI for telemetry/archival
- `MONGODB_DATABASE` — MongoDB database name (default in `config.py`: `bankguard`)
- `JWT_SECRET` — Secret key used to sign HS256 JWT tokens

> Additional settings with defaults exist in `backend/config.py` (`JWT_ALGORITHM`, `ACCESS_TOKEN_EXPIRE_MINUTES`, `REDIS_URL`, `NEO4J_URI`, `NEO4J_USER`, `NEO4J_PASSWORD`, `SWIFT_API_URL`, `CBS_API_URL`, `CORS_ORIGINS`, `UEBA_MODEL_PATH`, `LOAN_MODEL_PATH`, `NLP_MODEL_NAME`, `CELERY_BROKER_URL`, `CELERY_RESULT_BACKEND`), though the ML, Redis, Celery, and Neo4j services are not wired up yet.

Initialize the database tables/indexes (also runs automatically on FastAPI startup):

```bash
python init_db.py
```

Start the API server:

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Open Swagger UI at `http://localhost:8000/api/docs` (or ReDoc at `http://localhost:8000/api/redoc`).

### 3. Open the frontend dashboard

The frontend is static HTML/CSS/JS with no build step:

```bash
cd frontend
python -m http.server 3000
```

Then visit `http://localhost:3000` in your browser. Architecture diagrams can be viewed by opening `docs/system-architecture-diagrams.html` in a browser.

---

## API Endpoints

### Authentication (`/api/v1/auth`)

Demo credentials defined in `backend/routes/auth.py` (`MOCK_USERS`):
- `admin` / `admin` (`role: admin`)
- `manager` / `manager` (`role: branch_manager`)
- `employee` / `employee` (`role: teller`)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/v1/auth/login` | Public | OAuth2 form login returning a JWT bearer token |
| `GET` | `/api/v1/auth/me` | Bearer JWT | Return current mock user profile |

### Domain Endpoints (Stubbed with Mock Data)

| Method | Endpoint | Allowed Roles | Description |
|---|---|---|---|
| `GET` | `/api/v1/alerts/` | `admin`, `branch_manager`, `compliance_officer` | List mock alerts |
| `GET` | `/api/v1/alerts/{alert_id}` | `admin`, `branch_manager`, `compliance_officer` | Return mock alert detail (`MOCK_ALERTS[0]`) |
| `GET` | `/api/v1/loans/` | `admin`, `branch_manager`, `loan_officer`, `teller` | List mock loan applications |
| `POST` | `/api/v1/loans/` | `admin`, `branch_manager`, `loan_officer`, `teller` | Validate loan payload and return simulated score (`45.0`) |
| `GET` | `/api/v1/swift/` | `admin`, `branch_manager`, `compliance_officer` | List mock SWIFT messages |
| `POST` | `/api/v1/swift/` | `admin`, `branch_manager`, `compliance_officer` | Validate SWIFT payload and return `unmatched` status |

### Health & Data Lifecycle Endpoints

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/` | Public | Service metadata and doc links |
| `GET` | `/docs` | Public | Redirects to `/api/docs` |
| `GET` | `/api/v1/health` | Public | Basic API health check |
| `GET` | `/api/v1/health/dependencies` | Public | PostgreSQL & optional MongoDB connectivity check |
| `POST` | `/api/v1/data/employees/{employee_id}/set-expiration?ttl_minutes=30` | Public | Set expiration timestamp (`expires_at`) on an employee record |
| `GET` | `/api/v1/data/employees/{employee_id}/expiration-status` | Public | Get remaining TTL and expiration timestamp for an employee |
| `POST` | `/api/v1/data/cleanup` | Public | Manually run archival to MongoDB and deletion of expired employees |

---

## Known Limitations

- **No trained ML models or `ml/` pipeline yet:** `risk_engine.py` and `nlg_engine.py` are mock stubs; `scikit-learn`, `xgboost`, `shap`, `sentence-transformers`, `neo4j`, `redis`, and `celery` are listed in `backend/requirements.txt` but not used at runtime.
- **Database persistence is only wired to data-lifecycle services:** `alerts`, `loans`, `swift`, and `auth` routes use in-memory mock objects instead of querying or persisting to PostgreSQL.
- **Frontend is decoupled from the API:** `frontend/js/app.js` renders static/mock data in the browser and does not perform HTTP requests or WebSocket connections to the FastAPI server.
- **No automated test suite or container configs:** There are currently no `tests/`, `Dockerfile`, `docker-compose.yml`, or `LICENSE` files in the repository.

---

## Roadmap

See [`plan.md`](plan.md) for the original hackathon design notes and planned multi-phase roadmap.
