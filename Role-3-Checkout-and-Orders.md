# Role 3 — Cart, Checkout, Order Timeline & PDF/QR Invoices

Maintained by **Lotfi (`lotfe1eissah`)** and integrated into `dev` & `main` via **PR #17** (`3/3` Role 3 pytest checks passing).

---

## 1. Backend Implementation (`backend/app/`)

- **`routers/cart.py`:** Persistent shopping cart backed by `cart_items`, enforcing live `Product.stock_qty` limits on every add/update:
  - `GET /api/cart` — Fetch authenticated user's cart with computed `total_items` and `subtotal_egp`
  - `POST /api/cart` (and `/api/cart/items`) — Add or increment product quantity with stock validation
  - `PATCH /api/cart/{item_id}` (and `/api/cart/items/{item_id}`) — Update item quantity (`0` deletes item)
  - `DELETE /api/cart/{item_id}` (and `/api/cart/items/{item_id}`) / `DELETE /api/cart` — Remove item or clear cart
- **`routers/coupons.py`:**
  - `POST /api/coupons/validate` — Validates active status, expiration date, usage caps, and minimum EGP order thresholds (seeded: `PLAY10` = 10% off >= 1,000 EGP, `CAIRO250` = 250 EGP off >= 2,000 EGP).
- **`routers/orders.py` & `services/checkout_service.py`:**
  - `POST /api/orders` — Atomic transactional checkout: verifies stock, applies coupon, decrements `stock_qty`, generates `PG-ORD-YYYYMMDD-XXXXXX`, supports **COD**, **InstaPay** (requires `payment_reference`), and **Vodafone Cash** (requires `payment_reference`), appends initial `PLACED` event to `order_status_history`, clears cart, and records `ORDER_PLACED` in `audit_logs`.
  - `GET /api/orders/my` — Customer order history sorted newest first.
  - `GET /api/orders/{order_id}/timeline` — Full order details and chronological `OrderStatusEvent` timeline (`PLACED -> CONFIRMED -> PACKED -> SHIPPED -> DELIVERED`, or `RETURN_REQUESTED`).
- **`services/invoice_service.py`:**
  - `GET /api/orders/{order_id}/invoice.pdf` — Generates a branded PlayGrid EG EGP receipt PDF (`reportlab`) with an embedded verification QR code (`qrcode[pil]`) linking to the order timeline.
- **Automated Tests (`backend/tests/test_checkout_orders.py`):**
  - `test_cart_crud_and_stock_validation`
  - `test_coupon_validation_play10_and_cairo250`
  - `test_order_checkout_timeline_and_pdf_invoice`

---

## 2. Frontend Implementation (`frontend/src/`)

- **`context/CartContext.jsx`:** Syncs persistent `/api/cart` state across the Navbar live cart badge, `StorefrontPage`, and `CheckoutPage`.
- **`modules/checkout/CheckoutPage.jsx` (`/checkout`):** Cart quantity controls, promo coupon applier (`PLAY10`, `CAIRO250`), pre-filled Egyptian shipping form, payment method selector (`COD`, `INSTAPAY`, `VODAFONE_CASH`), and order submission.
- **`modules/checkout/MyOrdersPage.jsx` (`/orders`):** Authenticated customer order list with status badges (`OrderStatusBadge.jsx`), payment methods, and EGP totals.
- **`modules/checkout/OrderDetailPage.jsx` (`/orders/:orderId`):** Interactive step-by-step order timeline, embedded `QRCodeSVG` verification code, and one-click PDF invoice download.
