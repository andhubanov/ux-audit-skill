# ux-audit-skill

[![check](https://github.com/andhubanov/ux-audit-skill/actions/workflows/check.yml/badge.svg)](https://github.com/andhubanov/ux-audit-skill/actions/workflows/check.yml)

![ux-audit: a ux audit by a senior product designer](assets/cover.png)

A skill for Claude that runs a structured UX audit. Give it a screenshot, a URL, a Figma link or a description of a flow. It returns a short verdict, the three fixes that matter most, and ranked findings with concrete changes.

## What you get

- a verdict on whether the user can reach the primary goal
- the top three fixes by impact and effort
- findings ranked as blocker, major, minor and polish, each with the problem, why it matters and the fix
- what already works, and what the audit could not judge

## Example

Full sample reports (all examples, by product type and mode, are listed in [examples/](examples/README.md)):

- [checkout flow audit](examples/checkout-flow.md) · mobile checkout, goal: completed payments
- [onboarding audit](examples/onboarding.md) · budgeting app, goal: first budget created
- [pricing page audit](examples/pricing-page.md) · SaaS pricing page, goal: Team plan trial sign-ups
- [SaaS dashboard audit](examples/saas-dashboard.md) · analytics dashboard, goal: a new user finds and acts on one insight
- [mobile app audit](examples/mobile-app.md) · iOS habit tracker, goal: log today's habits in under 10 seconds

## Quick audit

Ask for a "quick audit" to get only the verdict, the top 3 fixes and one thing that works. Useful for a first look, a stand-up, or a post. See [a quick audit of a landing page](examples/quick-audit-landing.md).

## Checklist

The 12 lenses as yes/no checks, ready to print or use for a quick self-review without Claude: [ux-audit/checklist.md](ux-audit/checklist.md).

## Re-audit

Share an earlier audit with the updated screens and ask to "re-audit". Each earlier finding gets a status (fixed, partly fixed, still open, can't check), new problems are added, and the report opens with a progress line such as "4 of 6 findings fixed". See [a sample re-audit](examples/checkout-re-audit.md) of the checkout example.

## Client report

Ask for "a client report" and the audit is written into [a ready template](ux-audit/templates/client-report.md): summary with counts by severity, next steps with impact and effort, findings, and a method section. Paste it into a doc or export to PDF. See [a filled-in sample](examples/client-report-sample.md).

## Install

Claude Code: copy the `ux-audit` folder into `~/.claude/skills/`.

```bash
git clone https://github.com/andhubanov/ux-audit-skill.git
cp -r ux-audit-skill/ux-audit ~/.claude/skills/
```

Other Claude apps with skills support: upload the `ux-audit` folder as a skill.

## Use

Ask in plain language:

- "audit this onboarding" and attach screenshots
- "review the signup flow at https://example.com for usability"
- "ux audit of this pricing page, goal is trial starts"

## What it checks

Clarity of purpose, hierarchy, navigation, forms, states and feedback, copy, consistency, trust and friction, mobile, accessibility basics, perceived speed, and growth hooks when conversion matters. The audit adds a focus for the product type: mobile app, SaaS dashboard, landing page or e-commerce.

## Feedback

If an audit missed something or ranked it wrong, [open an issue](https://github.com/andhubanov/ux-audit-skill/issues/new/choose). Suggestions for new checks are welcome too. To change the skill or add an example, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT

---

made by [@AndriiDsgn](https://x.com/AndriiDsgn) · [hubanov.space](https://hubanov.space/)
