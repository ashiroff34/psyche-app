# Engagement Radar — 2026-12-07

No change since 2026-12-06. The last `src/` commit is still `effec33` (2026-10-09). The uncommitted `src/` diff is the same 8 files (+289/−725).

| # | Area | Status | Evidence |
|---|---|---|---|
| 1 | Streak mechanic | 🟡 PARTIAL | `<StreakCard>` renders at `src/components/daily/HubView.tsx:908`. `src/lib/streak.ts` (`user_streaks`) has 0 importers, so streaks live in localStorage only |
| 2 | Daily content | 🟢 WORKING | `src/app/daily/page.tsx` uses a date-seeded shuffle (`seededRandom`, line 56) |
| 3 | Push notifications | 🟡 PARTIAL | `@capacitor/push-notifications` is in package.json but has 0 imports in `src/`. Only local notifications are wired (`src/lib/capacitor-notifications.ts`) |
| 4 | Paywall triggers | 🟡 PARTIAL | Gates route to `/pricing`, and `paywall_view` is defined. `src/app/api/webhook/route.ts:77` still has `TODO: Revoke Pro access` |
| 5 | Onboarding | 🟢 WORKING | `src/app/onboarding/page.tsx`: first open → assessment → reveal → `/daily` |
| 6 | PostHog events | 🔴 effectively MISSING | `.env.local:31` `NEXT_PUBLIC_POSTHOG_KEY` is empty, so nothing ships. `analytics.ts` defines `assessment_complete`, `lesson_complete`, `streak_milestone` and `paywall_view`, but `assessmentComplete()` has 0 call sites. The exact names `assessment_completed` and `paywall_triggered` have 0 matches |
| 7 | CTA coverage | 🟡 PARTIAL | Home and profile link to the assessments. `src/app/daily/page.tsx` and `HubView.tsx` have 0 links to `/assessments` |
| 8 | Lesson completion | 🟡 PARTIAL | Stored in localStorage only (`src/hooks/useLessonProgress.ts`); no Supabase persistence |

Totals: 0 strict 🔴 (item 6 is effectively 🔴), 6 🟡, 2 🟢. Fewer than 2 strict 🔴 items, so the founder question was skipped.

## Highest-leverage actions (these need the founder)

1. Set `NEXT_PUBLIC_POSTHOG_KEY` locally and in Vercel production.
2. Wire the `analytics.assessmentComplete()` call sites and commit the pending 8-file `src/` diff.
3. Fix the Stripe `subscription.deleted` revoke handler (`webhook/route.ts:77`).
