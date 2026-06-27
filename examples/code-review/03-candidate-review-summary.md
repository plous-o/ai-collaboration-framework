# Checkout Tax Change Review Summary v1.1 Candidate

## Change

The checkout service calculates estimated sales tax during order review and includes it in the displayed order total before payment.

## Behavior

- On a successful tax-service response, checkout shows subtotal, estimated tax, and final total.
- If the tax service times out, checkout shows a clear retry state and does not allow payment with an unknown tax value.
- If the tax service returns an invalid amount, checkout logs the error and blocks payment until the estimate can be recalculated.

## Required Tests

- Successful tax calculation updates the displayed total.
- Timeout from the tax service blocks payment and shows the retry state.
- Invalid tax amount is rejected.
- Rounding is stable for currency values with two decimal places.
- Users without checkout permission cannot trigger tax calculation.

## Rollout And Monitoring

- Release behind a checkout tax flag.
- Monitor tax-service error rate, checkout completion rate, and payment-blocked events for the first release window.
- Roll back the flag if checkout completion drops or tax-service errors exceed the agreed threshold.

## Recommendation

Merge after the required tests pass and the rollout flag is configured.
