# HireGenAI

> AI-assisted hiring backend: parse resumes, extract skills, score them against job descriptions, and generate ATS-friendly resumes through a REST API.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-API-000000?logo=flask)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-Redis-37814A?logo=celery)

## Features

- **Resume parsing** for PDF and DOCX (`pdfplumber`, `pdfminer`, `python-docx`)
- **Skill extraction and keyword matching** against a job description
- **ATS scoring** and **job-match analysis**
- **AI resume generation / enrichment** through an external AI API
- **Analysis history** per user
- **JWT authentication** with bcrypt password hashing
- **Rate limiting** (Flask-Limiter) and centralised error handling
- **Async processing** with Celery workers (Redis broker)

## Architecture

```mermaid
flowchart LR
    Client[Web client] -->|REST /api/v1| API[Flask app]
    API --> MW[Auth + rate-limit middleware]
    MW --> Routes[Routes: auth, analysis, ats, job_match, resume_gen, history, health]
    Routes --> Services[Services: parser, skill extractor, scorer, keyword matcher, AI enricher]
    Services --> DB[(MongoDB)]
    Routes -->|enqueue| Redis[(Redis)]
    Redis --> Worker[Celery worker]
    Worker --> Services
```

## Project structure

```
hiregenai2/
├── app/
│   ├── __init__.py        # app factory, blueprint registration
│   ├── database.py        # MongoDB connection
│   ├── extensions.py      # limiter, bcrypt, JWT, etc.
│   ├── routes/            # auth, analysis, ats, job_match, resume_gen, history, health
│   ├── services/          # resume_parser, skill_extractor, scorer, keyword_matcher, ai_enricher, ...
│   ├── models/            # data models
│   ├── middleware/        # auth_middleware, rate_limiter
│   ├── errors/            # error handlers
│   ├── utils/             # validators and helpers
│   └── workers/           # celery_app.py, tasks.py
├── frontend/              # static prototypes (hiregen.html, login.html)
├── config.py              # configuration (reads environment)
├── wsgi.py                # entry point
├── Procfile               # production process (gunicorn)
├── requirements.txt
└── .env.example
```

## Getting started

**Prerequisites:** Python 3.11+, a MongoDB instance (local or Atlas) and Redis (local or Upstash).

```bash
git clone https://github.com/venu-822006/hiregenai2.git
cd hiregenai2

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env             # then fill in your own values
python wsgi.py                   # http://127.0.0.1:5000
```

Start the background worker in a second terminal:

```bash
celery -A app.workers.celery_app.celery_app worker --loglevel=info
```

## Configuration

All settings come from environment variables (see `.env.example`).

| Variable | Purpose |
|---|---|
| `SECRET_KEY`, `JWT_SECRET_KEY` | Flask and JWT signing keys; use long random values |
| `JWT_ACCESS_TOKEN_EXPIRES`, `JWT_REFRESH_TOKEN_EXPIRES` | Token lifetimes (seconds) |
| `MONGO_URI` | MongoDB connection string |
| `CELERY_BROKER_URL`, `CELERY_RESULT_BACKEND` | Redis URLs for Celery |
| `UPLOAD_FOLDER`, `MAX_CONTENT_LENGTH`, `ALLOWED_EXTENSIONS` | Resume upload limits |
| `AI_API_KEY` | Key for the AI enrichment provider |

> Never commit `.env`. It is listed in `.gitignore`.

## API

Base path: `/api/v1`. Protected routes expect `Authorization: Bearer <token>`.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Create an account |
| POST | `/auth/login` | Sign in, returns access and refresh tokens |
| GET | `/auth/me` | Current user profile |
| POST | `/analyse` | Upload a resume and start an analysis (async job) |
| GET | `/result/<job_id>` | Fetch the analysis result |
| POST | `/ats-check` | ATS compatibility check |
| POST | `/job-match` | Match a resume against a job description |
| POST | `/generate-resume` | AI-generated resume content |
| GET | `/history` | Past analyses for the signed-in user |
| GET | `/health` | Liveness check |

## Deployment

The `Procfile` runs `gunicorn wsgi:app`, so it deploys as-is to Render, Railway or Heroku-style hosts. Set the environment variables above in the host's dashboard and provision MongoDB and Redis.

> **Note:** PyMuPDF is intentionally excluded because of Python 3.13 compatibility issues.
