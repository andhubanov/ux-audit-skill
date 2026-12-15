# UX audit: Northwind Store mobile checkout

> Sample client report. It is the [checkout flow audit](checkout-flow.md) written into the [client report template](../ux-audit/templates/client-report.md). The product, client and figures are fictional.

**Prepared for:** Maya Lind, Head of Product, Northwind Store
**Prepared by:** Andrii Hubanov
**Date:** 15 December 2026
**Scope:** Mobile checkout, five steps from cart to payment (iOS screenshots)
**Primary goal:** Complete a payment

---

## Summary

Customers can complete a payment, but the flow loses many of them before they reach the card form. Five steps, a total that grows on the last screen and a promo code error that wipes the card details make checkout longer and riskier than it needs to be. Fixing the promo code error is the single change with the most impact.

| | Count |
| --- | --- |
| Blockers | 1 |
| Major | 2 |
| Minor | 1 |
| Polish | 1 |

## Recommended next steps

| # | Change | Impact | Effort |
| --- | --- | --- | --- |
| 1 | Keep card details when a promo code fails; show the error under the promo field | High | Low |
| 2 | Show the full total, delivery included, on every step | High | Medium |
| 3 | Merge address and delivery into one step (five steps become four) | Medium | Medium |

## Findings

### Blockers

#### Promo code error clears the form
- **Where:** step 4, payment
- **What happens:** an invalid promo code reloads the step and empties the card fields.
- **Why it matters:** customers who try a code have to type their card again, and many leave instead.
- **Recommendation:** validate the code inline, keep every field as entered, and show the error under the promo field only.

### Major

#### Total appears only on the last step
- **Where:** steps 1 to 4
- **What happens:** delivery cost is added at review, so the total jumps on the final screen.
- **Why it matters:** surprise costs are one of the most common reasons people abandon a checkout.
- **Recommendation:** a sticky summary with the full total, delivery included, on every step.

#### Primary button reads "Submit"
- **Where:** step 5, review
- **What happens:** the label does not say what will happen or how much will be charged.
- **Why it matters:** hesitation at the last step, the most expensive place to lose a customer.
- **Recommendation:** "Pay $84.20", with the amount updated live.

### Minor and polish

| Where | Issue | Recommendation |
| --- | --- | --- |
| Step 2, address | Errors appear only after "Continue", all at once at the top | Validate each field as it is left and show the message under it |
| Step 4, payment | Card brand icons use two styles and sizes | One icon set, one size |

## What works well

- Guest checkout is the default, so nobody is forced to create an account.
- Apple Pay is available; moving it above the card form would let more people use it.
- The progress indicator shows the current step clearly.

## Method and limits

Reviewed: screenshots of all five checkout steps on iOS, against the goal "complete a payment".
Not reviewed: desktop layout, the payment provider's own loading and error screens, and accessibility beyond what screenshots show.
This is an expert review, not user research. Recommended validation: a 5-user usability test of the full checkout on mobile, before and after fixes 1 and 2.
