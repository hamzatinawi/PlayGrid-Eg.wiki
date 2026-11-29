# System Architecture & Unified ERD

PlayGrid EG (v2) follows a decoupled **Client–Server SPA + REST API** architecture with strict domain boundaries to prevent merge conflicts across the 4-person team.

```text
React 18 + Vite + Tailwind CSS (SPA)
 ├── /store, /checkout, /admin/bi          (Roles 2, 3 & 4 Modules)
 ├── /vault/check, /vault/my-devices       (Role 1: Anti-Theft Serial Vault)
 ├── /gamepad-lab, /verify-cert/:code      (Role 1: Live Gamepad Lab)
 └── /admin/security                       (Role 1: Super Admin Integrity & Audit)
        │
        ▼  REST / JSON + Bearer JWT (Vite /api Proxy)
FastAPI Backend (/api/*)
 ├── app/core/      -> config, bcrypt + PyJWT, RBAC guards, audit logger
 ├── app/models/    -> user, vault, gamepad, commerce, advanced
 ├── app/services/  -> hash_chain, otp_service, gamepad_service
 └── app/routers/   -> auth, audit, vault, gamepad, products
```

---

## Unified Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS ||--o{ AUDIT_LOGS : "triggers"
    USERS ||--o{ CONSOLE_VAULT_DEVICES : "owns"
    USERS ||--o{ VAULT_EVENTS : "acts_on"
    USERS ||--o{ OWNERSHIP_TRANSFER_OTPS : "initiates_or_receives"
    USERS ||--o{ GAMEPAD_CERTIFICATES : "issues"
    USERS ||--o{ WISHLISTS : "saves"
    USERS ||--o{ REVIEWS : "writes"
    USERS ||--o{ CART_ITEMS : "holds_in_cart"
    USERS ||--o{ ORDERS : "places"
    USERS ||--o{ RETURN_REQUESTS : "submits"
    USERS ||--o{ RECOMMENDATION_LOGS : "queries"
    USERS ||--o{ SWAP_LISTINGS : "lists"

    CONSOLE_VAULT_DEVICES ||--o{ VAULT_EVENTS : "records_hash_chain"
    CONSOLE_VAULT_DEVICES ||--o{ OWNERSHIP_TRANSFER_OTPS : "authorizes_transfer"
    CONSOLE_VAULT_DEVICES ||--o{ GAMEPAD_CERTIFICATES : "links_hardware"

    PRODUCTS ||--o{ WISHLISTS : "wishlisted_in"
    PRODUCTS ||--o{ REVIEWS : "reviewed_in"
    PRODUCTS ||--o{ CART_ITEMS : "added_to"
    PRODUCTS ||--o{ ORDER_ITEMS : "ordered_in"

    ORDERS ||--o{ ORDER_ITEMS : "contains"
    ORDERS ||--o{ ORDER_STATUS_HISTORY : "tracks"
    ORDERS ||--o{ RETURN_REQUESTS : "may_trigger"
    COUPONS ||--o{ ORDERS : "discounts"

    SWAP_CYCLES ||--o{ SWAP_LISTINGS : "groups"
```

---

## SQLAlchemy Domain File Map (`backend/app/models/`)

| Model File | Tables | Owner |
|---|---|---|
| `user.py` | `users`, `audit_logs` | **Role 1** (Implemented) |
| `vault.py` | `console_vault_devices`, `vault_events`, `ownership_transfer_otps` | **Role 1** (Implemented) |
| `gamepad.py` | `gamepad_certificates` | **Role 1** (Implemented) |
| `commerce.py` | `products`, `wishlists`, `reviews`, `cart_items`, `coupons`, `orders`, `order_items`, `order_status_history`, `return_requests`, `search_gaps`, `recommendation_logs` | **Roles 2, 3 & 4** (Pre-provisioned) |
| `advanced.py` | `swap_listings`, `swap_cycles`, `squad_checkouts`, `squad_contributions` | **Role 1** (Post-Wednesday Sprint) |
