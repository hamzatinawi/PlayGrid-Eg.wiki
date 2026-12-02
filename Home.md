# PlayGrid EG (v2) — Gaming E-Commerce & Hardware Verification Ecosystem

Welcome to the official engineering Wiki for **PlayGrid EG (v2)** — a Senior Computer Science Graduation Project built with **React 18 (Vite + Tailwind CSS)**, **FastAPI**, and **SQLAlchemy**.

---

## Core Innovation Pillars

1. **Cryptographic Anti-Theft Console Serial Vault:** Deterministic global `SHA-256` hash-chain ledger protecting Egypt's secondhand PlayStation/Xbox market with public serial verification, theft alerts, and 6-digit OTP ownership transfers.
2. **Live Gamepad Hardware Diagnostics Lab:** Real-time browser-based `Web Gamepad API` telemetry (plus built-in Simulation Mode), DualSense SVG visualizer, 3-second Euclidean stick drift radar, server-side `Grade A–FAIL` scoring, and QR-verifiable certificates linked to the Serial Vault.
3. **Bilingual Storefront, 3D Inspection, Squads & Trade-In:** Arabic/English catalog search, Three.js interactive 3D showcase, 2-item compare, Squad Split Bundles (`8% / 12% / 15%`), and instant EGP Trade-In quotes.
4. **Admin BI, Smart Recommendations & Search-Gap Radar:** 6-tab Executive BI dashboard, CSV export (formula-injection hardened), Arabic/English NLP budget recommender (`POST /api/recommendations` + `RecommendationWidget`), and zero-result demand radar.
5. **Customer-First Guided UX & 6-Language Support:** Context-aware floating **Store Specialist** (`StoreAssistant`) with step-by-step guided tours, `EN / AR (RTL) / TR / FR / DE / ES` localization, and a dedicated `/settings` hub.

---

## Team Ownership & Live Status (`dev`)

| Role | Focus Area | Status |
|---|---|---|
| **Role 1 — Hamza (Lead)** | Auth/RBAC, Audit Logs, Serial Vault (Hash-Chain + OTP), Live Gamepad Lab, Integration/CI, Customer UX Overhaul, `StoreAssistant`, 6-Language i18n & `/settings`, CSV Security Hardening | ✅ Live on `dev` (`19` Role 1 + integration checks) |
| **Role 2 — Muhammed** | Bilingual Storefront Catalog, True Three.js 3D Viewer, 2-Item Compare, Wishlist, Verified Reviews, Squad Split Bundles & Instant Trade-In | ✅ Live on `dev` (`9` Role 2 tests passing) |
| **Role 3 — Lotfi** | Persistent Cart, COD/InstaPay/Vodafone Cash Checkout, Promo Coupons, Order Timeline & QR PDF Invoice | 🟡 Pending PR into `dev` |
| **Role 4 — Hazem** | Admin BI Dashboard (`/admin/bi` — 6 tabs), Low-Stock Alerts, Orders & Returns Workflow + CSV Export, Arabic/English Recommendation Engine, Customer `RecommendationWidget` & Search-Gap Radar | ✅ Live on `dev` (`22` Role 4 tests passing) |

> **Total Verified Backend QA Suite:** `49/49 pytest` passing + `vite build` clean.

---

## Recent Milestone — Hamza & Hazem Integration

See [[Role 4 BI & Customer UX Guide|Role-4-Admin-BI-and-Customer-UX]] for full details on:
- What **Hazem** built in `feat/admin-bi-analytics` (`admin_bi.py`, `admin_bi_service.py`, `seed_admin_bi_demo.py`, `AdminBIPage.jsx` + 6 tabs, `RecommendationWidget.jsx`).
- What **Hamza** reviewed, hardened, and built on `dev` (Role 4 merge & `_csv_cell` formula-injection protection, customer-first `Navbar`/`Footer`/`HomePage`, wiring `RecommendationWidget` into `/` & `/store`, `StoreAssistant` guided employee concierge, 6-language switcher & `/settings`).

---

## Next Phase Roadmap (Upcoming)

See [[Next Phase Cloud & Mobile Roadmap|Next-Phase-Cloud-and-Mobile-Roadmap]]:
1. **Always-On Cloud Deployment:** Move from local laptop/tunnel execution to 24/7 cloud hosting (FastAPI + managed PostgreSQL + Alembic + CDN frontend) with a permanent HTTPS URL.
2. **Mobile-First Experience & Simplicity:** Simplify screens and flows for mobile phone visitors (thumb-friendly bottom navigation, streamlined onboarding, fewer taps, and PWA support).

---

## Seeded Demo Accounts

| Role | Email | Password | Primary Use |
|---|---|---|---|
| **Super Admin** | `admin@playgrid.eg` | `Admin@123` | Admin BI (`/admin/bi`), Security Center (`/admin/security`), Tamper Lab & Audit CSV |
| **Inventory Manager** | `inventory@playgrid.eg` | `Inv@123` | Admin BI access & RBAC isolation check (`403` on Super Admin security tools) |
| **Customer (Seller)** | `ahmed@playgrid.eg` | `Gamer@123` | Owns `PS5-EG-2025-88412` & `DS5-EG-2025-77301` (`PG-CERT-DEMO01`) |
| **Customer (Buyer)** | `omar@playgrid.eg` | `Gamer@123` | Target recipient for 6-digit OTP transfer |
| **Customer** | `youssef@playgrid.eg` | `Gamer@123` | Owner of stolen console `PS5-EG-2024-99104` |
