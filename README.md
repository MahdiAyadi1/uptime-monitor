# Uptime Monitor

A small, self-hosted uptime monitor. It probes HTTP(S) endpoints every minute, records status, latency and TLS expiry, opens an incident when a site keeps failing, and shows everything in Grafana.

Deployment is manual: the deploy workflow runs only when triggered by hand (`workflow_dispatch`), not on every push.

![Grafana dashboard](docs/images/grafana-dashboard.png)

## Features

- Per-monitor interval, timeout and expected HTTP status
- Incidents that open after consecutive failures and resolve on recovery
- Response time and TLS certificate expiry tracking
- Grafana dashboard provisioned from the repo
- CI on every push and pull request (pytest, ruff lint, ruff format check) and a manually triggered SSH deployment to an Azure VM

## Architecture

```mermaid
flowchart LR
    client([API client]) -->|HTTPS| caddy[Caddy]
    caddy --> api[FastAPI API]
    api <--> db[(PostgreSQL)]

    timer[systemd timer<br/>every 60 s] --> checker[Checker]
    checker -->|HTTP probes| sites([Monitored websites])
    checker -->|results, incidents| db

    grafana[Grafana] -->|read-only| db
```

## Quick start

```bash
docker compose up --build
```

- API docs: http://localhost:8000/docs
- Grafana: http://localhost:3000

Create a monitor:

```bash
curl -X POST http://localhost:8000/api/monitors \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $API_KEY" \
  -d '{"name":"Example","url":"https://example.com/","interval_seconds":60,"expected_status":200,"timeout_seconds":10}'
```

## Deployment

Runs on a single Azure VM without Docker: Python virtualenv, PostgreSQL, Grafana and Caddy, with the app managed by systemd. A manually triggered GitHub Actions workflow copies the code over SSH, applies migrations and restarts the services. Grafana is reached through an SSH tunnel.

> **Note:** the demo Azure VM is currently shut down to avoid hosting costs. The deploy workflow (`.github/workflows/deploy.yml`, manually triggered) and the scripts in `deploy/` are kept as they are. To run the project, use `docker compose up --build` locally.

## Tests

```bash
python -m pip install -e ".[dev]"
python -m pytest
ruff check .
```

The suite has 27 test functions in `tests/`.

## Tech stack

Python 3.11, FastAPI, SQLAlchemy, Alembic, PostgreSQL, Grafana, Caddy, systemd, GitHub Actions, Docker Compose
