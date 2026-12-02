# Team Onboarding & Git Workflow Guide

## 1. Golden Git Rules
1. **Never push directly to `main`.**
2. **Always branch off `dev`:**
   - `feat/storefront-catalog` (Role 2 — Done)
   - `feat/checkout-orders-pdf` (Role 3 — Pending)
   - `feat/admin-bi-analytics` (Role 4 — Done)
3. Open a **Pull Request into `dev`** using the built-in PR checklist once `pytest` (`49/49`) and `npm run build` pass.

---

## 2. Windows PowerShell Local Setup

```powershell
# Clone and switch to dev
git clone https://github.com/hamzatinawi/PlayGrid-Eg.git
cd PlayGrid-Eg
git checkout dev
git checkout -b feat/your-feature

# Terminal 1: Backend (Port 8000)
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python seed.py
python seed_role2.py
python seed_admin_bi_demo.py
uvicorn app.main:app --reload --port 8000

# Terminal 2: Frontend (Port 5173)
cd frontend
npm install
npm run dev
```

---

## 3. Zero-Conflict Domain Map

| Role | Backend Files | Frontend Folder |
|---|---|---|
| **Role 1 (Lead)** | `auth.py`, `audit.py`, `vault.py`, `gamepad.py` | `components/`, `context/`, `i18n/`, `modules/auth/`, `vault/`, `gamepad/`, `security/`, `settings/` |
| **Role 2** | `products.py`, `wishlist.py`, `squad_bundles.py`, `trade_in.py`, `viewer3d.py` | `modules/storefront/` |
| **Role 3** | `cart.py`, `orders.py`, `coupons.py` | `modules/checkout/` |
| **Role 4** | `admin_bi.py`, `admin_bi_service.py`, `schemas/admin_bi.py`, `seed_admin_bi_demo.py` | `modules/admin_bi/` |

---

## 4. Sharing Over a Single Public URL
Vite proxies `/api` to `http://127.0.0.1:8000` with `host: true` and `allowedHosts: true`. To share externally during development, forward **only port `5173`** as **Public** in VS Code Ports (or run `cloudflared tunnel --url http://localhost:5173`). Both Serial Vault and Gamepad Certificate QR codes automatically use `window.location.origin`.
