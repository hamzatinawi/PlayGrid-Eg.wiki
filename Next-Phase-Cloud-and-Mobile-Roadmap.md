# PlayGrid EG Roadmap — GP1 Shipped vs. GP2 R&D

## ✅ Shipped in GP1 Final Release (`v2.0.0`)

### 1. Always-On Cloud Deployment (Issue `#15` — Closed)
- **Single-Origin Production Server:** FastAPI (`backend/app/main.py`) serves both `/api/*` and the compiled `frontend/dist` SPA under one HTTPS origin.
- **Database Flexibility:** 12-factor `DATABASE_URL` configuration supporting SQLite locally and managed PostgreSQL (`psycopg` with connection pooling) in production, plus idempotent schema evolution (`ensure_additive_columns`) and auto-seeding (`seed_all_idempotent`).
- **Ready-to-Deploy Blueprints:** `Dockerfile`, `.dockerignore`, `render.yaml`, `railway.json`, `vercel.json`, and `DEPLOY.md`. See [[24/7 Cloud Deployment Guide|Cloud-Deployment-Guide]].

### 2. Mobile-First Experience & Pro Hardware Lab (Issue `#16` — Closed)
- **Native-Feel Mobile UX:** Amazon/PlayStation-style mobile header with instant autocomplete search, sticky 5-tab bottom navigation (`Home`, `Store`, `Pro Tools`, `My Vault`, `Account`), 44px+ touch targets, and zero horizontal overflow verified on `390x844`, `412x915`, and `1280x800`.
- **Full EN / العربية (RTL):** Seamless 1-tap bilingual toggle with automatic RTL layout mirroring across every page.
- **Upgraded Pro Hardware Lab:** Dual analog stick circularity heatmap, L2/R2 trigger linearity curves, polling/latency benchmark, one-click Vault certificate, and instant Boosted Trade-In credit.
- **Smart AI Shopping Copilot & 1-Click Demo Login:** EGP rig/bundle builder with one-tap cart addition and instant evaluation access on `/login`.

---

## 🚀 Scoped for Graduation Project 2 (GP2 Roadmap)

### 3. Multi-Way Graph Game Swap Engine (Issue `#11` — Backlog)
- Directed graph representation over `swap_listings`
- Bounded DFS elementary cycle discovery ($2 \le k \le 4$) for multi-party disc exchanges
- Distributed confirmation state machine (`OPEN -> CYCLE_PROPOSED -> PARTIALLY_ACCEPTED -> LOCKED_FOR_COURIER -> COMPLETED / ROLLED_BACK`)
- Full specification: [[Multi-Way Graph Swap Spec|Multi-Way-Graph-Swap-Spec]] & `docs/GRAPH_SWAP_DESIGN.md`.
