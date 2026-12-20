# Behavioral Hooks Radar — 2026-11-30

Scheduled run with no one at the keyboard. This is a report only. No app code was changed.

**Result: 0 gaps. All six hooks are still wired.**

## Repo state

No commits have touched `src/` since the 2026-11-29 pass. The last one is still `effec33`. The same eight uncommitted `src/` changes are in the working tree (founder work in progress), and this run left them alone.

## Hook anchors (re-verified against the working tree today)

| Hook | Status | Anchor |
|---|---|---|
| 1. Loss aversion | WIRED | `src/components/streak/StreakCard.tsx:38` (`atRisk` after 6pm), `Navigation.tsx:469` (`useStreakWarning`), `HubView.tsx:422/429` (`StreakSaver` modal) |
| 2. Variable reward | WIRED | `src/lib/variable-rewards.ts`, `LuckyDropToast.tsx`, `TokenDropOverlay.tsx`, `QuizFullscreen.tsx`, `daily/page.tsx` (golden question) |
| 3. Identity reinforcement | WIRED | `buildPersonalizedNotification` in `ReminderPrompt.tsx:70`, `settings/page.tsx:459/482`, `onboarding/page.tsx:1184` |
| 4. Progress illusion | WIRED | `ProgressHeatmap` in `HubView`, XP progress, daily completion percentage, token counter |
| 5. Social proof | WIRED (thin) | `src/app/page.tsx:287` shows "Thousands of people mapping their psyche" (static copy) |
| 6. Endowed progress | WIRED | `onboarding/page.tsx:250/402` ("Achievement Unlocked" card after the type reveal) |

## New confirmed finding (analytics, not a hook gap)

Yesterday's open question is now answered: the uncommitted onboarding share card fires no share event. `src/app/onboarding/page.tsx:395` renders `TypeIdentityCard`, and `src/components/TypeIdentityCard.tsx` contains no `share_card` event and no `track(` call. If it ships as is, onboarding shares will not reach the `share_card_*_post_result` viral-coefficient cohort. **Fix before shipping:** fire `share_card_onboarding_post_result` from the card's share handler (or pass in an `onShare` callback that does). This change touches the founder's uncommitted file, so it is left for her to make.

Checked and cleared: `useStreakWarning` is called from both `StreakCard.tsx:43` and `Navigation.tsx:469`. That is safe, because the scheduler limits the warning to once per calendar day (`src/hooks/useStreakWarning.ts:18-19`).

## Open follow-ups (carried over)

- `DashboardScreen` in `src/app/page.tsx` (calls `useStreakWarning` at `:690`) is still never rendered. Decide whether to delete it or ship it.
- Social proof is still static copy. Swap in a live count only once PostHog aggregates can back it. A fabricated number would be a diligence liability.
- Compare D7 retention for `reminder_set_from_hub` with `scheduled: true` against `scheduled: false`.
- The `week_2_retained` and `share_card_*_post_result` cohorts still need founder sign-off.

## Actions taken

None. No hook gaps were found, so nothing was implemented and no question was raised.

## Recheck — later run, same day

No `src/` commits since `8f7d770`; the same eight uncommitted `src/` changes remain untouched. All six anchors re-grepped and present (`StreakCard.tsx:38`, `useStreakWarning` in 7 files, `variable-rewards.ts`, `buildPersonalizedNotification` at `settings/page.tsx:459`, `ProgressHeatmap` in `HubView.tsx:113`, `page.tsx:287`, `onboarding/page.tsx:250/402`). `TypeIdentityCard.tsx` still has no `track(`/`share_card` call, so the onboarding share analytics gap stands. Result unchanged: 0 hook gaps, no code changed.

## Recheck — third run, same day

No `src/` commits since `effec33` (last `src/` commit is dated 2026-10-09). The same eight uncommitted `src/` changes are still in the tree and were not touched. All six anchors were grepped again and are present: `StreakCard.tsx:38` (`atRisk`), `useStreakWarning` called at `StreakCard.tsx:43`, `Navigation.tsx:469` and `app/page.tsx:690` (the unrendered `DashboardScreen`), `StreakSaver` in `HubView.tsx:422/429`, `variable-rewards.ts`, `buildPersonalizedNotification` at `settings/page.tsx:454`, `ProgressHeatmap` at `HubView.tsx:113`, `page.tsx:287`, and `onboarding/page.tsx:250/402`. Correction to the earlier recheck: "7 files" counted lines, not files. There are 3 call sites plus the hook. `TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-01

No `src/` commits since `effec33` (2026-10-09). The same eight uncommitted `src/` changes remain and were not touched. All six anchors re-grepped and present: `StreakCard.tsx:38` (`atRisk`), `useStreakWarning` in 3 call-site files plus the hook, `StreakSaver` in `HubView.tsx`, `variable-rewards.ts`, `buildPersonalizedNotification` at `settings/page.tsx:454`, `ProgressHeatmap` at `HubView.tsx:113`, `page.tsx:287`, `onboarding/page.tsx:250/402`. `TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-01, second run

