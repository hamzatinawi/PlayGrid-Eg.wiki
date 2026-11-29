# PlayGrid EG (v2) — Gaming E-Commerce & Hardware Verification Ecosystem

Welcome to the official engineering Wiki for **PlayGrid EG (v2)** — a Senior Computer Science Graduation Project built with **React 18 (Vite + Tailwind CSS)**, **FastAPI**, and **SQLAlchemy (SQLite)**.

---

## Core Innovation Pillars

1. **Cryptographic Anti-Theft Console Serial Vault:** Deterministic global `SHA-256` hash-chain ledger protecting Egypt's secondhand PlayStation/Xbox market with public serial verification, theft alerts, and 6-digit OTP ownership transfers.
2. **Live Gamepad Hardware Diagnostics Lab:** Real-time browser-based `Web Gamepad API` telemetry (plus built-in Simulation Mode), DualSense SVG visualizer, 3-second Euclidean stick drift radar, server-side `Grade A–FAIL` scoring, and QR-verifiable certificates linked to the Serial Vault.
3. **Enterprise RBAC & Audit Trail:** Direct `bcrypt` hashing, stateless `PyJWT` authentication, role guards (`super_admin`, `inventory_manager`, `customer`), CSV audit exports, and a live raw-SQL Tamper Detection Lab.
4. **Zero-Conflict 4-Engineer Modular Architecture:** Domain-isolated backend packages and frontend modules enabling parallel development across all 4 team roles.

---

## Team Ownership Breakdown

| Role | Focus Area | Status |
|---|---|---|
| **Role 1 (Lead)** | Integration, GitHub/CI, ERD, API Contract, RBAC, Audit Logs, Serial Vault (Hash-Chain + OTP), Live Gamepad Lab (Web Gamepad API + QR), Graph Swap Spec | ✅ Live & Verified (`18/18 pytest`) |
| **Role 2** | Storefront & Discovery: Catalog, Instant Search & Advanced Filters (Price, Platform, PEGI, Genre), 2-Item Compare, Wishlist, Verified Reviews | 🟡 Preview Live (24 EGP Items Seeded) |
| **Role 3** | Checkout & Orders: Persistent Cart, COD + InstaPay & Vodafone Cash Simulation, Promo Coupons, Step-by-Step Order Timeline, Auto PDF Invoice + QR | 🟡 Schema & Contract Ready |
| **Role 4** | Admin BI & Analytics: Revenue/Sales BI Charts, Critical Low-Stock Alerts, Orders & Returns Management + CSV Export, Recommendations, Search-Gap Radar | 🟡 Schema & Contract Ready |

---

## Seeded Demo Accounts

| Role | Email | Password | Primary Use |
|---|---|---|---|
| **Super Admin** | `admin@playgrid.eg` | `Admin@123` | Security Center (`/admin/security`), Tamper Lab & Audit CSV |
| **Inventory Manager** | `inventory@playgrid.eg` | `Inv@123` | RBAC isolation check (`403` on Super Admin tools) |
| **Customer (Seller)** | `ahmed@playgrid.eg` | `Gamer@123` | Owns `PS5-EG-2025-88412` & `DS5-EG-2025-77301` (`PG-CERT-DEMO01`) |
| **Customer (Buyer)** | `omar@playgrid.eg` | `Gamer@123` | Target recipient for 6-digit OTP transfer |
| **Customer** | `youssef@playgrid.eg` | `Gamer@123` | Owner of stolen console `PS5-EG-2024-99104` |
