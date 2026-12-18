# Example: SaaS dashboard audit

An illustrative report showing the output format of the `ux-audit` skill. The product is fictional: an analytics dashboard for small e-commerce teams, reviewed on the main "Overview" screen of a brand-new account and of an account with three months of data.

**Prompt:** "ux audit of our dashboard, goal is that a new user finds one insight and acts on it in the first session" with screenshots of the Overview screen for an empty and a full account attached.

**Product type:** SaaS dashboard, so the audit weights information density, empty states for new accounts, filters and tables.

---

## Verdict

Experienced users can read the dashboard, but a new user has nothing to act on. A new account opens on twelve empty charts with "No data", and the one thing that would fill them, connecting a store, sits in Settings. Once data arrives, twelve equally weighted cards make it hard to see what changed. The single biggest obstacle is the empty first screen.

## Top 3 fixes

1. **Replace the empty charts with a setup checklist whose first step is "Connect your store".** A new user has one clear next action.
2. **Lead with three headline metrics and their change against last period; move the rest below.** The question "what changed?" is answered at a glance.
3. **Turn each headline change into a link to the filtered report behind it.** An insight leads straight to the detail and an action.

## Findings

### [Blocker] New accounts land on twelve empty charts
Where: Overview, new account
Problem: every card says "No data". Nothing explains where data comes from, and the store connection lives in Settings → Integrations.
Why it matters: the user cannot reach any insight in the first session, which is the goal of the screen.
Fix: an empty state that shows a 3-step setup checklist (connect store, set currency, invite a teammate), with "Connect your store" as the primary button, and a sample-data preview so the user sees what they will get.

### [Major] Twelve cards with equal weight
Where: Overview, account with data
Problem: revenue, orders, refunds, sessions and eight other metrics use the same card size and style; nothing shows what changed.
Why it matters: the user has to compare numbers in their head, so the screen informs but does not point to anything.
Fix: three headline metrics at the top with change against the previous period (number and arrow), the rest in a compact grid below. Let users pin their own three.

### [Major] Date range and filters reset on every visit
Where: Overview toolbar
Problem: the range always opens at "Last 7 days" and the channel filter clears when leaving the page.
Why it matters: returning users repeat the same setup each time, and comparisons across visits become unreliable.
Fix: remember the last range and filters per user; show active filters as removable chips.

### [Minor] Top products table does not fit a laptop screen
Where: Top products table, 1280px wide
Problem: seven columns overflow; the most useful one, "Change", is cut off and needs a sideways scroll.
Fix: put "Change" next to the product name, hide two low-value columns behind "Columns", and allow sorting by change.

### [Minor] Exports give no feedback
Where: "Export CSV"
Problem: nothing happens on click for several seconds while the file is prepared.
Fix: show a progress state on the button and a toast when the download starts; for large exports, email a link.

### [Polish] Chart colours carry meaning without labels
Where: Revenue by channel chart
Problem: channels are told apart only by colour, and two of them are close shades of blue.
Fix: label lines directly at their ends and use a palette with clearly distinct hues.

## What works

- Numbers are formatted well: currency, thousands separators and compact units are consistent.
- Every chart has a clear title and a visible time range.
- Loading uses skeletons that keep the layout stable.

## Not covered

Other screens (Reports, Settings), mobile layout, the store connection flow itself, and accessibility beyond what screenshots show. Next step: watch 5 new users from sign-up to their first insight and time it.
