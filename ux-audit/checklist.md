# UX audit checklist

The 12 lenses of the `ux-audit` skill as yes/no checks. Use it on its own for a quick self-review, or let the skill use it as the detail behind each lens. A "no" is a candidate finding; decide its severity by its effect on the primary goal.

**Product:** ______________________  **Flow:** ______________________  **Goal:** ______________________

## 1. Clarity of purpose
- [ ] Within five seconds a new user can say what this is and who it is for
- [ ] The next action is obvious without scrolling
- [ ] The headline names an outcome, not a feature

## 2. Hierarchy and focus
- [ ] Each screen has one primary action, and it is the most prominent element
- [ ] Secondary actions look secondary (outline, text link)
- [ ] Destructive actions are separated from the primary one

## 3. Navigation and orientation
- [ ] The current location is visible (title, active tab, breadcrumb)
- [ ] Back works as expected and does not lose entered data
- [ ] In multi-step flows the user sees how many steps are left

## 4. Forms and input
- [ ] Every field is needed now; the rest can wait
- [ ] Labels stay visible while typing (not placeholder-only)
- [ ] Input types match the data (email, number, date keyboards on mobile)
- [ ] Errors appear next to the field, say how to fix, and keep what was typed

## 5. Feedback and states
- [ ] Loading, empty, error and success states exist for every view in scope
- [ ] Empty states say what will appear and give the action that fills them
- [ ] Every action gives feedback within a moment (pressed state, toast, change on screen)

## 6. Copy
- [ ] Buttons say what happens ("Pay $84", not "Submit")
- [ ] No internal jargon or unexplained abbreviations
- [ ] Error messages say what went wrong and what to do next

## 7. Consistency
- [ ] The same action uses the same label and style everywhere
- [ ] Spacing, type sizes and colours come from a small, repeated set
- [ ] Icons share one style and are not mixed with emoji

## 8. Trust and friction
- [ ] Price, fees and commitments are shown before the user commits
- [ ] Permissions are asked when needed, with a reason
- [ ] Sign-up is not required before the user sees value, where avoidable

## 9. Mobile and touch
- [ ] Touch targets are about 44 by 44pt or larger
- [ ] Main actions sit within thumb reach
- [ ] Nothing depends on hover; gestures have a visible alternative

## 10. Accessibility basics
- [ ] Body text contrast is at least 4.5:1, large text 3:1
- [ ] Keyboard focus is visible and follows a logical order
- [ ] Inputs have labels; meaning is never carried by colour alone
- [ ] Images that carry meaning have alt text

## 11. Growth hooks (when conversion matters)
- [ ] The value proposition is above the fold
- [ ] Proof (logos, numbers, quotes) sits next to the decision
- [ ] There is one clear call to action per section
- [ ] The path to the first success is short and obvious

## 12. Perceived speed
- [ ] Content appears fast, or skeletons hold its place
- [ ] Layout does not jump while loading
- [ ] Long tasks show progress and can be left running

---

Part of [ux-audit-skill](https://github.com/andhubanov/ux-audit-skill). MIT licensed.
