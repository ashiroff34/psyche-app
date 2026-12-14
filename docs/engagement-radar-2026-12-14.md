# Engagement Radar — 2026-12-14

Nothing has changed since 2026-12-08. The last `src/` commit is still `effec33` (2026-10-09). The uncommitted `src/` diff is the same 8 files (+289/−725).

| # | Area | Status | Evidence |
|---|---|---|---|
| 1 | Streak mechanic | 🟡 PARTIAL | `<StreakCard>` renders in `src/components/daily/HubView.tsx:908`. `src/lib/streak.ts` (`user_streaks`) still has 0 importers, so streaks are stored in localStorage only |
| 2 | Daily content | 🟢 WORKING | `src/app/daily/page.tsx` uses a date-seeded rotation (`getDateKey()` with `Intl.DateTimeFormat("en-CA")`) |
| 3 | Push notifications | 🟡 PARTIAL | `@capacitor/push-notifications` is in `package.json` but has 0 imports in `src/`. Only local notifications are wired (`src/lib/capacitor-notifications.ts`) |
| 4 | Paywall triggers | 🟡 PARTIAL | 12+ gates route to `/pricing?from=…`. `src/app/api/webhook/route.ts:77` still has `TODO: Revoke Pro access`, and `:84` still has a TODO for reactivations |
| 5 | Onboarding | 🟢 WORKING | First open → assessment → reveal → `/daily` |
| 6 | PostHog events | 🔴 effectively MISSING | `.env.local:31` `NEXT_PUBLIC_POSTHOG_KEY` is empty. `assessmentComplete()` has 0 call sites |
| 7 | CTA coverage | 🟡 PARTIAL | 0 literal `/assessments` links in `src/app/page.tsx`, `src/app/daily/page.tsx` or `HubView.tsx` |
| 8 | Lesson completion | 🟡 PARTIAL | localStorage only (`src/hooks/useLessonProgress.ts`) |

Totals: 0 strict 🔴 (item 6 is effectively 🔴), 6 🟡 and 2 🟢. There are fewer than 2 strict 🔴 items, so the founder question was skipped. The run was also unattended.

## Highest-leverage actions (these need the founder)

1. Set `NEXT_PUBLIC_POSTHOG_KEY` locally and in Vercel production. Until then, no DAU/MAU or D30 data exists for diligence.
2. Wire the `analytics.assessmentComplete()` call sites and commit the pending 8-file `src/` diff. It has been uncommitted for more than 2 months.
3. Fix the Stripe `subscription.deleted` revoke handler (`src/app/api/webhook/route.ts:77`).

## Recheck — 2026-12-14 (second run)

No change. Last `src/` commit is still `effec33` (2026-10-09), and the uncommitted diff is still 8 files (+289/−725). `NEXT_PUBLIC_POSTHOG_KEY` is still empty, `assessmentComplete()` still has 0 call sites, and `src/app/api/webhook/route.ts:77` still has the revoke TODO. Classification is unchanged: 0 strict 🔴, 6 🟡, 2 🟢. The founder question was skipped again.
