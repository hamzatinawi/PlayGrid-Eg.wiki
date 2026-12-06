# Team & Git Workflow Guide

## 1. Repository Branching Model
1. **Clean two-branch flow (`main` + `dev`):**
   - `dev` — active integration branch where all Role 1–4 pull requests were verified (`52/52 pytest` + `vite build`).
   - `main` — production/release branch synced from `dev` once all checks pass.
   - Feature branches used during development (`feat/muhammed-role2-complete`, `feature/checkout-orders`, `feat/admin-bi-analytics`, etc.) were merged via PRs (`#3`, `#4`, `#6`, `#12`, `#13`, `#17`) and pruned.
2. **For future Next-Phase tickets (`PG-105`, `PG-108`, `PG-109`):**
   - Branch off `dev`, verify `pytest -v` (`52+` tests) and `npm run build`, and open a Pull Request into `dev` using `.github/PULL_REQUEST_TEMPLATE.md`.

---

## 2. Windows PowerShell Local Setup

```powershell
# Clone and switch to dev (or main)
git clone https://github.com/hamzatinawi/PlayGrid-Eg.git
cd PlayGrid-Eg
git checkout dev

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
| **Role 1 (Hamza — Lead)** | `auth.py`, `audit.py`, `vault.py`, `gamepad.py` | `components/`, `context/AuthContext`, `SettingsContext`, `i18n/`, `modules/auth/`, `vault/`, `gamepad/`, `security/`, `settings/` |
| **Role 2 (Muhammed)** | `products.py`, `wishlist.py`, `squad_bundles.py`, `trade_in.py`, `viewer3d.py` | `modules/storefront/` |
| **Role 3 (Lotfi)** | `cart.py`, `coupons.py`, `orders.py`, `checkout_service.py`, `invoice_service.py` | `context/CartContext.jsx`, `modules/checkout/` |
| **Role 4 (Hazem)** | `admin_bi.py`, `admin_bi_service.py`, `schemas/admin_bi.py`, `seed_admin_bi_demo.py` | `modules/admin_bi/` |

---

## 4. Sharing Over a Single Public URL
Vite proxies `/api` to `http://127.0.0.1:8000` with `host: true` and `allowedHosts: true`. To share externally during development, forward **only port `5173`** as **Public** in VS Code Ports (or run `cloudflared tunnel --url http://localhost:5173`). Both Serial Vault and Gamepad Certificate QR codes automatically use `window.location.origin`.
