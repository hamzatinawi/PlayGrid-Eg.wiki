# 24/7 Always-On Cloud Deployment Guide

PlayGrid EG (`v2.0.0`) is engineered as a **single-origin production application**: FastAPI serves both the REST API (`/api/*`) and the compiled React/Vite SPA (`frontend/dist`) under one HTTPS domain with zero CORS friction, automatic schema creation, and idempotent demo seeding.

---

## Deployment Options (3-Minute Setup)

### Option 1 — Render.com (Recommended, Blueprint Ready)
1. Push or connect `hamzatinawi/PlayGrid-Eg` (`main` branch) to [Render.com](https://render.com) → **New → Blueprint**.
2. Render automatically detects [`render.yaml`](https://github.com/hamzatinawi/PlayGrid-Eg/blob/main/render.yaml), builds the multi-stage [`Dockerfile`](https://github.com/hamzatinawi/PlayGrid-Eg/blob/main/Dockerfile) (Node 20 Vite build + Python 3.11 FastAPI runtime), and provisions the service.
3. Attach a Render PostgreSQL database (optional — SQLite works out of the box) and set `DATABASE_URL` and `JWT_SECRET_KEY` in Environment Variables.
4. Health check endpoint: `GET /api/health` → returns `{"status": "ok"}`.

### Option 2 — Railway.app
1. Create a new Railway project from `hamzatinawi/PlayGrid-Eg` (`main`).
2. Railway automatically detects [`railway.json`](https://github.com/hamzatinawi/PlayGrid-Eg/blob/main/railway.json) and [`Dockerfile`](https://github.com/hamzatinawi/PlayGrid-Eg/blob/main/Dockerfile).
3. Add a Railway PostgreSQL plugin so `DATABASE_URL` is injected automatically (`postgres://` and `postgresql://` are normalized automatically to `postgresql+psycopg://`).

### Option 3 — Docker (Any VPS / Cloud Run / Fly.io)
```bash
docker build -t playgrid-eg:v2 .
docker run -p 8000:8000 \
  -e JWT_SECRET_KEY="change-me-in-production" \
  -e AUTO_SEED="true" \
  -e SERVE_FRONTEND="true" \
  playgrid-eg:v2
```

---

## Production Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | `sqlite:///./playgrid.db` | PostgreSQL or SQLite connection string |
| `JWT_SECRET_KEY` | Dev fallback | Production HS256 signing secret (required in prod) |
| `SERVE_FRONTEND` | `true` | Serve compiled `frontend/dist` SPA from FastAPI |
| `AUTO_SEED` | `true` | Idempotently seed demo catalog, users, Vault & BI data on startup |
| `DEMO_MODE` | `true` | Enables 1-Click Demo Quick-Login (`player@playgrid.eg` & `admin@playgrid.eg`) |
| `PORT` | `8000` | Bound HTTP port (auto-injected by Render/Railway) |

For full troubleshooting and custom-domain steps, see [`DEPLOY.md`](https://github.com/hamzatinawi/PlayGrid-Eg/blob/main/DEPLOY.md) in the repository root.
