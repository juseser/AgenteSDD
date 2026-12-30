# Tasks 001 — Checkout Discount Coupons

Execute strictly in order. **One task per session.** Tests first (red → green), paste literal command output, then stop at the human gate.

- [ ] **T1 — Pure coupon discount calculator & clamping**
  - **Requirements:** FR-01, FR-06
  - **Scope:** `src/coupons/coupon-calculator.ts`, `tests/coupons/coupon-calculator.test.ts`
  - **Done when:** Unit tests cover percentage, fixed amount, code normalization, and `0.00` clamping; `npm test` passes with literal output.

- [ ] **T2 — Prisma schema & migration for `Coupon` and `CouponRedemption`**
  - **Requirements:** FR-04, FR-05, NFR-02
  - **Scope:** `prisma/schema.prisma`, generated migration (never hand-edited)
  - **Done when:** Migration applies cleanly on test DB and enforces unique `(couponId, customerId)` and unique `orderId`.

- [ ] **T3 — Coupon validation service & HTTP contract endpoint**
  - **Requirements:** FR-01, FR-02, FR-03, FR-04
  - **Scope:** `src/coupons/coupon.service.ts`, `src/checkout/checkout.controller.ts`, `tests/coupons/coupon-checkout.integration.test.ts`
  - **Done when:** All invalid/expired/already-used cases return exact `422` contract payloads; `npm test && npm run typecheck && npm run lint` pass with literal output.

- [ ] **T4 — Atomic & idempotent redemption on payment webhook**
  - **Requirements:** FR-05, NFR-02
  - **Scope:** `src/payments/webhook.handler.ts`, `tests/coupons/coupon-checkout.integration.test.ts`
  - **Done when:** Duplicate webhook deliveries record exactly one redemption; full gate (`npm test && npm run lint && npm run typecheck && npm run build`) passes with literal output.
