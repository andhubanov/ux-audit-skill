# Example: SaaS pricing page audit

An illustrative report showing the output format of the `ux-audit` skill. The product is fictional: a team scheduling tool on desktop web. The pricing page has three plans, a comparison table and an FAQ, and leads to sign-up.

**Prompt:** "ux audit of our pricing page, goal is trial sign-ups on the Team plan" with full-page screenshots at 1440px and 390px attached.

---

## Verdict

Visitors can start a trial, but the page makes them work to choose a plan. Prices are shown per user per month without a total, the recommended plan is not marked, and the yearly toggle changes prices without saying so. The single biggest obstacle is the "Start trial" button on mobile, which sits below a 40-row comparison table.

## Top 3 fixes

1. **Put a "Start free trial" button inside each plan card on mobile.** Removes the only blocker.
2. **Mark Team as the recommended plan and show a total for a typical team.** One clear choice instead of three.
3. **Label the billing toggle with the saving ("Yearly, save 20%").** No silent price change.

## Findings

### [Blocker] Trial button is unreachable on mobile
Where: plan cards, 390px width
Problem: the plan cards stack and the only call to action is below the comparison table, about nine screens down.
Why it matters: mobile visitors who have chosen a plan cannot find how to start; most will not scroll that far.
Fix: a "Start free trial" button in every plan card, and a sticky button once the cards scroll out of view.

### [Major] No recommended plan
Where: plan cards
Problem: three cards with equal weight; nothing says which plan fits most teams.
Why it matters: an unguided choice between three options makes people postpone the decision.
Fix: a "Most popular" label and a highlighted border on Team, with one line on who it is for.

### [Major] Per-user price without a total
Where: plan cards
Problem: "$8 per user / month" is the only price; teams have to do the maths themselves.
Why it matters: buyers compare against a budget, and an unknown total feels risky.
Fix: a seat selector, or a line such as "$80 / month for a team of 10", updated live.

### [Major] Billing toggle changes prices silently
Where: above the plan cards
Problem: the toggle defaults to yearly and its label reads only "Monthly / Yearly".
Why it matters: visitors who miss it see a lower price at checkout than expected, or a higher one, and lose trust.
Fix: "Yearly, save 20%" as the label, and the billed amount under each price ("billed $96 yearly").

### [Minor] Comparison table repeats the cards
Where: comparison table
Problem: 40 rows, most of them ticked on every plan.
Fix: show only the rows that differ by default, with "Show all features" to expand.

### [Minor] FAQ answers the wrong questions
Where: FAQ
Problem: questions cover API limits and SSO; nothing on what happens when the trial ends or whether a card is required.
Fix: lead with "Do I need a card?", "What happens after 14 days?" and "Can I change plans later?".

### [Polish] Inconsistent currency format
Where: plan cards and table
Problem: "$8", "8 USD" and "$8.00" appear on the same page.
Fix: one format everywhere.

## What works

- "No credit card required" sits right under the trial button on desktop.
- Plan names describe who they are for (Solo, Team, Company), not abstract tiers.
- The Enterprise plan has a clear "Talk to sales" path instead of a hidden price.

## Not covered

Sign-up form and trial onboarding, localized pricing, checkout and payment, and accessibility beyond what screenshots show. Next step: a five-second test of the plan cards and an A/B test of the recommended-plan label.
