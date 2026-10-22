# Pulmora — AI-Powered Lung Cancer Risk Assessment Platform

Pulmora is a healthcare risk assessment web application built with **FastAPI, SQLAlchemy 2, PostgreSQL/SQLite, and JWT authentication**. It provides questionnaire-based lung cancer risk estimation, insurance premium estimates, doctor recommendations, patient dashboards, and downloadable PDF reports.

The platform includes an AI prediction pipeline, database persistence, explainable results, secure user accounts, and a modular architecture designed for future expansion.

> **Medical disclaimer:** Pulmora is an experimental risk assessment application, not a diagnostic tool. Its predictions must not replace clinical evaluation, medical screening, or professional advice. Clinical use requires appropriate external validation.

## Features

### AI-Powered Risk Assessment
- Logistic Regression baseline model.
- Validated 22-feature assessment questionnaire.
- Consistent feature preprocessing and model inference.
- Risk classification and probability output, subject to model validation.
- Model version tracking and evaluation metrics.
- Explainable AI integration for feature contribution analysis.
- Prediction history and assessment comparisons.

### User Accounts and Security
- User registration and login.
- JWT-based authentication.
- Bcrypt password hashing.
- Role-based access control for patients and administrators.
- Authenticated patient profiles.
- Secure report ownership checks.
- Request validation and rate limiting.
- Audit logging for sensitive operations.
- Configurable CORS and environment-based secrets.

### Insurance Premium Estimation
- Rule-based premium estimation.
- Versioned calculation rules.
- Coverage and premium breakdowns.
- Currency configuration.
- Stored quotes linked to assessments.
- Clear distinction between estimates and actual insurer underwriting decisions.

### Doctor Recommendations
- Doctor directory and specialty filtering.
- Pulmonologist and oncologist recommendations.
- Location-based matching.
- Verified doctor profiles.
- Recommendation ranking and matching explanations.
- Extensible support for appointments.

### PDF Reports
- Downloadable PDF assessment reports.
- Assessment summary and prediction details.
- Model version and generation timestamp.
- Insurance estimate and doctor recommendations.
- Authenticated report downloads.
- Server-side ownership validation.

### Modern User Interface
- Responsive healthcare dashboard.
- Patient profile and assessment history.
- Multi-step assessment forms.
- Risk visualization and historical charts.
- Report download interface.
- Administrator dashboard.
- Accessible layouts for desktop and mobile devices.

### Database and Data Management
- SQLAlchemy 2 ORM.
- PostgreSQL for production and SQLite for local development.
- Alembic database migrations.
- Relational data model with foreign keys.
- Transactional persistence.
- Model and calculation-rule versioning.
- Audit trails and consent management.

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Python 3.12+, FastAPI |
| ORM | SQLAlchemy 2 |
| Validation | Pydantic v2 |
| Database | PostgreSQL / SQLite |
| Migrations | Alembic |
| Authentication | JWT, bcrypt |
| Rate limiting | SlowAPI |
| Machine learning | scikit-learn, Logistic Regression |
| Explainable AI | SHAP or another validated explanation method |
| HTML templates | Jinja2 |
| Frontend enhancements | HTMX, Tailwind CSS, Chart.js |
| PDF generation | WeasyPrint |
| Testing | pytest, HTTPX |
| Deployment | Uvicorn, Docker |

## Project Structure