No `src/` commits since `effec33` (2026-10-09). The same eight uncommitted `src/` changes remain and were not touched. All six anchors re-grepped and present (`atRisk` in `StreakCard.tsx`, `useStreakWarning` in 4 files, `StreakSaver` in 2, `variable-rewards.ts`, `buildPersonalizedNotification` in 4, `ProgressHeatmap` in 2, home page social proof copy, onboarding "Achievement Unlocked"). `TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-01, third run

No `src/` commits since `effec33` (2026-10-09). The same eight uncommitted `src/` changes remain and were not touched. All six anchors re-grepped and present (`atRisk` in `StreakCard.tsx`, `useStreakWarning` in 4 files, `StreakSaver` in `StreakSaver.tsx`, `HubView.tsx` and `capacitor-notifications.ts`, `variable-rewards.ts`, `buildPersonalizedNotification` in 4 files, `ProgressHeatmap` in 2, home page social proof copy, onboarding "Achievement Unlocked"). `TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-03

No `src/` commits since `effec33` (2026-10-09). The same eight uncommitted `src/` changes remain and were not touched. All six anchors re-grepped and present (`atRisk` at `StreakCard.tsx:38`, `useStreakWarning` in 4 files, `StreakSaver` in `StreakSaver.tsx`, `HubView.tsx` and `capacitor-notifications.ts`, `variable-rewards.ts`, `buildPersonalizedNotification` in 4 files, `ProgressHeatmap` in 2, home page social proof copy at `page.tsx:287`, onboarding "Achievement Unlocked" at `:250/402`). `TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-04

No `src/` commits since `effec33` (2026-10-09). The same eight uncommitted `src/` changes remain and were not touched. All six anchors re-grepped and present (`atRisk` in `src/components/streak/StreakCard.tsx`, `useStreakWarning` in 4 files, `StreakSaver` in 3, `variable-rewards.ts`, `buildPersonalizedNotification` in 4 files, `ProgressHeatmap` in 2, home page social proof copy at `page.tsx:287`, onboarding "Achievement Unlocked" at `:250/402/425`). Path note: earlier entries wrote `StreakCard.tsx`; the file lives under `src/components/streak/`. `TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-04, second run

No `src/` commits since `effec33` (2026-10-09). The same eight uncommitted `src/` changes remain and were not touched. All six anchors re-grepped and present (`atRisk` in 2 files, `useStreakWarning` in 4, `StreakSaver` in 3, `variable-rewards.ts`, `buildPersonalizedNotification` in 4, `ProgressHeatmap` in 2, home page social proof copy at `page.tsx:287`, onboarding "Achievement Unlocked" at `:250/402/425`). `TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-05

No `src/` commits since `effec33` (2026-10-09). The same eight uncommitted `src/` changes remain and were not touched. All six anchors re-grepped and present (`atRisk` in 2 files, `useStreakWarning` in 4, `StreakSaver` in 3, `variable-rewards.ts`, `buildPersonalizedNotification` in 4, `ProgressHeatmap` in 2, home page social proof copy, onboarding "Achievement Unlocked"). `TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-05, second run

No `src/` commits since `effec33` (2026-10-09). Uncommitted `src/` changes left untouched. All six anchors present (`StreakCard.tsx:38` `atRisk`, `StreakSaver` in 3 files, `variable-rewards.ts`, identity copy in daily/profile/HubView, progress components, `page.tsx:287` social proof, `onboarding/page.tsx:250/402/425` endowed progress). `TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-06

No `src/` commits since `effec33` (2026-10-09). The same eight uncommitted `src/` changes remain and were not touched. All six anchors re-grepped and present (`atRisk` in 2 files, `useStreakWarning` in 4, `StreakSaver` in 3, `variable-rewards.ts`, `buildPersonalizedNotification` in 4, `ProgressHeatmap` in 2, home page social proof copy at `page.tsx:287`, onboarding "Achievement Unlocked" at `:250/402/425`). `TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-06, second run

