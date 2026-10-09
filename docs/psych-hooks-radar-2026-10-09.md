# Behavioral Hooks Radar — 2026-10-09

Scheduled run with nobody at the keyboard. Report only. No app code was changed.

**Result: 0 gaps. All six hooks are wired.**

## Repo state

`src/` has not changed since the 2026-09-14 evening pass. `git log --since=2026-09-14 -- src/` returns zero commits; HEAD is `e7a2e26` (a docs commit from 2026-09-14). The code audited here is byte-identical to the state the last pass verified, so this is a confirmation pass, not a new audit result.

One uncommitted change exists in `src/`: `src/app/personality/[mbti]-enneagram-[type]/page.tsx` is deleted in the working tree. That is the multi-param dynamic SEO route known to break prerender (the canonical fix is a single `[slug]` parsed inside). It is an SEO route with no retention mechanic, so it carries no hook impact either way. It is still uncommitted and should be either committed or restored.

## Hook anchors — all verified present this pass

| Hook | Status | Anchor verified today |
|---|---|---|
| 1. Loss aversion | WIRED | `StreakCard.tsx:38` (`atRisk` gate), `:92` ("at risk tonight" label), `:84/91` (red flame + label color), `Navigation.tsx:469` (`useStreakWarning` on every screen), `HubView.tsx:422/429` (`StreakSaver` modal) |
| 2. Variable reward | WIRED | `variable-rewards.ts:47` (`rollLuckyDrop`), `:79` (`isBonusDayToday`), `:90` (`isGoldenQuestion`), `QuizFullscreen.tsx:308` (`rollTokenDrop`), `TokenDropOverlay` reveal |
| 3. Identity reinforcement | WIRED | `daily/page.tsx:1054` (type-matched community voice, rotated by day of year), `ReminderPrompt.tsx:70` (`buildPersonalizedNotification` on the type) |
| 4. Progress illusion | WIRED | `HubView.tsx:1855` (`ProgressHeatmap`, goalXP 50), `:260` (daily completion percentage), `:171-173` (xpProgress / xpLabel / xpToNext), `:350` (token counter) |
| 5. Social proof | WIRED (thin) | `page.tsx:287` — "Thousands of people mapping their psyche" (static copy) |
| 6. Endowed progress | WIRED | `onboarding/page.tsx:239` (mastery floor of 4%, never zero), `:250/504` ("Achievement Unlocked" card 1.5s after type reveal) |

The three-layer loss-aversion stack is intact and in the right order: passive `StreakCard` at-risk state (evening-only, suppressed once the goal is met) → 8pm Capacitor push armed from any screen via `useStreakWarning` → `StreakSaver` modal. The evening-only gate on the visual state is deliberate and worth preserving: an all-day warning trains users to ignore the one evening it needs to land.

## Open follow-ups (carried over, unchanged)

- `DashboardScreen` (`src/app/page.tsx:654`) is still defined and never rendered. Its streak hero has no at-risk state. Founder decision: delete it, or wire the at-risk state if it will ever ship. Dead code with a weaker hook than the live path is a small diligence smell.
- Social proof is still a static string. Only replace it with a live count once PostHog aggregates can back the number. A fabricated count is a diligence liability, not a hook.
- `ReminderPrompt` logs `scheduled` on `reminder_set_from_hub`. Once events accumulate, compare D7 retention for `scheduled: true` vs `scheduled: false`. That comparison is the cheapest available evidence that the reminder mechanic works.
- Still pending founder sign-off from an earlier pass: the `week_2_retained` and `share_card_*_post_result` cohorts.

## Actions taken

None. Zero gaps found, so nothing was implemented and no `AskUserQuestion` was raised.
