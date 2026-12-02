# Engagement Radar: 2026-12-02

Scheduled sweep of retention hooks. Compared against `docs/engagement-radar-2026-12-01.md`.

**Headline:** no change. The last `src/` commit is still `effec33` (2026-10-09). The uncommitted working-tree diff (analytics.ts, date-utils.ts, onboarding, pricing, store/success, verify-purchase; 8 files) is still not committed.

## Verdict table

| # | Item | Status | Change vs 12-01 |
|---|---|---|---|
| 1 | Streak mechanic | 🟡 PARTIAL: `StreakCard` renders in `HubView`; streaks are localStorage only; `@/lib/streak` (`user_streaks`) has 0 importers | same |
| 2 | Daily content | 🟢 WORKING: seeded `getDayOfYear()` rotation at `src/app/daily/page.tsx:79` | same |
| 3 | Push notifications | 🟡 PARTIAL: local notifications only; `@capacitor/push-notifications` has 0 imports in src | same |
| 4 | Paywall triggers | 🟡 PARTIAL: gates route to `/pricing?from=`; `api/webhook/route.ts:77` still has `TODO: Revoke Pro access` | same |
| 5 | Onboarding | 🟢 WORKING: first open → embedded assessment → type reveal → `/daily` | same |
| 6 | PostHog events | 🔴 effectively MISSING: `NEXT_PUBLIC_POSTHOG_KEY` is empty in `.env.local`; `analytics.assessmentComplete()` still has 0 call sites; no `paywall_triggered`/inline-gate view event | same |
| 7 | CTA coverage | 🟡 PARTIAL: home reaches `/enneagram/assess` and `/cognitive/assess`; daily hub has 0 assessment CTAs (only a code comment at `HubView.tsx:450`) | same |
| 8 | Lesson completion state | 🟡 PARTIAL: localStorage only, no server copy | same |

0 strict 🔴 items (no code at all), so the "ask which gap to fix" step did not run (and no one is present to answer on a scheduled run).

## Highest-leverage actions (unchanged, founder-gated)

1. Set `NEXT_PUBLIC_POSTHOG_KEY` in `.env.local` and Vercel production.
2. Review and commit the pending analytics diff.
3. Fix the Stripe `subscription.deleted` handler so cancellations remove Pro access.
