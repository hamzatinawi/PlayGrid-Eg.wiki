# Next Phase Roadmap — Always-On Cloud Hosting & Mobile-First Simplicity

Following the completion of all four core modules (**Roles 1–4**) on `dev` and `main` (`52/52 pytest` passing), the next engineering phase focuses on making **PlayGrid EG** publicly accessible 24/7 and effortless to use from any smartphone.

---

## 1. Always-On Cloud Deployment (Zero Localhost / Laptop Dependency)
**Goal:** Anyone (customers, evaluators, teammates, family) can open PlayGrid EG immediately from a permanent public HTTPS URL without running local terminals, Vite dev servers, or temporary tunnels on a laptop.

### Planned Technical Steps
- **Database Migration (`SQLite` → `PostgreSQL` + `Alembic`):**
  - Introduce Alembic schema migrations in `backend/` to replace SQLite auto-create workarounds (`ISSUE-01`).
  - Provision a managed PostgreSQL database (e.g., Neon / Supabase / Render PostgreSQL) and configure `DATABASE_URL` via environment secrets.
- **Backend Hosting (`FastAPI`):**
  - Deploy `backend/` to an always-on cloud container/service (e.g., Render, Railway, or Fly.io) with production `JWT_SECRET_KEY`, `CORS_ORIGINS`, and startup health checks (`/api/health`).
- **Frontend Hosting (`React + Vite` Static CDN):**
  - Deploy the compiled `frontend/dist/` bundle to Cloudflare Pages or Vercel with automatic builds from `main` and environment-driven API routing (`VITE_API_URL` or edge `/api` proxy).

---

## 2. Mobile-First Experience & Customer Simplicity
**Goal:** Make opening and using PlayGrid EG on a mobile phone fast, intuitive, and distraction-free for first-time visitors.

### Planned UX & Responsive Enhancements
- **Thumb-Friendly Mobile Navigation:** Add a persistent mobile bottom bar (`Home`, `Store`, `Verify`, `Cart`, `Assistant`) so core actions are always one thumb-tap away without opening drawers.
- **Simplified Mobile Onboarding & Screens:** Streamline dense desktop sections into focused collapsible steps, reduce text clutter on mobile cards, and highlight the 2 primary customer intents (*Buy Games/Gear* vs *Check Used Hardware*).
- **Responsive Polish Across All Modules:** Audit every module (`Storefront`, `3D Viewer`, `Gamepad Lab`, `My Vault`, `Admin BI` tables/charts) on `360px–430px` mobile viewports to guarantee clean spacing, fast image loading, and zero horizontal overflow.
- **PWA / Add-to-Home-Screen Support:** Add a Web App Manifest and icons so mobile users can install PlayGrid EG like a native app.

---

## 3. Phase 3 R&D
- **Multi-Way Graph Game Swap Engine (`PG-105`):** Bounded DFS elementary cycle matching ($2 \le k \le 4$) and distributed confirmation state machine on top of `swap_listings` & `swap_cycles`. See [[Multi-Way Graph Swap Spec|Multi-Way-Graph-Swap-Spec]].
