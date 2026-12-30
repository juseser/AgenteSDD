# Spec 001 — Checkout Discount Coupons
Status: approved

## Goal
Allow customers to apply promotional discount coupons during checkout while preventing expired, single-use, or invalid codes from altering payment totals or double-charging cards.

## Scope
- Coupon validation and discount preview in checkout.
- Atomic coupon redemption upon confirmed payment.
- Clear user-facing rejection messages for invalid/expired/used coupons.

## Functional Requirements (EARS)
- **FR-01** — WHEN a customer submits an active coupon code at checkout, THE SYSTEM SHALL calculate the discounted total and display the discount line item before payment capture.
- **FR-02** — IF a customer submits a coupon code that does not exist, THEN THE SYSTEM SHALL reject the code and display `"Coupon code is invalid"` without modifying the order total.
- **FR-03** — IF a customer submits a coupon whose expiration timestamp has passed, THEN THE SYSTEM SHALL reject the code and display `"Coupon code has expired"` without modifying the order total.
- **FR-04** — WHILE a single-use coupon has already been redeemed by the customer, WHEN the customer submits that coupon again, THE SYSTEM SHALL reject the code and display `"Coupon has already been used"`.
- **FR-05** — WHEN payment capture succeeds for an order with an applied coupon, THE SYSTEM SHALL record the coupon redemption atomically with the order confirmation.
- **FR-06** — IF a fixed-amount coupon exceeds the order subtotal, THEN THE SYSTEM SHALL clamp the discounted total to `0.00` and never produce a negative amount.

## Non-Functional Requirements
- **NFR-01** — Coupon validation responses must complete within 200 ms p95 under normal load.
- **NFR-02** — Duplicate payment webhook deliveries must be idempotent and never increment redemption count twice.

## Edge Cases
| Case | Expected Behavior | Requirement |
|---|---|---|
| Lowercase/whitespace input (`" save20 "`) | Normalize (trim + uppercase) before lookup | FR-01 |
| Coupon expires between preview and payment capture | Reject capture or re-validate atomically before charging | FR-03, FR-05 |
| Two concurrent checkouts with the last remaining redemption | Only one succeeds; the second receives a clean rejection | FR-04, FR-05 |
| Fixed \$50 coupon on a \$30 order | Total becomes `0.00`, not `-20.00` | FR-06 |

## Out of Scope
- Admin UI for creating/editing coupons (covered in a separate spec).
- Stacking multiple coupons on a single order.

## Completion Criteria
- [ ] All FR-01 through FR-06 covered by hermetic unit/integration tests.
- [ ] Zero negative totals or duplicate redemptions under concurrent webhook delivery.
- [ ] `npm test`, `npm run lint`, and `npm run typecheck` pass with literal output.

## Decisions Delegated to Plan
- Exact database schema for `coupons` and `coupon_redemptions`.
- API endpoint path and error code payload shape.
