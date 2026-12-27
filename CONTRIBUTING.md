# Contributing

Thanks for helping make the audits sharper. Small, focused changes are easiest to review.

## Ways to help

- **Report a weak audit.** If the skill missed a problem, flagged a non-problem, ranked something wrong or gave a vague fix, [open an "Audit feedback" issue](https://github.com/andhubanov/ux-audit-skill/issues/new/choose). Remove anything confidential from screenshots first.
- **Suggest a check.** Use the "Suggest a check" issue form, with why it matters and an example.
- **Add an example report** for a product type or flow that is not covered yet.
- **Improve the skill text** in `ux-audit/SKILL.md` or the [checklist](ux-audit/checklist.md).

## Where things live

| Path | What |
| --- | --- |
| `ux-audit/SKILL.md` | The skill: framing, lenses, report format, quick and re-audit modes |
| `ux-audit/checklist.md` | The 12 lenses as yes/no checks |
| `ux-audit/templates/` | Templates the skill fills in, such as the client report |
| `examples/` | Sample reports; fictional products only |
| `scripts/validate.mjs` | Checks the skill frontmatter and every relative link |

## Rules for changes

- **Every finding is based on something visible.** Examples must not invent metrics or research results.
- **Examples use fictional products.** No real company names, screenshots or customer data.
- **Keep the report format** when adding an example: Verdict, Top 3 fixes, Findings with severity (Blocker, Major, Minor, Polish), What works, Not covered.
- **A new lens is rare.** Prefer adding a concrete check to an existing lens in the checklist. If a new lens is needed, add it to both `SKILL.md` and `checklist.md`.
- **Keep the skill short.** `SKILL.md` is read by the model on every audit; move long detail into a linked file.
- Add a line under `## Unreleased` in `CHANGELOG.md`.

## Before opening a pull request

```bash
node scripts/validate.mjs   # must end with "all checks pass"
```

If you changed `SKILL.md`, run an audit with the changed skill on one of the examples and check that the output still follows the report format.

By contributing you agree that your changes are released under the MIT license.
