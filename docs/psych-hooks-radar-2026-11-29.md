# Behavioral Hooks Radar — 2026-11-29

Scheduled run with no one at the keyboard. This is a report only. No app code was changed.

**Result: 0 gaps. All six hooks are still wired.**

## Repo state

Since the 2026-10-09 pass, one commit has touched `src/`: `effec33` (type-aware Pro pitch on the cognitive premium gate). It affects paywall copy only and has no effect on any retention hook.

Eight uncommitted `src/` changes sit in the working tree. These are founder work in progress, and this run left them alone:
- `src/app/onboarding/page.tsx`: about 200 lines reworked. The type reveal gains an embedded `TypeIdentityCard` share moment, and the "Achievement Unlocked" endowed-progress card is kept and repositioned. The endowed-progress hook survives the change.
- `src/app/pricing/page.tsx`, `src/app/store/success/page.tsx`, `src/data/pro-pricing.ts`, `src/app/api/verify-purchase/route.ts`, `src/lib/analytics.ts`, `src/lib/date-utils.ts`: none of these contain hook mechanics.
- `src/app/personality/[mbti]-enneagram-[type]/page.tsx` has been deleted. It is still uncommitted (carried over from 2026-10-09).

## Hook anchors (verified against the working tree today)

| Hook | Status | Anchor |
|---|---|---|
| 1. Loss aversion | WIRED | `StreakCard.tsx:38` (`atRisk`, evening only), `:92` ("at risk tonight"), `Navigation.tsx:469` (`useStreakWarning` on every screen), `HubView.tsx:422/429` (`StreakSaver` modal) |
| 2. Variable reward | WIRED | `LuckyDropToast.tsx:35-37` (`rollLuckyDrop`, doubled on `isBonusDayToday`), `daily/page.tsx:1122` (`isGoldenQuestion`), `QuizFullscreen.tsx:308` (`rollTokenDrop`) |
| 3. Identity reinforcement | WIRED | `ReminderPrompt.tsx:70`, `settings/page.tsx:459/482`, `onboarding/page.tsx:1184` (`buildPersonalizedNotification` on the user's type) |
| 4. Progress illusion | WIRED | `ProgressHeatmap` in HubView, XP progress, daily completion percentage, token counter |
| 5. Social proof | WIRED (thin) | `page.tsx:287` shows "Thousands of people mapping their psyche" (static copy) |
| 6. Endowed progress | WIRED | `onboarding/page.tsx:250/402` ("Achievement Unlocked" card after type reveal) |

## Open follow-ups (carried over)

- `DashboardScreen` in `src/app/page.tsx` is still defined. It calls `useStreakWarning` at `:690`, but the previous pass found that it is never rendered. The founder needs to decide whether to delete it or ship it.
- Social proof is still static copy. Swap in a live count only once PostHog aggregates can back it. Showing a fabricated number would be a diligence liability.
- Compare D7 retention for `reminder_set_from_hub` with `scheduled: true` against `scheduled: false` once enough events exist.
- The `week_2_retained` and `share_card_*_post_result` cohorts still need founder sign-off.
- The uncommitted onboarding share card is a new peak-moment surface. Before it ships, confirm it fires a `share_card_*_post_result` event so it feeds the viral-coefficient cohort above.

## Actions taken

None. No gaps were found, so nothing was implemented and no question was raised.
