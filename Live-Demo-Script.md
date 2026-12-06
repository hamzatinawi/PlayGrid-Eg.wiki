# Professor / Evaluator Live Demo Script

Follow this end-to-end sequence to showcase **PlayGrid EG (v2)** across all four modules:

### Step 1 — Customer Landing, 6 Languages & Store Specialist (Role 1 UX)
1. Open `/` — show the **Storefront Preview**, **Smart Game Finder**, and **4-step Customer Guide**.
2. Switch the top navbar language selector (`EN` → `AR` or `TR`) and show the site + floating **Store Specialist** (`StoreAssistant`) auto-syncing.
3. Open **Store Specialist** → click **Explain here** or run a guided tour (**Buy Used Safely**), or request a game in Arabic (`"عايز لعبة كورة تحت ٢٠٠٠"`).
4. Open **Settings** (`/settings`) to show language sync, platform preference, reduced motion, and cart tools.

### Step 2 — Storefront, 3D Viewer, Squads & Trade-In (Role 2 — Muhammed)
1. Open `/store` — test bilingual search (`"فيفا ps5"`), **Smart Game Finder**, 2-product compare, and verified pre-owned trust badges.
2. Open a product (`/store/:id`) to inspect the interactive **Three.js 3D Viewer** + **Real Angles** gallery.
3. Showcase **Squad Split Bundles** (`/squad-bundles`) and **Instant EGP Trade-In** (`/trade-in`).

### Step 3 — Persistent Cart, Coupons, Checkout & PDF/QR Invoices (Role 3 — Lotfi)
1. Sign in as **Customer (Ahmed)** via `/login` (`ahmed@playgrid.eg` / `Gamer@123`) and add products to the cart from `/store` (watch the live Navbar cart badge update).
2. Open `/checkout`, apply promo coupon **`PLAY10`** (`10%` off) or **`CAIRO250`** (`250 EGP` off), choose **COD**, **InstaPay**, or **Vodafone Cash**, and place the order.
3. Inspect the live order timeline (`/orders/:orderId`), embedded **QR verification code**, and click **Download PDF Invoice** (`/api/orders/:id/invoice.pdf`).

### Step 4 — Public Anti-Theft Serial Check & OTP Transfer (Role 1 — Hamza)
1. Open `/vault/check` (no login required) and test **`PS5-EG-2024-99104`** (crimson **FLAGGED STOLEN** alert, masked privacy `yo***@playgrid.eg`, SHA-256 chain).
2. Open **My Vault** (`/vault/my-devices`) as Ahmed → transfer `PS5-EG-2025-88412` to `omar@playgrid.eg` via 6-digit OTP.

### Step 5 — Live Gamepad Diagnostics Lab & Security Center (Role 1 — Hamza)
1. Open `/gamepad-lab`, toggle **Simulation Mode: ON**, run the **3-Second Stick Drift Test**, and inspect the QR certificate (`/verify-cert/:code`).
2. Sign in as **Super Admin** (`admin@playgrid.eg` / `Admin@123`) → open **Admin → Security Center** (`/admin/security`) → run **Simulate Raw-SQL Tamper Attack**, then **Restore Authentic Ledger**, and export audit CSV.

### Step 6 — Admin BI & Analytics Dashboard (Role 4 — Hazem)
1. Open **Admin → Admin BI** (`/admin/bi`) to demonstrate all 6 tabs:
   - **Overview:** GMV, repeat customer rate, daily revenue & orders charts, platform/category/payment breakdowns.
   - **Stock:** Low-stock severity meters.
   - **Orders & Returns:** Status timeline updates (watch Role 3 customer orders appear live), formula-safe CSV export, and return/refund workflow.
   - **Radar & Recommendations:** Top missing-game demand (`gta vi`, `fc 26`) and Arabic/English recommendation telemetry.

### Step 7 — Engineering Rigor on GitHub
1. Show `git branch -a` (`main` & `dev` cleanly synced, merged feature branches pruned) and `git log --oneline --graph`.
2. Show GitHub **Actions** (`52/52 pytest` + `vite build` CI), **Wiki**, and **Sprint Board**.
