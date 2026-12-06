# Unified REST API Contract

- **Local Base URL:** `http://127.0.0.1:8000/api` (proxied automatically via `/api` on Vite port `5173`)
- **Swagger Interactive Docs:** `http://127.0.0.1:8000/docs`
- **Auth Header:** `Authorization: Bearer <jwt_token>`

---

## 1. System & Health

| Method | Path | Access | Status |
|---|---|---|---|
| `GET` | `/api/health` | Public | ✅ Implemented |

---

## 2. Authentication, RBAC & Audit Trail — Role 1 (`✅ Implemented`)

| Method | Path | Role Required | Description |
|---|---|---|---|
| `POST` | `/api/auth/register` | Public | Register customer with bcrypt password hash |
| `POST` | `/api/auth/login` | Public | Authenticate & issue HS256 JWT; logs failed logins |
| `GET` | `/api/auth/me` | Authenticated | Return current user profile |
| `GET` | `/api/auth/users` | `super_admin` | List platform users |
| `GET` | `/api/audit-logs` | `super_admin` | Searchable, filterable enterprise audit trail |
| `GET` | `/api/audit-logs/export` | `super_admin` | Download filtered audit logs as `text/csv` |

---

## 3. Console Serial Vault & Hash Chain — Role 1 (`✅ Implemented`)

| Method | Path | Role Required | Description |
|---|---|---|---|
| `POST` | `/api/vault/register` | Authenticated | Register serial & anchor `REGISTERED` SHA-256 block |
| `GET` | `/api/vault/public/check/{serial}` | Public | Anti-theft status, masked owner, warranty, linked certs & event chain |
| `GET` | `/api/vault/my-devices` | Authenticated | List caller's owned hardware passports |
| `POST` | `/api/vault/{serial}/maintenance` | Owner / Admin | Append `MAINTENANCE_LOG` block |
| `POST` | `/api/vault/{serial}/report-stolen` | Owner / Admin | Set `FLAGGED_STOLEN` & block OTP transfers |
| `POST` | `/api/vault/{serial}/recover` | Owner / Admin | Restore `CLEAN` status & append `RECOVERED` block |
| `POST` | `/api/vault/{serial}/transfer/initiate` | Owner | Issue 6-digit SHA-256 hashed OTP (10-min TTL) |
| `POST` | `/api/vault/{serial}/transfer/confirm` | Owner / Buyer | Atomically transfer ownership & append `OWNERSHIP_TRANSFERRED` |
| `GET` | `/api/vault/admin/verify-integrity` | `super_admin` | Walk full ledger & pinpoint any hash/link tampering |
| `POST` | `/api/vault/admin/demo-tamper` | `super_admin` | Inject live raw-SQL tamper simulation for demo |
| `POST` | `/api/vault/admin/demo-restore` | `super_admin` | Restore tampered payload back to valid hash state |

---

## 4. Live Gamepad Diagnostics Lab — Role 1 (`✅ Implemented`)

| Method | Path | Role Required | Description |
|---|---|---|---|
| `POST` | `/api/gamepad/certificates` | Authenticated | Compute Grade (`A`/`B`/`C`/`FAIL`), persist cert, optionally append `GAMEPAD_LINKED` to Vault |
| `GET` | `/api/gamepad/certificates/{cert_code}` | Public | Verify hardware certificate via code or QR scan |
| `GET` | `/api/gamepad/my-certificates` | Authenticated | List certificates issued by current user |

---

## 5. Storefront, 3D Showcase, Squads & Trade-In — Role 2 (`✅ Implemented`)

- `GET /api/products` & `GET /api/products/{product_id}` — Bilingual search (`search`), facets (`category`, `platform`, `condition`, `pegi`, `max_price`), sorting & live Serial Vault / Gamepad Lab trust badges
- `GET /api/products/compare?ids=1,2` — Side-by-side 2-item comparison
- `GET / POST / DELETE /api/wishlist` — Persistent user wishlist
- `POST / GET /api/products/{product_id}/reviews` — Product reviews with `verified_purchase` detection
- `GET / POST /api/squad-bundles`, `POST /api/squad-bundles/preview`, `GET /api/squad-bundles/{share_code}`, `POST /api/squad-bundles/{share_code}/slots/{slot}/claim` — Group split-cost bundles (`8% / 12% / 15%`)
- `GET /api/trade-in/catalog`, `POST /api/trade-in/estimate`, `GET /api/trade-in/quotes/{quote_code}` — Instant EGP trade-in quotes with Gamepad Lab bonus & stolen-serial protection

---

## 6. Admin BI, Recommendations & Search-Gap Radar — Role 4 (`✅ Implemented`)

| Method | Path | Role Required | Description |
|---|---|---|---|
| `GET` | `/api/admin/bi/overview` | `super_admin` / `inventory_manager` | GMV (EGP), order KPIs, breakdowns & top products |
| `GET` | `/api/admin/bi/revenue-series` | `super_admin` / `inventory_manager` | Zero-filled daily revenue & order series |
| `GET` | `/api/admin/bi/low-stock` | `super_admin` / `inventory_manager` | Products at/below threshold with severity (`OUT_OF_STOCK` / `CRITICAL` / `LOW`) |
| `GET` | `/api/admin/orders` | `super_admin` / `inventory_manager` | Paginated, searchable orders with timelines |
| `PATCH` | `/api/admin/orders/{order_id}` | `super_admin` / `inventory_manager` | Update order status, append timeline & audit event |
| `GET` | `/api/admin/orders/export.csv` | `super_admin` / `inventory_manager` | UTF-8 BOM formula-safe CSV order export + audit log |
| `GET` / `PATCH` | `/api/admin/returns` / `/{return_id}` | `super_admin` / `inventory_manager` | Review, approve, reject, or refund customer returns |
| `GET` | `/api/admin/bi/search-gaps` | `super_admin` / `inventory_manager` | Missing-games demand radar from `search_gaps` |
| `GET` | `/api/admin/bi/recommendation-logs` | `super_admin` / `inventory_manager` | Recommendation query telemetry & zero-result stats |
| `POST` | `/api/recommendations` | Public (optional JWT) | Bilingual English/Arabic budget & genre recommendation engine |

---

## 7. Checkout, Coupons, Orders & PDF/QR Invoices — Role 3 (`✅ Implemented`)

| Method | Path | Role Required | Description |
|---|---|---|---|
| `GET` | `/api/cart` | Authenticated | Fetch persistent cart with `total_items` & `subtotal_egp` |
| `POST` | `/api/cart` (alias `/api/cart/items`) | Authenticated | Add/increment item with live `stock_qty` validation |
| `PATCH` | `/api/cart/{item_id}` (alias `/api/cart/items/{item_id}`) | Authenticated | Update quantity (`0` removes item) with stock guard |
| `DELETE` | `/api/cart/{item_id}` / `/api/cart` | Authenticated | Remove item or clear cart |
| `POST` | `/api/coupons/validate` | Authenticated | Validate promo code (`PLAY10`, `CAIRO250`) & compute discount |
| `POST` | `/api/orders` | Authenticated | Atomic checkout (`COD`, `INSTAPAY`, `VODAFONE_CASH`), stock deduction & `PLACED` timeline event |
| `GET` | `/api/orders/my` | Authenticated | List caller's orders sorted newest first |
| `GET` | `/api/orders/{order_id}/timeline` | Owner / Staff | Full order details & chronological `OrderStatusEvent` timeline |
| `GET` | `/api/orders/{order_id}/invoice.pdf` | Owner / Staff | Download branded EGP PDF receipt with embedded verification QR code |
