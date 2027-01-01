# Changelog

## Unreleased

- [examples/README.md](examples/README.md): index of every example by product type, mode and goal
## v1.1.0 · 2026-12-27

More ways to audit, and examples for every product type.

### Skill
- quick audit mode: verdict, top 3 fixes and one strength, for a first look
- re-audit mode: compare against an earlier audit, with a status per finding (fixed, partly fixed, still open, can't check) and a progress line
- focus by product type: mobile app, SaaS dashboard, landing page, e-commerce
- new lens: perceived speed (skeletons, layout shift, instant feedback, progress on long tasks)
- client report template: [ux-audit/templates/client-report.md](ux-audit/templates/client-report.md)
- [checklist](ux-audit/checklist.md): the 12 lenses as printable yes/no checks

### Examples
- full reports: [onboarding](examples/onboarding.md), [pricing page](examples/pricing-page.md), [SaaS dashboard](examples/saas-dashboard.md), [mobile app](examples/mobile-app.md)
- [checkout re-audit](examples/checkout-re-audit.md), [client report sample](examples/client-report-sample.md), [quick audit of a landing page](examples/quick-audit-landing.md)

### Project
- CI validates the SKILL.md frontmatter and every relative link on each push
- issue templates for audit feedback and new check suggestions
- [CONTRIBUTING.md](CONTRIBUTING.md)

## v1.0.0 · 2026-11-20

- `ux-audit` skill: framing, flow walkthrough, 11 audit lenses, severity scale, report structure
- example report: [checkout flow](examples/checkout-flow.md)
- cover image and install instructions