```text
pulmora/
├── app/
│   ├── main.py
│   ├── core/
│   │   ├── config.py
│   │   ├── security.py
│   │   ├── permissions.py
│   │   └── rate_limit.py
│   ├── db/
│   │   ├── session.py
│   │   └── base.py
│   ├── models/
│   │   ├── user.py
│   │   ├── patient.py
│   │   ├── prediction.py
│   │   ├── doctor.py
│   │   ├── insurance.py
│   │   ├── report.py
│   │   ├── consent.py
│   │   └── audit.py
│   ├── schemas/
│   │   ├── auth.py
│   │   ├── patient.py
│   │   ├── prediction.py
│   │   ├── doctor.py
│   │   ├── insurance.py
│   │   └── report.py
│   ├── routers/
│   │   ├── auth.py
│   │   ├── patients.py
│   │   ├── predict.py
│   │   ├── doctors.py
│   │   ├── insurance.py
│   │   ├── reports.py
│   │   ├── pages.py
│   │   └── admin.py
│   ├── services/
│   │   ├── ml_service.py
│   │   ├── explainability.py
│   │   ├── premium.py
│   │   ├── doctors.py
│   │   ├── pipeline.py
│   │   └── pdf_report.py
│   └── repositories/
├── ml/
│   ├── training/
│   ├── evaluation/
│   └── artifacts/
├── templates/
├── static/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── dataset/
├── alembic/
├── scripts/
├── tests/
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .env.example
└── README.md
```

*The structure above describes the recommended expanded architecture. Modules that have not yet been implemented should be added incrementally.*

## Database Schema

The database uses relational tables connected through primary keys and foreign keys.

| Table | Purpose |
|---|---|
| `users` | User credentials, email, role, and account status |
| `patient_profiles` | Patient profile, demographics, and preferences |
| `predictions` | Assessment results, risk scores, and model references |
| `prediction_features` | Validated feature values associated with an assessment |
| `model_versions` | Model versions, artifact references, and evaluation metrics |
| `doctors` | Doctor profiles, specialties, locations, and verification status |
| `doctor_recommendations` | Ranked doctor matches and recommendation reasons |
| `premium_quotes` | Estimated premiums, currencies, and calculation versions |
| `reports` | Report metadata, storage references, and ownership |
| `consents` | Consent records and policy versions |
| `audit_logs` | Security events and sensitive-operation history |

### Core Relationships

- One user can have one patient profile.
- One user can create multiple predictions.
- Each prediction references the model version used.
- Each prediction can have multiple stored feature values.
- Each prediction can generate insurance quotes and reports.
- Predictions can reference multiple doctor recommendations.
- Audit events can reference the acting user and affected resource.

Use UUIDs or other appropriate unique identifiers, foreign-key constraints, indexes, and database-level validation. Store financial amounts as decimal values and timestamps in UTC.

## System Architecture and Data Flow

```mermaid
flowchart TD
    A[Patient Web Interface] --> B[FastAPI API]
    B --> C[JWT Authentication]
    C --> D[Pydantic Validation]
    D --> E[Prediction Pipeline]
    E --> F[Preprocessing and AI Model]
    F --> G[Risk Result]
    G --> H[Insurance Premium Service]
    G --> I[Doctor Recommendation Service]
    G --> J[SQLAlchemy Persistence]
    H --> J
    I --> J
    J --> K[Report Generation]
    K --> L[Authenticated PDF Download]
    J --> M[Assessment History]
    M --> A
```

### Request Lifecycle

1. The patient authenticates and submits the assessment.
2. FastAPI verifies access permissions and validates the input.
3. The prediction service applies the model's training-time preprocessing.
4. The model produces its prediction and, when appropriately validated, a probability estimate.
5. The premium service calculates an estimate using versioned business rules.
6. The doctor service ranks available, eligible specialist records.
7. SQLAlchemy persists the results and related records in a transaction.
8. The report service generates a PDF from the saved assessment.
9. The patient accesses their history and downloads authorized reports.

PDF generation should remain separate from the core inference process so report failures do not invalidate saved predictions.

## Installation and Setup

### Requirements

- Python 3.12 or newer.
- pip and virtual environment support.
- SQLite for local development or PostgreSQL for production.
- System libraries required by WeasyPrint.

On Debian/Ubuntu, install the relevant PDF-rendering dependencies:

```bash
sudo apt update
sudo apt install libpango-1.0-0 libpangocairo-1.0-0 \
  libcairo2 libgdk-pixbuf-2.0-0
```

On macOS:

```bash
brew install pango
```

### 1. Clone or enter the project

```bash
cd pulmora
```

### 2. Create a virtual environment

