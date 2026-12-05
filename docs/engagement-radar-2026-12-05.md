# Engagement Radar — 2026-12-05

The last `src/` commit is still `effec33` (2026-10-09). The 8 uncommitted `src/` files are unchanged (+289/−725). Every verdict from 2026-12-04 was rechecked today and still holds.

| # | Area | Status | Evidence |
|---|---|---|---|
| 1 | Streak mechanic | 🟡 PARTIAL | `<StreakCard>` renders at `src/components/daily/HubView.tsx:908`. Streaks are stored in localStorage only, and `src/lib/streak.ts` (`user_streaks`) has 0 importers |
| 2 | Daily content | 🟢 WORKING | Seeded daily rotation in `src/app/daily/page.tsx` |
| 3 | Push notifications | 🟡 PARTIAL | `@capacitor/push-notifications` is in `package.json:30` but has 0 imports in `src/`. Only local notifications are wired (`src/lib/capacitor-notifications.ts`) |
| 4 | Paywall triggers | 🟡 PARTIAL | Gates route to `/pricing`, and `paywall_view` is defined. `src/app/api/webhook/route.ts:77` still has `TODO: Revoke Pro access` |
| 5 | Onboarding | 🟢 WORKING | `src/app/onboarding/page.tsx`: first open → assessment → reveal → `/daily` |
| 6 | PostHog events | 🔴 effectively MISSING | `.env.local:31` `NEXT_PUBLIC_POSTHOG_KEY` is empty. `analytics.assessmentComplete()` has 0 call sites. `assessment_completed` and `paywall_triggered` have 0 matches; `lesson_completed` appears in 1 file and `streak_milestone` in 5 |
| 7 | CTA coverage | 🟡 PARTIAL | Home has 3 assessment links and profile has 4 (`/enneagram/assess`, `/cognitive/assess`). The daily page and HubView have 0 |
| 8 | Lesson completion | 🟡 PARTIAL | Progress is stored in localStorage only (`useLessonProgress`), so it is lost on reinstall or a new device |

There are 0 strict 🔴 items (areas with no code at all), so the "ask which gap to fix" step did not run.

## Highest-leverage actions (these need the founder)

1. Set `NEXT_PUBLIC_POSTHOG_KEY` locally and in Vercel production. Until then, no DAU/MAU or D30 data exists for diligence.
2. Wire the `analytics.assessmentComplete()` call sites and commit the pending 8-file `src/` diff.
3. Fix the Stripe `subscription.deleted` handler (`webhook/route.ts:77`) so that canceling actually removes Pro access.
