# Northstar Flask Login Demo

A responsive Flask login/register UI prepared as a starter project for learning Azure hosting.

## Features
- Responsive login and registration pages
- Password hashing with Werkzeug
- SQLite database for local learning
- Session-based login/logout
- `/health` endpoint for deployment health checks
- Dockerfile and Gunicorn command for Azure Container Apps

## 1. Run locally (Windows PowerShell)

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:SECRET_KEY = "replace-this-with-a-long-random-value"
python app.py
```

Open http://127.0.0.1:5000

Create an account using the **Create an account** link, then sign in.

## 2. Run locally (Linux / macOS)

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export SECRET_KEY="replace-this-with-a-long-random-value"
python app.py
```

## 3. Run with Docker

```bash
docker build -t northstar-login .
docker run --rm -p 8000:8000 \
  -e SECRET_KEY="replace-this-with-a-long-random-value" \
  -e DATABASE_PATH=/tmp/users.db \
  northstar-login
```

Open http://127.0.0.1:8000

## 4. Important before Azure production deployment

This is a learning/demo app, not a production-ready authentication system yet.

- Do not use the development fallback secret in production. Set `SECRET_KEY` using Azure Key Vault / managed identity.
- SQLite is suitable for local learning only. For a real multi-instance deployment, move user data to managed PostgreSQL.
- Add CSRF protection, login rate limiting, email verification, password reset, monitoring, and security review before real users.
- The container filesystem may be temporary. Do not rely on a local SQLite file for persistent user data in Azure Container Apps.
- Use HTTPS ingress and configure secure cookie settings for production.

## Useful endpoints
- `/` redirects to login or dashboard
- `/login` sign-in page
- `/register` create an account
- `/dashboard` protected page
- `/logout` sign out
- `/health` health check