No `src/` commits since `effec33` (2026-10-09). The same eight uncommitted `src/` changes remain and were not touched. All six anchors re-grepped and present (`atRisk` in 2 files, `useStreakWarning` in 4, `StreakSaver` in 3, `variable-rewards.ts`, `buildPersonalizedNotification` in 4, `ProgressHeatmap` in 2, home page social proof copy at `page.tsx:287`, onboarding "Achievement Unlocked" at `:250/402/425`). `TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-07

No `src/` commits since `effec33` (2026-10-09). The same uncommitted `src/` changes remain and were not touched. All six anchors re-grepped and present (`atRisk` at `src/components/streak/StreakCard.tsx:38`, `StreakSaver` in 3 files, `variable-rewards.ts`, `buildPersonalizedNotification` in 4 files, `ProgressHeatmap` in 2, home page social proof copy at `page.tsx:287`, onboarding "Achievement Unlocked" 3 hits). `TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-08

No `src/` commits since `effec33` (2026-10-09). The uncommitted `src/` changes were left alone. I searched for all six anchors again and found each one: `atRisk` in `StreakCard.tsx` and `daily/page.tsx`, `useStreakWarning` in 4 files, `StreakSaver` in 3, `variable-rewards.ts`, `buildPersonalizedNotification` in 4, `ProgressHeatmap` in 2, the home page social proof copy at `page.tsx:287`, and 3 onboarding "Achievement Unlocked" hits. `TypeIdentityCard.tsx` still has 0 `track(` or `share_card` calls, so the onboarding share analytics gap is still open. No change: 0 hook gaps, and no code was changed.

## Recheck — 2026-12-08, second run

No `src/` commits since `effec33` (2026-10-09). The 8 uncommitted `src/` changes were left alone. All six anchors present (`atRisk` in 2 files, `useStreakWarning` in 4, `StreakSaver` in 3, `variable-rewards.ts`, `buildPersonalizedNotification` in 4, `ProgressHeatmap` in 2, home page social proof copy at `page.tsx:287`, onboarding "Achievement Unlocked"). `TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-14

No `src/` commits since `effec33` (2026-10-09). The 8 uncommitted `src/` changes were left alone. All six anchors present: `atRisk` in 2 files, `useStreakWarning` in 4, `StreakSaver` in 3, `variable-rewards.ts`, `buildPersonalizedNotification` in 4, `ProgressHeatmap` in 2, home page social proof copy at `page.tsx:287`, onboarding "Achievement Unlocked" (3 hits). `TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-14, second run

No `src/` commits since `effec33` (2026-10-09), so nothing has changed since the 15:11 run. The 8 uncommitted `src/` changes were left alone. All six anchors are still present, with the same counts as the earlier run. `TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-15

No `src/` commits since `effec33` (2026-10-09). The 8 uncommitted `src/` changes were left alone. All six anchors are still present with the same counts: `atRisk` in 2 files, `useStreakWarning` in 4, `StreakSaver` in 3, `variable-rewards.ts`, `buildPersonalizedNotification` in 4, `ProgressHeatmap` in 2, home page social proof copy at `page.tsx:287`, onboarding "Achievement Unlocked" (3 hits). `TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-15, second run

No `src/` commits since `effec33` (2026-10-09). The 8 uncommitted `src/` changes were left alone. All six anchors are still present with the same counts: `atRisk` in 2 files, `useStreakWarning` in 4, `StreakSaver` in 3, `variable-rewards.ts`, `buildPersonalizedNotification` in 4, `ProgressHeatmap` in 2, onboarding "Achievement Unlocked" (3 hits). `src/components/TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-16

No `src/` commits since `effec33` (2026-10-09). The 8 uncommitted `src/` changes were left alone. All six anchors are still present with the same counts: `atRisk` in 2 files, `useStreakWarning` in 4, `StreakSaver` in 3, `variable-rewards.ts`, `buildPersonalizedNotification` in 4, `ProgressHeatmap` in 2, home page social proof copy at `page.tsx:287`, onboarding "Achievement Unlocked" (1 file). `src/components/TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-16, second run

No `src/` commits since `effec33` (2026-10-09), so nothing has changed since the 06:14 run. The 8 uncommitted `src/` changes were left alone. All six anchors are still present with the same counts: `atRisk` in 2 files, `useStreakWarning` in 4, `StreakSaver` in 3, `variable-rewards.ts`, `buildPersonalizedNotification` in 4, `ProgressHeatmap` in 2, onboarding "Achievement Unlocked" (1 file). `src/components/TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.

## Recheck — 2026-12-20

No `src/` commits since `effec33` (2026-10-09). The 8 uncommitted `src/` changes were left alone. All six anchors are still present with the same counts: `atRisk` in 2 files, `useStreakWarning` in 4, `StreakSaver` in 3, `variable-rewards.ts`, `buildPersonalizedNotification` in 4, `ProgressHeatmap` in 2, home page social proof copy at `page.tsx:287`, onboarding "Achievement Unlocked" (1 file). `src/components/TypeIdentityCard.tsx` still has 0 `track(`/`share_card` calls, so the onboarding share analytics gap is still open. Result unchanged: 0 hook gaps, no code changed.
