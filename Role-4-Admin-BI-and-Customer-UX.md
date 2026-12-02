# Role 4 (Admin BI) & Customer UX / Localization Milestone

This page summarizes everything delivered and integrated by **Hazem (Role 4)** and **Hamza (Role 1 / Lead)** on the `dev` branch (`49/49 pytest` passing).

---

## 1. What Hazem Built — Role 4 (`Admin BI & Analytics`)

### Backend (`backend/app/`)
- **`routers/admin_bi.py` & `schemas/admin_bi.py` & `services/admin_bi_service.py`:**
  - `GET /api/admin/bi/overview` — GMV (EGP, excluding `CANCELLED` & `REFUNDED`), order counts, average order value, repeat customer rate, return rate, pending returns, low-stock count, open search gaps, platform/category/payment breakdowns, and top 5 products.
  - `GET /api/admin/bi/revenue-series` — Zero-filled daily revenue and order time series for 7/30/90-day charts.
  - `GET /api/admin/bi/low-stock` — Configurable threshold alert list with `OUT_OF_STOCK`, `CRITICAL`, and `LOW` severity tiers.
  - `GET / PATCH /api/admin/orders` & `GET /api/admin/orders/export.csv` — Searchable/filterable orders management with timeline events, audit logging, and UTF-8 BOM Excel-compatible CSV export.
  - `GET / PATCH /api/admin/returns` — Return request review workflow (`PENDING`, `APPROVED`, `REJECTED`, `REFUNDED`) that automatically syncs order status and audit logs.
  - `GET /api/admin/bi/search-gaps` — Ranked demand radar from `search_gaps` showing what missing games customers search for most.
  - `POST /api/recommendations` & `GET /api/admin/bi/recommendation-logs` — Content & budget-aware recommender parsing English and Egyptian Arabic (e.g. `"عايز لعبة كورة اتنين تحت ٢٠٠٠ جنيه"`, `"3k"`, `"PS5"`), skipping out-of-stock items, and logging zero-result queries to `search_gaps`.
- **Demo Seeder & QA (`backend/seed_admin_bi_demo.py`, `backend/tests/test_admin_bi.py`):**
  - Standalone script (`--reset` / `--clear`) generating 60 realistic orders, 8 return requests, 12 search gaps, and 10 recommendation logs.
  - 21 initial automated pytest cases covering RBAC denial + auditing, KPI math, zero-filled charts, returns/refunds, CSV export, Arabic/English recommendation parsing, and search-gap ranking.

### Frontend (`frontend/src/modules/admin_bi/`)
- **`AdminBIPage.jsx`** (guarded to `super_admin` & `inventory_manager` at `/admin/bi`) with 6 tabs:
  - `OverviewTab.jsx` (KPI cards + Recharts area/bar charts)
  - `StockTab.jsx` (threshold filter + stock severity meters)
  - `OrdersTab.jsx` (search, status filter, expandable timeline, status editor, CSV export)
  - `ReturnsTab.jsx` (status filter counts, admin notes, approve/reject/refund actions)
  - `RadarTab.jsx` (top 10 wanted missing games bar chart + full demand table)
  - `RecommendationsTab.jsx` (interactive recommender playground + telemetry logs)
- **`RecommendationWidget.jsx`:** Self-contained customer-facing widget (`"Not sure what to buy? Tell us what you like"`) wired to `POST /api/recommendations`.

---

## 2. What Hamza Integrated, Hardened & Built — UX, Assistant & i18n

- **Role 4 Integration & Security Hardening:**
  - Verified and merged `feat/admin-bi-analytics` (including `RecommendationWidget`) into `dev`.
  - Added CSV formula-injection neutralization (`_csv_cell` prefixing `'=` / `'+'` / `'-'` / `'@'`) in `backend/app/routers/admin_bi.py` plus `test_orders_csv_export_neutralizes_formulas` (`49/49` pytest passing).
  - Removed the obsolete `AdminBIPlaceholderPage.jsx`, updated `API_CONTRACT.md`, `PROJECT_BOARD_AND_ISSUES.md`, `README.md`, and CI metadata.
- **Customer-First Website Organization (`Navbar.jsx`, `Footer.jsx`, `HomePage.jsx`, `StorefrontPage.jsx`):**
  - Replaced the flat 9-link navbar with 4 clean customer menus (`Storefront`, `Deals & Trade-In ▾`, `Verify & Safety ▾`, `Checkout` with live cart counter badge) and grouped staff links (`Admin BI`, `Security Center`) into a single `Admin ▾` dropdown hidden from guests and customers (preventing header overlap).
  - Upgraded `HomePage.jsx` with a split hero, 4 guarantee pillars, live `RecommendationWidget` right below the hero, live Featured Products strip from `/api/products`, a 4-step customer guide, and a global `Footer.jsx`.
  - Wired `RecommendationWidget` directly into `StorefrontPage.jsx` (open by default above the product grid with toggle & empty-search shortcut).
- **Interactive Store Specialist (`StoreAssistant.jsx` & `assistantBrain.js`):**
  - Floating bilingual/multilingual store assistant available on every route: explains the user's current page, runs step-by-step guided tours across pages (`Buy a Game`, `Buy Used Safely`, `Protect & Certify Gear`), answers feature FAQs, and queries `POST /api/recommendations` live inside chat.
- **6-Language Localization & Settings (`/settings` — `SettingsContext.jsx`, `translations.js`, `SettingsPage.jsx`):**
  - Added navbar & settings switcher supporting **English (`EN`)**, **العربية (`AR` with RTL)**, **Türkçe (`TR`)**, **Français (`FR`)**, **Deutsch (`DE`)**, and **Español (`ES`)**.
  - `StoreAssistant` automatically syncs with the selected site language, and `/settings` manages language, assistant sync, preferred console platform, compact bot mode, reduced motion, and local cart/trade-in state.
