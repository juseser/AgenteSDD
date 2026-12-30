# Plan 001 — Checkout Discount Coupons

## Context
- **Spec:** `examples/001-discount-coupons/spec.md` (Status: approved)
- **Critical zones touched:** Checkout total calculation, payment webhook handler, DB migrations.

## Data Model
- `Coupon`: `id`, `code` (unique, uppercase), `type` (`PERCENT` | `FIXED`), `valueCents`, `expiresAt`, `maxRedemptions`, `active`.
- `CouponRedemption`: `id`, `couponId`, `customerId`, `orderId` (unique), `redeemedAt`.
  - Unique constraint on `(couponId, customerId)` when single-use is enforced; unique `orderId` guarantees webhook idempotency (NFR-02).

## API Contract
- `POST /api/v1/checkout/coupons/validate`
  - Request: `{ code: string, subtotalCents: number }`
  - `200 OK`: `{ valid: true, code: string, discountCents: number, finalTotalCents: number }`
  - `422 Unprocessable Entity`: `{ valid: false, reason: "INVALID" | "EXPIRED" | "ALREADY_USED", message: string }`

## Files & Responsibilities
- `src/coupons/coupon-calculator.ts` — Pure discount calculation + `0.00` clamping (FR-01, FR-06).
- `src/coupons/coupon.service.ts` — Validation, normalization, and atomic transactional redemption (FR-02, FR-03, FR-04, FR-05).
- `src/checkout/checkout.controller.ts` — Boundary validation (Zod) and HTTP contract mapping.
- `src/payments/webhook.handler.ts` — Idempotent redemption on `payment_intent.succeeded`.
- `tests/coupons/coupon-calculator.test.ts` — Hermetic pure unit tests.
- `tests/coupons/coupon-checkout.integration.test.ts` — Contract + concurrency + idempotency tests.

## Key Decisions (with Discarded Alternatives)
1. **Normalize codes at service boundary (`trim().toUpperCase()`)** instead of case-insensitive DB collations — keeps lookup portable and explicit.
2. **Idempotency via unique `orderId` on `CouponRedemption`** instead of an in-memory cache — survives restarts and protects against concurrent webhook retries.

## Test Strategy
- Hermetic Vitest suite (`npm test`) using deterministic fixtures and an isolated test DB.
- No live Stripe API calls in automated tests.

## Requirement Coverage Matrix
| Requirement | Automated Test |
|---|---|
| FR-01 | `coupon-calculator.test.ts` (percent + fixed) & `coupon-checkout.integration.test.ts` |
| FR-02 | `coupon-checkout.integration.test.ts` (unknown code → 422 `INVALID`) |
| FR-03 | `coupon-checkout.integration.test.ts` (past `expiresAt` → 422 `EXPIRED`) |
| FR-04 | `coupon-checkout.integration.test.ts` (already redeemed → 422 `ALREADY_USED`) |
| FR-05 | `coupon-checkout.integration.test.ts` (atomic commit + duplicate webhook idempotency) |
| FR-06 | `coupon-calculator.test.ts` (fixed \$50 on \$30 order → `finalTotalCents === 0`) |

## Risks
- Race condition when two requests redeem the last available coupon slot → mitigated with DB unique constraint + transactional check.

## Deviations
*(None yet. Any deviation during implementation must be logged here before marking a task done.)*
