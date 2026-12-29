# NusaPermit — Permit to Work & Contractor Management

NusaPermit is a lightweight, local-first web application prototype for managing work authorization, contractor records, safety readiness checklists, approval workflows, and an auditable activity history in industrial facilities.

> **Scope and safety note:** NusaPermit is a portfolio demonstration, not a certified Permit to Work (PTW), HSSE, or operational control system. It does not replace site procedures, approved JSA, competent-person verification, gas-testing requirements, isolation/LOTO procedures, SIMOPS reviews, emergency arrangements, or the authority of the permit issuer. The included checklist is illustrative and must be configured against the applicable company/site standards before any real-world use.

## Product focus

- Digital permit register for Hot Work, Confined Space, Working at Height, Electrical/LOTO, and General Work.
- Role-aware workflow: Draft → Submitted → HSSE Review → Pending Supervisor → Approved → Active → Completed, with a revision loop from HSSE Review back to the submitter.
- Rejection and cancellation with a mandatory reason.
- Work-type-specific readiness controls for JSA, toolbox meeting, PPE, isolation, gas test, fire watch, and rescue plan.
- Contractor directory and status administration.
- Audit trail for permit and contractor operations.
- CSV permit register export and print-friendly permit details.
- Responsive desktop/mobile interface with an original SVG logo and a green, low-visual-noise design system.

## Technology

| Layer | Technology |
|---|---|
| Backend | Python 3.10+, Flask |
| Database | SQLite (`sqlite3`, built into Python) |
| UI | Jinja templates, semantic HTML, custom CSS, vanilla JavaScript |
| Authentication | Flask signed session cookie, PBKDF2-HMAC-SHA256 password hashing |
| Validation | Server-side allowlists and field validation |
| Testing | Python `unittest` for workflow and checklist domain rules |

**No Docker, PostgreSQL, Redis, Node.js, external UI framework, or remote font/CDN is required.** Flask is the only third-party Python dependency.

## Run locally — Windows PowerShell

```powershell
# 1. Open the project folder
cd path\to\nusapermit

# 2. Create and activate a virtual environment
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1

# 3. Install the single application dependency
py -m pip install -r requirements.txt

# 4. Start the local app
py run.py
```

Open **http://127.0.0.1:5000** in your browser. The SQLite database is created automatically at `instance/nusapermit.db` on first run and demo records are seeded once.

A helper script is also included: `./start_windows.ps1` creates the virtual environment, installs Flask, and starts the local app.

## Demo accounts

All demo accounts use local-only sample credentials. Change or remove these before sharing the application with anyone.

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@nusapermit.local` | `NusaAdmin!2026` |
| HSSE | `hsse@nusapermit.local` | `NusaHsse!2026` |
| Supervisor | `supervisor@nusapermit.local` | `NusaSup!2026` |
| Operator | `operator@nusapermit.local` | `NusaOps!2026` |
| Contractor | `vendor@nusapermit.local` | `NusaVendor!2026` |

## Configure a local secret

For a personal local run, the development key is sufficient for exploring the demo. Before sharing or hosting, set a unique secret in the PowerShell session before starting the application:

```powershell
$env:NUSAPERMIT_SECRET_KEY = "replace-with-a-long-random-secret-value"
# Enable only when the app is served through HTTPS:
$env:NUSAPERMIT_HTTPS = "1"
py run.py
```

The `.env.example` file documents the supported variables; the project intentionally does not load `.env` automatically so it does not need an additional package.

## Run tests

```powershell
py -m unittest discover -s tests -v
```

The included tests cover valid/invalid workflow transitions and the required checklist for each permit category. They are domain-level tests; they do not constitute a site safety validation or a full penetration/security test.

## Workflow and authorization model

| Role | Primary capability |
|---|---|
| ADMIN | Workspace oversight, permit review, approval, contractor management |
| HSSE | HSSE review, rejection, contractor directory management |
| SUPERVISOR | Final approval, activation/completion, contractor directory management |
| OPERATOR | Create and track permits they submit; activate/complete permits within their scope |
| CONTRACTOR | Create and track permits associated with their contractor account |

The application scopes operator views to permits they created and contractor views to permits for their company. Administrative and review roles can access the workspace-wide register.

## Project structure

```text
nusapermit/
├── app/
│   ├── __init__.py             # App factory and first-run demo seed
│   ├── auth.py                 # Login/logout
│   ├── contractors.py          # Contractor directory
│   ├── db.py                   # SQLite schema and connection handling
│   ├── domain.py               # Workflow and checklist business rules
│   ├── main.py                 # Dashboard and activity log
│   ├── permits.py              # Permit CRUD, workflow, CSV export
│   ├── security.py             # Session guards, CSRF, password hashing, audit helper
│   ├── static/
│   │   ├── css/app.css
│   │   ├── img/nusapermit-mark.svg
│   │   ├── img/nusapermit-wordmark.svg
│   │   └── js/app.js
│   └── templates/
├── instance/                   # Local SQLite database (ignored by Git)
├── tests/
│   └── test_domain.py
├── .env.example
├── .gitignore
├── config.py
├── requirements.txt
├── run.py
└── start_windows.ps1
```

## Security and deployment notes

- Passwords are stored as PBKDF2-HMAC-SHA256 hashes with per-password random salts.
- Form POST requests use a session-bound CSRF token.
- Database access uses parameterized SQL and SQLite foreign-key enforcement.
- Role and record-scope checks are performed server-side.
- Session cookies are HttpOnly and SameSite=Lax. Enable `NUSAPERMIT_HTTPS=1` when served behind HTTPS.
- Set a unique random `NUSAPERMIT_SECRET_KEY` before deployment; the bundled development fallback is not suitable for a shared environment.
- The built-in Flask development server is for local demonstration only. Use a production WSGI server and conduct security review before hosting.
- Database backup, retention, access monitoring, password reset, MFA, upload scanning, formal approval policy, and site-specific safety validation are not implemented in this portfolio version.

## Brand direction

NusaPermit uses a restrained forest-green and soft-mint identity. The shield-and-leaf mark represents controlled work authorization and environmental responsibility without implying certification. The logo is authored as SVG so it stays sharp at small sizes and can be edited without a raster design dependency.
