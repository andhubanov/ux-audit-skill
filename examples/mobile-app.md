# Example: mobile app audit

An illustrative report showing the output format of the `ux-audit` skill. The product is fictional: a habit tracker for iOS. The review covers the home screen and the "log a habit" flow, which is the action users repeat every day.

**Prompt:** "audit the home screen and logging flow of our habit app, goal is that users log today's habits in under 10 seconds" with screenshots on iPhone 15 and iPhone SE attached.

**Product type:** mobile app, so the audit weights thumb reach and touch targets, permission timing, gestures with visible alternatives and offline behaviour.

---

## Verdict

Logging a habit works, but it takes three taps and a confirmation screen, so the 10-second goal is missed on most days. The main action sits at the top of the screen, out of thumb reach, and swipe-to-complete is the only shortcut, with nothing on screen that shows it exists. The single biggest obstacle is the extra confirmation step after every log.

## Top 3 fixes

1. **Log with one tap on the habit row, with undo in a toast instead of a confirmation screen.** Three taps become one.
2. **Move "Add habit" from the top-right corner to a bottom button.** The main actions sit in thumb reach.
3. **Show a check button on each row, keeping swipe as a shortcut.** The fastest path becomes visible.

## Findings

### [Major] Every log opens a confirmation screen
Where: home → habit row → "Done" → confirmation
Problem: after tapping "Done", a full screen asks "Mark as done for today?" with "Confirm" and "Cancel".
Why it matters: the confirmation doubles the time of the daily action and adds no safety; a mistaken log is easy to undo.
Fix: complete on one tap, show "Meditate logged · Undo" in a toast for 5 seconds.

### [Major] Main actions sit at the top of the screen
Where: home, iPhone 15
Problem: "Add habit" and the date switcher are in the top bar, the hardest area to reach with one hand.
Why it matters: the app is used one-handed, often on the go; reaching up means switching grip or using two hands.
Fix: a bottom button for "Add habit"; swipe left and right on the list to change the day, with the date shown in the title.

### [Major] Swipe-to-complete is the only shortcut and it is invisible
Where: habit rows
Problem: swiping a row right completes it, but nothing hints at the gesture and there is no button for it.
Why it matters: most users never find it, and users with motor impairments or VoiceOver cannot rely on swipes.
Fix: a visible check button on each row; keep the swipe and add it as a VoiceOver custom action.

### [Minor] Notification permission requested on first launch
Where: first launch, before onboarding
Problem: the system prompt appears before the user knows what reminders are for.
Fix: ask after the first habit is created, with a pre-prompt: "Remind you at 8:00 to meditate?"

### [Minor] Logging fails silently offline
Where: home, airplane mode
Problem: the check animates, then reverts a few seconds later with no message.
Fix: save locally, show the habit as done, sync when back online and show a small "Will sync" mark until then.

### [Polish] Touch targets on iPhone SE
Where: habit rows on a 375pt-wide screen
Problem: the row's "Done" button is about 32pt tall.
Fix: at least 44pt, or make the whole row the target.

## What works

- The list shows today's progress clearly, with a ring per habit.
- Dark mode is complete and well contrasted.
- Streaks give a clear reason to come back.

## Not covered

Android, widgets and the Watch app, onboarding beyond the permission prompt, and accessibility beyond what screenshots show. Next step: time 5 users logging three habits one-handed, before and after the changes.
