# E-Cycle — Technical Documentation

E-Cycle is a full-stack e-waste collection and circular-economy application. The current implementation uses a vanilla HTML/CSS/JavaScript frontend, a Python Flask JSON API and SQLite persistence.

For the concise setup, deployment notes and current verification summary, see [README.md](README.md). This document explains the implemented architecture and workflows. It replaces earlier prototype notes that described features as missing even though they have since been added.

## Architecture

```text
Browser (HTML, CSS, JavaScript)
          |
          | same-origin JSON requests and session cookie
          v
Flask application (backend/app.py)
          |
          +-- authentication and authorization
          +-- submissions, recommendations and tracking
          +-- pickup slots and booking
          +-- community drives
          +-- certificates and public verification
          +-- reports, notifications and admin operations
          +-- audit logging and CSV export
          +-- optional Gemini assistant
          |
          v
SQLite database (backend/data/ecycle.db)
```

Flask serves the frontend and API from the same origin. Browser requests use relative `/api/...` paths; session cookies are managed by the server. SQLite is the current application database. The MySQL schema is a reference translation and must not be treated as a validated deployment target.

## Implemented workflows

### Accounts and sessions

- Registration and login are handled by the backend.
- Passwords are stored as salted password hashes, not plaintext.
- The server issues signed session cookies and clears the session on logout.
- Administrative routes require the server-side administrator role.
- Client-provided role values must never be trusted for privilege assignment.

### E-waste submissions and recommendations

Users can submit device details and receive a database-backed tracking identifier. Recommendation logic is applied server-side. A damaged-battery flag is validated as a JSON boolean and takes precedence over ordinary condition-based recommendations, routing the submission to specialized handling.

Submission status and history are persisted. Tracking responses are designed to avoid exposing private account, contact or location details.

### Tracking and lifecycle

The documented workflow includes the stages:

`SUBMITTED → VERIFIED → COLLECTION_SCHEDULED → COLLECTED → PROCESSED`

Administrators advance records through supported status transitions. The tracking view displays status history and operational notes while withholding private user information.

### Pickup scheduling

The current implementation includes capacity-managed pickup slots and authenticated booking. The backend checks ownership before a user books a pickup for a submission. Pickup booking and certificate issuance generate audit records.

### Community collection drives

Visitors can view drives. Authenticated users can join eligible upcoming drives, with duplicate and past-drive checks enforced by the API and database. Administrators can create drives through protected operations.

### Certificates

The application includes server-issued processing certificates, user certificate listing and public token-based verification. The dashboard's certificate count should be understood alongside the actual certificate workflow; it is no longer accurate to describe the project as having no certificate generation.

### Reports and administration

The API supports authenticated issue reports, user report history, administrator review and status changes, audit-log inspection, and authorized CSV export. Admin pages include a dashboard, pickup scheduling and broader operations workspace.

### AI assistant

A single server-side Gemini integration is available through the assistant API when `GEMINI_API_KEY` is configured. The key must remain server-side. When the provider key is absent, the application should report that the integration is unavailable rather than fabricate a model response.

## Main API surface

The exact routes should be confirmed against the current Flask route definitions. The README documents these current additions:

| Area | Routes |
|---|---|
| Health | `GET /api/health` |
| Reports | `POST /api/reports`, `GET /api/reports/mine`, `GET/PATCH /api/admin/reports` |
| Audit and export | `GET /api/admin/audit-logs`, `GET /api/admin/export/submissions` |
| Pickup slots | `GET /api/pickup-slots`, `POST /api/admin/pickup-slots` |
| Pickups | `POST /api/pickups`, `GET /api/pickups/mine` |
| Certificates | `POST /api/admin/certificates`, `GET /api/certificates/mine`, public certificate verification |
| Assistant | `POST /api/assistant/chat` |

For the complete and authoritative route list, inspect the route decorators in `backend/app.py` and the related tests. Do not rely on this summary when implementing a client integration.

## Local development

From the repository root:

```bash
cd backend
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
pip install -r requirements.txt
python init_db.py
python app.py
```

Open the local application at `http://127.0.0.1:5000`. Use the initialization script's output for the initial local administrator credential, or set `ECYCLE_ADMIN_PASSWORD` before initialization. Do not reuse the generated development credential in a deployed environment.

Run the backend tests from `backend/`:

```bash
python -m unittest discover -s tests -v
```

The repository README reports a 42-test backend regression suite. Always run the suite against the exact commit being evaluated; a previously reported passing count is not proof that a later commit passes.

## Security and operational notes

- Use a long, unique `ECYCLE_SECRET_KEY` and a non-default administrator password.
- Set `ECYCLE_SECURE_COOKIES=1` behind HTTPS.
- Keep `GEMINI_API_KEY` server-side and optional.
- Run behind a production WSGI server such as Gunicorn; do not expose Flask's development server publicly.
- Back up the SQLite database before schema changes and verify restore procedures.
- The Render free deployment uses ephemeral SQLite storage; use managed persistent storage or PostgreSQL before depending on durable deployed records.
- Rate limiting, email verification, password recovery, distributed session/rate-limit infrastructure and production-grade object storage remain deployment or future-hardening work.
- The MySQL schema is explicitly untested.
- The project has not been represented as penetration-tested or production-audited.

## Documentation maintenance

When a route, environment variable, database migration, admin workflow or test changes, update this document and the root README in the same change. Prefer describing implemented behavior and tested constraints; keep future work clearly separated from available functionality.
