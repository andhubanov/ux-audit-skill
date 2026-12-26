# Example: checkout re-audit

An illustrative report showing the skill's re-audit mode. It checks the fictional mobile checkout from the [checkout flow audit](checkout-flow.md) after the team shipped changes.

**Prompt:** "re-audit the checkout, here is the earlier audit" with the earlier report and new screenshots of each step attached.

---

**Progress: 3 of 5 findings fixed, 1 partly fixed, 1 still open, 1 new.**

## Verdict

The checkout is now four steps instead of five, the promo code no longer wipes the card details, and the full total shows from the first step. Most of the friction before payment is gone. What remains is at the very end: the new one-tap Apple Pay button opens a sheet with a different total from the one on screen, which needs fixing before anything else.

## Top 3 fixes

1. **Show the same total in the Apple Pay sheet as on the review screen.** Removes the new major issue.
2. **Finish the button label: "Pay $84.20", updated live.** It now reads "Pay now".
3. **Validate address fields as they are left.** The only finding still open.

## Earlier findings

### [Blocker] Promo code error clears the form · Fixed
An invalid code now shows an error under the promo field, and the card fields keep what was typed.

### [Major] Primary button reads "Submit" · Partly fixed
It now reads "Pay now". Better, but the amount is still missing at the most expensive step to lose someone. Remaining fix: "Pay $84.20", with the amount updated live.

### [Major] Total appears only on the last step · Fixed
A sticky summary with the full total, delivery included, is visible on every step.

### [Minor] No inline validation · Still open
Address errors still appear only after "Continue", all at once at the top. Severity unchanged.

### [Polish] Inconsistent card icons · Fixed
All card brand icons now use one set at one size.

## New findings

### [Major] Apple Pay sheet shows a different total
Where: step 4, Apple Pay button
Problem: the sheet shows the subtotal without delivery ($79.20), while the screen shows $84.20.
Why it matters: a mismatch at the moment of paying looks like an error or a hidden charge, and people cancel.
Fix: pass the full total, delivery included, to the payment sheet as a separate line item.

## What works

- Address and delivery are merged into one step, as recommended: four steps instead of five.
- Apple Pay now sits above the card form.
- Guest checkout is still the default.

## Not covered

Desktop, the payment provider's own error screens, and accessibility beyond what screenshots show. Next step: repeat the 5-user test on mobile and compare completion rates with the first round.
