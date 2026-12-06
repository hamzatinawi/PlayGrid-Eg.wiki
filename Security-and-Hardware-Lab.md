# Security Architecture, Serial Vault & Gamepad Lab

## 1. Cryptographic Guarantees

### Password & Session Security
- Passwords hashed directly via `bcrypt.gensalt(rounds=12)` + `bcrypt.checkpw` (no deprecated `passlib` dependency).
- Stateless HS256 JWT tokens (`PyJWT`) validated by `get_current_user` and `require_roles(...)`.
- Unauthorized access attempts return `403 Forbidden` and automatically log `RBAC_ACCESS_DENIED` into `audit_logs`.

### Global SHA-256 Hash-Chain (`vault_events`)
Every hardware event forms an append-only global ledger ordered by `id ASC`:
- Block #1 anchors `prev_hash = "GENESIS"`.
- Subsequent blocks enforce `block[k].prev_hash == block[k-1].current_hash`.
- Canonical digest formula:
  ```text
  current_hash = SHA256(f"{prev_hash}|{device_id}|{event_type}|{canonical_payload_json}|{event_timestamp_iso}")
  ```
- Direct SQL tampering (`UPDATE` on `payload_json`) without recomputing the chain immediately triggers a hash mismatch in `GET /api/vault/admin/verify-integrity`.

### 6-Digit OTP Ownership Transfer
- Generated via `secrets.randbelow(900000) + 100000`.
- Stored strictly as `SHA256(otp)` with a 10-minute expiration, single-use lock, and 5-attempt brute-force lockout.
- Transfers are blocked (`400 Bad Request`) whenever a device is `FLAGGED_STOLEN`.

---

## 2. Live Gamepad Hardware Diagnostics Lab

- **Real Hardware Polling:** Reads `navigator.getGamepads()` via `requestAnimationFrame` at 60Hz+ with an interactive DualSense SVG visualizer.
- **3-Second Stick Drift Calibration:** Samples resting `(x, y)` vectors and computes Euclidean radial drift $\sqrt{x^2 + y^2} \times 100\%$, rendered on dual circular radar plots (`<=5%` safe, `5-10%` warning, `>10%` FAIL).
- **Simulation Mode:** Built-in `Healthy DualSense (Grade A)` and `Severe Stick Drift (Grade FAIL)` presets ensure reliable live demonstrations without requiring a physical controller.

---

## 3. Automated Role 1 QA Suite (`18/18 Passed` — `52/52` Total Across Roles 1–4)

| Suite | Cases | Coverage |
|---|---|---|
| `test_auth_rbac_audit.py` | `TC-01`..`TC-06` | Bcrypt hashing, failed-login audit, JWT 401, RBAC 403 isolation, CSV audit export |
| `test_serial_vault.py` | `TC-07`..`TC-15` | Genesis block, duplicate serial 409, public privacy masking, theft lock/recover, OTP security, raw-SQL tamper detection & restore |
| `test_gamepad_lab.py` | `TC-16`..`TC-18` | Grade A vs FAIL scoring, public QR cert verification & 404, Vault `GAMEPAD_LINKED` integration |
