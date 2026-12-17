# Team & Git Workflow Guide

## 1. Team Roster & Ownership (Nile University — GP1)

| Member | Student ID | GitHub | Role |
|---|---|---|---|
| **Hamza Ahmed Ismael** | `231002474` | `@hamzatinawi` | Role 1 — Team Lead, Auth/RBAC, Security, Serial Vault, Pro Hardware Lab, UX & Cloud DevOps |
| **Mohammed Ziyad Alshhada** | `231002617` | `@Muhammedziyad2317` | Role 2 — Storefront, Discovery, Product Showcase, Squad Bundles & Instant Trade-In |
| **Lotfe Eissah Albarbari** | `231001631` | `@lotfe1eissah` | Role 3 — Cart, Coupons, Checkout, 4-Stage Order Tracking & PDF/QR Invoices |
| **Hazem Gamal Muhammed** | `231001607` | `@hazemgamaal` | Role 4 — Admin BI & Analytics Command Center, Inventory, Returns & Search-Gap Radar |

---

## 2. Clean Repository Model (`main` Single Source of Truth)
- All Role 1–4 feature branches were integrated via Pull Requests (`#3`, `#4`, `#6`, `#12`, `#13`, `#17`), verified against the full QA suite (`56/56 pytest` + `npm run build`), merged into **`main`**, and obsolete branches (`dev` and merged feature branches) were pruned for the final `v2.0.0` release.
- Every commit on `main` is automatically verified by **GitHub Actions CI** (`.github/workflows/ci.yml`).

---

## 3. Local Runbook (Windows PowerShell)

### Unified Single-Origin Production Mode (Recommended)
```powershell
git clone https://github.com/hamzatinawi/PlayGrid-Eg.git
cd PlayGrid-Eg

# 1. Build frontend production bundle
cd frontend
npm install
npm run build

# 2. Run FastAPI serving both /api/* and frontend/dist on port 8000
cd ..\backend
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m pytest -v
uvicorn app.main:app --host 0.0.0.0 --port 8000
```
Open **`http://127.0.0.1:8000`** in your browser — API and UI run together on one port with zero CORS issues.

### Development Mode (Hot Reload)
- **Backend:** `uvicorn app.main:app --reload --port 8000`
- **Frontend:** `npm run dev` on port `5173` (Vite proxies `/api` to `127.0.0.1:8000`).

---

## 4. Zero-Conflict Domain Map

| Role | Backend Modules | Frontend Modules |
|---|---|---|
| **Role 1 (Hamza)** | `auth.py`, `audit.py`, `vault.py`, `gamepad.py`, `copilot.py`, `main.py` | `components/`, `context/AuthContext`, `SettingsContext`, `i18n/`, `modules/auth/`, `vault/`, `gamepad/`, `security/`, `settings/` |
| **Role 2 (Mohammed)** | `products.py`, `wishlist.py`, `squad_bundles.py`, `trade_in.py` | `modules/storefront/` |
| **Role 3 (Lotfe)** | `cart.py`, `coupons.py`, `orders.py`, `checkout_service.py`, `invoice_service.py` | `context/CartContext.jsx`, `modules/checkout/` |
| **Role 4 (Hazem)** | `admin_bi.py`, `admin_bi_service.py`, `schemas/admin_bi.py`, `seed_admin_bi_demo.py` | `modules/admin_bi/` |
