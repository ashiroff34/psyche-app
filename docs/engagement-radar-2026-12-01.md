# Engagement Radar: 2026-12-01

Scheduled sweep of retention hooks. Compared against `docs/engagement-radar-2026-11-30.md`.

**Headline:** no change. The last `src/` commit is still `effec33` (2026-10-09). The uncommitted working-tree diff (analytics.ts calendar-day `days_since_last_open` and `is_trial` flag, onboarding, pricing, store/success, verify-purchase, date-utils) is the same one noted on 11-30. It is still not committed.

## Verdict table

| # | Item | Status | Change vs 11-30 |
|---|---|---|---|
| 1 | Streak mechanic | 🟡 PARTIAL: `StreakCard` renders in `HubView`, but streaks live only in localStorage; `src/lib/streak.ts` (`user_streaks`) has 0 importers | same |
| 2 | Daily content | 🟢 WORKING: `getDayOfYear()` rotation at `src/app/daily/page.tsx:79`, `en-CA` date key | same |
| 3 | Push notifications | 🟡 PARTIAL: local notifications are wired; `@capacitor/push-notifications` has 0 imports in src; `NEXT_PUBLIC_ONESIGNAL_APP_ID` is empty | same |
| 4 | Paywall triggers | 🟡 PARTIAL: gates route to `/pricing?from=` (for example `enneagram/results/page.tsx:1396`, `assessments/cognitive-type/page.tsx:59`); `api/webhook/route.ts:77` still has `TODO: Revoke Pro access` | same |
| 5 | Onboarding | 🟢 WORKING: first open leads to the embedded assessment, then the type reveal, then `/daily` | same |
| 6 | PostHog events | 🔴 effectively MISSING: `NEXT_PUBLIC_POSTHOG_KEY` is empty in `.env.local`, so every capture does nothing | same |
| 7 | CTA coverage | 🟡 PARTIAL: the daily hub still has 0 assessment CTAs | same |
| 8 | Lesson completion state | 🟡 PARTIAL: saved in localStorage only, with no server copy | same |

There are 0 strict 🔴 items (where no code exists at all), so the "ask which gap to fix" step did not run.

## Highest-leverage actions (unchanged, founder-gated)

1. Set `NEXT_PUBLIC_POSTHOG_KEY` in `.env.local` and in Vercel production. Until this is done, no retention metric exists for diligence.
2. Review and commit the pending analytics diff. Without it, the next-day return rate is miscounted and trials are counted as revenue.
3. Fix the Stripe `subscription.deleted` handler so cancellations remove Pro access.

## Recheck (second 2026-12-01 run)

All 8 verdicts are unchanged. The last `src/` commit is still `effec33` (2026-10-09), `NEXT_PUBLIC_POSTHOG_KEY` is still empty, and `src/lib/streak.ts` still has 0 importers.

New detail on item 6 (event coverage, separate from the missing key):
- `analytics.assessmentComplete()` has **0 call sites**. The only `assessment_complete` event fires from `src/app/assessments/ieq9-integrative/page.tsx`. The main enneagram and cognitive result flows never emit it, so assessment-to-paid funnels can't be built even after the key is set.
- `paywallView()` fires only on `/pricing`. Inline gates (`CognitivePremiumGate`, `PostLessonUpgradeBanner`, `PostAssessmentUpsell`) don't emit a view, so trigger-level conversion can't be measured.
- `lessonComplete()` (LessonPageClient), `streakMilestone()` (useGameState) and `onboardingCompleted()` are wired.

There are still 0 strict 🔴 items, so the "ask which gap to fix" step did not run.

## Recheck (third 2026-12-01 run)

All 8 verdicts are unchanged. Spot checks: `NEXT_PUBLIC_POSTHOG_KEY` is still empty, `@/lib/streak` still has 0 importers, `api/webhook/route.ts:77` still has the revoke TODO, and the analytics diff (+30/-7) is still uncommitted.

New detail on item 7 (CTA coverage): the home page does reach assessments, through `/enneagram/assess` (`src/app/page.tsx:556`) and `/cognitive/assess` (`:492`, `:564`), not a literal `/assessments` link. The gap is the daily hub (`HubView.tsx`), which has no retake or second-framework CTA. Profile only has copy that says to take the assessment (`profile/page.tsx:123`, `:1791`).

There are still 0 strict 🔴 items, so the "ask which gap to fix" step did not run.