```bash
python3.12 -m venv .venv

# Linux/macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

```bash
cp .env.example .env
```

Set a strong secret key, the database connection string, and the allowed CORS origins. Do not commit `.env` or production credentials to version control.

### 5. Initialize the database

```bash
alembic upgrade head
```

For a new database schema, create migrations after defining and registering the SQLAlchemy models:

```bash
alembic revision --autogenerate -m "create initial schema"
alembic upgrade head
```

Review autogenerated migrations before applying them. If the initial migration already exists, use it rather than creating a duplicate.

### 6. Start the development server

```bash
uvicorn app.main:app --reload
```

## Application URLs

| URL | Description |
|---|---|
| `http://127.0.0.1:8000/` | Application entry point |
| `http://127.0.0.1:8000/pages/home` | Landing page |
| `http://127.0.0.1:8000/pages/signin` | Sign-in page |
| `http://127.0.0.1:8000/docs` | Interactive OpenAPI documentation |
| `http://127.0.0.1:8000/health` | Application health check |

These URLs assume the existing page routes are configured as described.

## API Reference

| Method | Endpoint | Authentication | Purpose |
|---|---|---|---|
| POST | `/auth/register` | Public | Register an account |
| POST | `/auth/login` | Public | Authenticate and obtain a token |
| GET | `/auth/me` | JWT | Retrieve the current user |
| POST | `/predict` | JWT | Run a risk assessment |
| GET | `/reports` | JWT | List the current user's reports |
| GET | `/reports/{prediction_id}` | JWT | Download an authorized PDF report |
| GET | `/health` | Public | Check application liveness |
| GET/POST | `/pages/*` | Depends on route | Render or process browser pages |

Potential future endpoints include `/patients/me`, `/doctors`, `/insurance/estimate`, and `/admin/models`. These should be documented as available only after implementation.

## Quick API Example

### Register

```bash
curl -X POST http://127.0.0.1:8000/auth/register \
  -H 'Content-Type: application/json' \
  -d '{
    "first_name": "Jane",
    "last_name": "Doe",
    "username": "jane",
    "email": "jane@example.com",
    "password": "secret123",
    "confirm_password": "secret123"
  }'
```

### Log in

```bash
TOKEN=$(curl -s -X POST http://127.0.0.1:8000/auth/login \
  -d 'username=jane&password=secret123' |
  python -c 'import sys,json; print(json.load(sys.stdin)["access_token"])')
```

### Submit an assessment

```bash
curl -X POST http://127.0.0.1:8000/predict \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "age": 55,
    "gender": 1,
    "air_pollution": 7,
    "alcohol_use": 8,
    "dust_allergy": 7,
    "occupational_hazards": 6,
    "genetic_risk": 7,
    "chronic_lung_disease": 6,
    "balanced_diet": 6,
    "obesity": 7,
    "smoking": 8,
    "passive_smoker": 7,
    "chest_pain": 8,
    "coughing_of_blood": 8,
    "fatigue": 8,
    "weight_loss": 7,
    "shortness_of_breath": 8,
    "wheezing": 8,
    "swallowing_difficulty": 7,
    "clubbing_of_finger_nails": 8,
    "frequent_cold": 6,
    "dry_cough": 7,
    "snoring": 7
  }'
```

Use the actual request schema and feature definitions configured in the application. The example values demonstrate API structure, not a clinically validated risk profile.

### Download a report

```bash
curl -OJ \
  -H "Authorization: Bearer $TOKEN" \
  http://127.0.0.1:8000/reports/1
```

Replace `1` with an identifier returned by the application. The authenticated user must own the requested report.

## Configuration

Configuration is managed through `app/core/config.py` and environment variables.

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | SQLAlchemy database connection |
| `SECRET_KEY` | JWT signing secret |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Access-token lifetime |
| `DATASET_PATH` | Training dataset location |
| `PREDICT_RATE_LIMIT` | Prediction request limit |
| `CORS_ORIGINS` | Explicit allowed origins |
| `INR_CONVERSION_RATE` | Configured currency conversion rate |

