# Engagement Radar — 2026-12-15

Nothing has changed since 2026-12-14. The last `src/` commit is still `effec33` (2026-10-09), and the uncommitted `src/` diff is still 8 files (+289/−725).

| # | Area | Status | Evidence |
|---|---|---|---|
| 1 | Streak mechanic | 🟡 PARTIAL | `<StreakCard>` renders at `src/components/daily/HubView.tsx:908` and `<StreakSaver>` at `:1954`. `src/lib/streak.ts` (`user_streaks`) has 0 importers, so streaks live in localStorage only |
| 2 | Daily content | 🟢 WORKING | `src/app/daily/page.tsx:79-86` rotates content by day of year, keyed with `Intl.DateTimeFormat("en-CA")` |
| 3 | Push notifications | 🟡 PARTIAL | `@capacitor/push-notifications` is in `package.json` but is never registered in `src/`. Only local notifications are wired (`src/lib/capacitor-notifications.ts`) |
| 4 | Paywall triggers | 🟡 PARTIAL | Gates route to `/pricing` and `Analytics.paywallView` fires at `src/app/pricing/page.tsx:239`. `src/app/api/webhook/route.ts:77` still has the revoke TODO (also `:84` and `:91`) |
| 5 | Onboarding | 🟢 WORKING | First open → assessment → reveal → `/daily` |
| 6 | PostHog events | 🔴 effectively MISSING | `.env.local:31` `NEXT_PUBLIC_POSTHOG_KEY` is empty. `assessmentComplete()` has 0 call sites. `lessonComplete` is wired (`LessonPageClient.tsx:92`). `streak_milestone` is referenced in 5 files |
| 7 | CTA coverage | 🟡 PARTIAL | 0 literal `/assessments` links in home, daily, profile or HubView |
| 8 | Lesson completion | 🟡 PARTIAL | localStorage only (`src/hooks/useLessonProgress.ts`) |

Totals: 0 strict 🔴 (item 6 is effectively 🔴), 6 🟡, 2 🟢. There are fewer than 2 strict 🔴 items, and the run was unattended, so the founder question was skipped.

## Highest-leverage actions (these need the founder)

1. Set `NEXT_PUBLIC_POSTHOG_KEY` locally and in Vercel production. Until it is set, no DAU/MAU or D30 data is being collected.
2. Call `Analytics.assessmentComplete()` when an assessment finishes, and commit the pending 8-file `src/` diff. That diff has been uncommitted for more than 2 months.
3. Fill in the Stripe `subscription.deleted` revoke handler (`src/app/api/webhook/route.ts:77`).
