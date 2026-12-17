# PlayGrid EG — Gaming Commerce & Hardware Verification Ecosystem

Welcome to the official engineering Wiki for **PlayGrid EG (`v2.0.0`)** — a **Nile University Senior Graduation Project (GP1 Final Release)** evaluated by **Dr. Ahmed El Nokrashy** and Course Coordinator **Dr. Noha Gamal El-din**.

> **Live 24/7 Production App (Railway Cloud):** **[https://playgrid-eg-nu.up.railway.app/](https://playgrid-eg-nu.up.railway.app/)**  
> Open on any mobile phone or desktop browser — use **1-Click Demo Quick-Login** on `/login` for instant Customer or Super Admin evaluation.

Built with **React 18 (Vite + Tailwind CSS)**, **FastAPI**, and **SQLAlchemy** (SQLite locally + PostgreSQL-ready for 24/7 cloud deployment).

---

## Core Innovation Pillars

1. **Mobile-First PlayStation/Amazon-Style UX & Full EN / العربية (RTL):**
   - Responsive mobile header with instant product/serial autocomplete, sticky 5-tab mobile bottom bar (`Home`, `Store`, `Pro Tools`, `My Vault`, `Account`), 4-step interactive onboarding modal, and instant `EN / عربي (RTL)` auto-flip verified with zero horizontal overflow on `390x844`, `412x915`, and `1280x800`.
2. **Pro Hardware Diagnostic Lab (Flagship Feature):**
   - Real-time `Web Gamepad API` telemetry + built-in Simulation Mode, **Dual Analog Stick Circularity & Error Rate Radar**, **L2/R2 Trigger Linearity Curves**, **Polling Rate & Input Latency Benchmark**, haptic motor pulse test, server-side `Grade A–FAIL` QR certificate (`/verify-cert/:code`), auto-registration to **My Vault**, and instant **Boosted Trade-In Value**.
3. **Cryptographic Anti-Theft Console Serial Vault:**
   - Deterministic global `SHA-256` hash-chain ledger protecting Egypt's secondhand PlayStation market with public serial authenticity & warranty lookup, theft alerts, 6-digit OTP ownership transfers, and an interactive raw-SQL Tamper & Restore Security Lab.
4. **Bilingual Storefront, HD Photo Studio, Squad Bundles & Trade-In:**
   - 40-SKU Egyptian EGP catalog with Arabic/English search, HD Photo Studio with 2x inspection zoom, 2-item compare, Wishlist Price-Drop Alerts, Squad Split Bundles (`8% / 12% / 15%`), and instant EGP Trade-In credit applied atomically at checkout.
5. **Smart AI Shopping Copilot & End-to-End Checkout / 4-Stage Tracking:**
   - Context-aware **PlayGrid AI Copilot** recommending rigs and Squad Bundles by EGP budget with one-tap **Add Bundle to Cart**, COD / InstaPay / Vodafone Cash checkout, promo coupons (`PLAY10`, `CAIRO250`), 4-stage visual order tracking (`Confirmed` → `Diagnostic Verified` → `Out for Delivery` → `Delivered`), and branded PDF/QR invoices.
6. **Unified Admin Command Center (4 Hubs):**
   - Executive BI & revenue/category charts, live Inventory & Low-Stock management, Orders & Trade-In approval queue, and immutable RBAC Security & Audit Log viewer with formula-safe CSV export.
7. **24/7 Single-Origin Cloud Deployment:**
   - FastAPI serves both `/api/*` and the compiled `frontend/dist` SPA under one HTTPS origin with `DATABASE_URL` PostgreSQL support, idempotent startup seeding, `Dockerfile`, `render.yaml`, `railway.json`, `vercel.json`, and `DEPLOY.md`.

---

## Project Team & Role Attribution

| Team Member | Student ID | GitHub | Role & Ownership | Status |
|---|---|---|---|---|
| **Hamza Ahmed Ismael** | `231002474` | [@hamzatinawi](https://github.com/hamzatinawi) | **Role 1 (Team Lead):** Auth/RBAC, Security & Audit Logs, SHA-256 Serial Vault, Pro Gamepad Lab, Mobile-First UX, EN/AR RTL, AI Copilot & Cloud DevOps | ✅ Complete |
| **Mohammed Ziyad Alshhada** | `231002617` | [@Muhammedziyad2317](https://github.com/Muhammedziyad2317) | **Role 2:** Bilingual Storefront, Discovery & Filters, Product Showcase, Compare, Wishlist, Squad Split Bundles & Instant Trade-In | ✅ Complete |
| **Lotfe Eissah Albarbari** | `231001631` | [@lotfe1eissah](https://github.com/lotfe1eissah) | **Role 3:** Persistent Cart, Promo Coupons (`PLAY10`, `CAIRO250`), COD / InstaPay / Vodafone Cash Checkout, 4-Stage Order Timeline & PDF/QR Invoices | ✅ Complete |
| **Hazem Gamal Muhammed** | `231001607` | [@hazemgamaal](https://github.com/hazemgamaal) | **Role 4:** Admin BI & Analytics Command Center, Inventory & Low-Stock Alerts, Returns Workflow, CSV Export & Search-Gap Radar | ✅ Complete |

> **Verified Quality Gate (`main`):** `56/56 pytest` passing (`0` warnings) + `vite build` clean + single-origin production server verified.

---

## Documentation Directory

- [[Security, Serial Vault & Pro Hardware Lab|Security-and-Hardware-Lab]]
- [[Role 2 — Storefront, Squads & Trade-In|Role‐2‐Storefront‐Guide]]
- [[Role 3 — Cart, Checkout, Tracking & PDF/QR Invoices|Role-3-Checkout-and-Orders]]
- [[Role 4 — Admin BI & Command Center|Role-4-Admin-BI-and-Customer-UX]]
- [[Architecture & ERD|Architecture-and-ERD]]
- [[REST API Contract|API-Contract]]
- [[Evaluator Live Demo Script|Live-Demo-Script]]
- [[24/7 Cloud Deployment Guide|Cloud-Deployment-Guide]]
- [[Team & Git Workflow Guide|Team-Onboarding-Guide]]
- [[Roadmap: GP1 Shipped vs GP2 R&D|Next-Phase-Cloud-and-Mobile-Roadmap]]

---

## Seeded Demo Accounts (1-Click Login Available on `/login`)

| Role | Email | Password | Primary Use |
|---|---|---|---|
| **Demo Player (1-Tap)** | `player@playgrid.eg` | `Player@123` | Pre-loaded Vault devices, Grade-A cert (`PG-CERT-PLAYER1`), price-drop alerts, Trade-In quote (`PG-TRD-DEMO01`) & active 4-stage order (`PG-ORD-DEMO-01`) |
| **Super Admin (1-Tap)** | `admin@playgrid.eg` | `Admin@123` | Unified Admin Command Center (`/admin/bi`), Security Center (`/admin/security`), Tamper Lab & Audit CSV |
| **Inventory Manager** | `inventory@playgrid.eg` | `Inv@123` | Admin BI & inventory management with RBAC isolation (`403` on Super Admin tamper tools) |
| **Customer (Seller)** | `ahmed@playgrid.eg` | `Gamer@123` | Owns `PS5-EG-2025-88412` & `DS5-EG-2025-77301` (`PG-CERT-DEMO01`) for live OTP transfer |
| **Customer (Buyer)** | `omar@playgrid.eg` | `Gamer@123` | Recipient for 6-digit OTP ownership transfer |
| **Customer (Stolen Alert)** | `youssef@playgrid.eg` | `Gamer@123` | Owner of flagged stolen console `PS5-EG-2024-99104` |