Example development configuration:

```dotenv
DATABASE_URL=sqlite:///./db.sqlite3
SECRET_KEY=replace-with-a-long-random-secret
ACCESS_TOKEN_EXPIRE_MINUTES=30
DATASET_PATH=static/dataset/lungcancer.csv
PREDICT_RATE_LIMIT=10/minute
CORS_ORIGINS=http://127.0.0.1:8000
INR_CONVERSION_RATE=1.0
```

The example values are for local development only. Use a managed secrets store or secure deployment environment for production. Currency conversion must use a current, explicitly defined rate when converting currencies.

## Security and Privacy

- Hash passwords using a maintained password-hashing implementation.
- Enforce authentication and ownership checks on patient and report endpoints.
- Use short-lived access tokens and secure refresh-token handling when refresh sessions are implemented.
- Protect cookie-authenticated state-changing operations with appropriate CSRF controls.
- Configure CORS with explicit trusted origins.
- Apply rate limits to authentication and prediction endpoints.
- Validate all request fields on the server.
- Avoid logging passwords, access tokens, or unnecessary patient information.
- Encrypt network traffic with HTTPS and protect sensitive stored data.
- Restrict administrator operations by role.
- Maintain audit logs without exposing sensitive medical data.
- Establish retention, deletion, backup, and recovery procedures.
- Assess applicable privacy and healthcare regulations before deployment.

## AI Model and Evaluation

The baseline model is Logistic Regression trained using `static/dataset/lungcancer.csv`.

The existing implementation uses a deterministic train/test split with `test_size=0.25` and `random_state=1`. Preserve this behavior when reproducing baseline results, unless the evaluation methodology is intentionally changed.

Recommended improvements:

1. Persist the fitted model and preprocessing pipeline as a versioned artifact.
2. Load the approved artifact during application startup.
3. Evaluate sensitivity, specificity, precision, recall, ROC-AUC, PR-AUC, and calibration.
4. Validate performance on independent and representative datasets.
5. Track dataset provenance, feature definitions, and model versions.
6. Add explainability only after verifying that the method is appropriate for the model.
7. Monitor data drift and establish controlled model updates.
8. Test for missing inputs, invalid values, and inference failures.

Do not interpret model confidence as proof of clinical accuracy. Training and testing on the same source dataset cannot establish generalization to real-world patients.

## Testing

Run the test suite:

```bash
pytest
```

Recommended test coverage includes:

- Registration, authentication, and authorization.
- Input validation and malformed requests.
- Prediction output and model-loading errors.
- Premium calculation rules.
- Doctor recommendation logic.
- Report generation and cross-user access prevention.
- Database migrations and transaction rollback.
- Rate limiting and security controls.
- Consent and audit-log behavior.

Retain the existing 56-test suite and extend it as new functionality is implemented. Test counts should reflect the tests that actually exist and pass.

## Deployment

For production deployment:

- Run PostgreSQL with restricted credentials and network access.
- Use Docker or another reproducible deployment method.
- Disable development reload mode.
- Configure HTTPS and secure cookie attributes.
- Store model artifacts in controlled, versioned storage.
- Run database migrations as a deployment step.
- Set up backups, monitoring, structured logs, and health checks.
- Configure CI to run tests and security checks.
- Verify model performance before releasing new artifacts.

## Roadmap

- [x] FastAPI foundation and JWT authentication
- [x] Baseline Logistic Regression prediction pipeline
- [x] Premium calculation and doctor recommendation services
- [x] Authenticated PDF report endpoints
- [ ] PostgreSQL production schema
- [ ] Expanded patient profiles and consent management
- [ ] Versioned AI model registry and evaluation pipeline
- [ ] Explainable AI and prediction history charts
- [ ] Modern responsive patient and administrator dashboards
- [ ] Verified doctor directory and appointment workflows
- [ ] Versioned insurance quote rules
- [ ] Docker-based production deployment and monitoring

## License

Add the appropriate license and attribution details for the source code, training dataset, model artifacts, and third-party dependencies before public distribution.
