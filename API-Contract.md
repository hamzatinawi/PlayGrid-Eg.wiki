# Unified REST API Contract

- **Local Base URL:** `http://127.0.0.1:8000/api` (proxied automatically via `/api` on Vite port `5173`)
- **Swagger Interactive Docs:** `http://127.0.0.1:8000/docs`
- **Auth Header:** `Authorization: Bearer <jwt_token>`

---

## 1. System & Catalog Preview

| Method | Path | Access | Status |
|---|---|---|---|
| `GET` | `/api/health` | Public | ✅ Implemented |
| `GET` | `/api/products` | Public | ✅ Seeded Stub (Role 2 expands) |
| `GET` | `/api/products/{id}` | Public | ✅ Seeded Stub (Role 2 expands) |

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

## 5. Teammate Extension Endpoints (Contracted)

- **Role 2 (Storefront & Discovery):** `/api/products` (price/platform/PEGI/genre filters), `/api/products/compare`, `/api/wishlist`, `/api/products/{id}/reviews`.
- **Role 3 (Checkout & Orders):** `/api/cart`, `/api/coupons/validate`, `/api/orders` (`COD`, `INSTAPAY`, `VODAFONE_CASH`), `/api/orders/{id}/timeline`, `/api/orders/{id}/invoice.pdf`.
- **Role 4 (Admin BI & Analytics):** `/api/admin/bi/overview`, `/api/admin/bi/revenue-series`, `/api/admin/bi/low-stock`, `/api/admin/orders`, `/api/admin/returns`, `/api/admin/orders/export.csv`, `/api/recommendations`, `/api/admin/bi/search-gaps`.
