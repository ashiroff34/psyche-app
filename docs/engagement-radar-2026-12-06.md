# Engagement Radar — 2026-12-06

No change since 2026-12-05. The last `src/` commit is still `effec33` (2026-10-09). The uncommitted `src/` diff is the same 8 files (+289/−725).

| # | Area | Status | Evidence |
|---|---|---|---|
| 1 | Streak mechanic | 🟡 PARTIAL | `<StreakCard>` renders at `src/components/daily/HubView.tsx:908`. Streaks are stored in localStorage only, and `src/lib/streak.ts` (`user_streaks`) has 0 importers |
| 2 | Daily content | 🟢 WORKING | `src/app/daily/page.tsx` has a seeded daily rotation |
| 3 | Push notifications | 🟡 PARTIAL | `@capacitor/push-notifications` has 0 imports in `src/`. Only local notifications are wired |
| 4 | Paywall triggers | 🟡 PARTIAL | Gates route to `/pricing`. `src/app/api/webhook/route.ts:77` still has `TODO: Revoke Pro access` |
| 5 | Onboarding | 🟢 WORKING | `src/app/onboarding/page.tsx`: first open → assessment → reveal → `/daily` |
| 6 | PostHog events | 🔴 effectively MISSING | `.env.local:31` `NEXT_PUBLIC_POSTHOG_KEY` is empty. `analytics.assessmentComplete()` has 0 call sites. `assessment_completed` and `paywall_triggered` have 0 matches; `lesson_completed` appears in 1 file and `streak_milestone` in 5 |
| 7 | CTA coverage | 🟡 PARTIAL | Home and profile link to the assessments. The daily page and HubView have 0 links (HubView's 2 "assess" matches are comments) |
| 8 | Lesson completion | 🟡 PARTIAL | Progress is stored in localStorage only (`useLessonProgress`); there is no Supabase persistence |

Totals: 0 strict 🔴 items, so the "ask which gap to fix" step was skipped. 6 🟡, 2 🟢 (item 6 is effectively 🔴).

## Highest-leverage actions (these need the founder)

1. Set `NEXT_PUBLIC_POSTHOG_KEY` locally and in Vercel production.
2. Wire the `analytics.assessmentComplete()` call sites and commit the pending 8-file `src/` diff.
3. Fix the Stripe `subscription.deleted` revoke handler (`webhook/route.ts:77`).

## Recheck (later run, 2026-12-06)

Nothing changed. All 8 items were checked again. The last `src/` commit is still `effec33` (2026-10-09), and the uncommitted diff is the same 8 files (+289/−725). `NEXT_PUBLIC_POSTHOG_KEY` is still empty. `analytics.assessmentComplete()` still has 0 call sites. `webhook/route.ts:77` still has the revoke TODO. HubView and the daily page still have 0 links to the assessments. Still 0 strict 🔴 items, so the founder question was skipped again.

## Recheck (third run, 2026-12-06)

Nothing changed. The last `src/` commit is still `effec33` (2026-10-09), and the uncommitted diff is still the same 8 files (+289/−725). `NEXT_PUBLIC_POSTHOG_KEY` is still empty. `assessmentComplete()` still has 0 call sites. `webhook/route.ts:77` still has the revoke TODO. `@capacitor/push-notifications` still has 0 imports. `<StreakCard>` still renders at `HubView.tsx:908`. Totals are unchanged: 0 strict 🔴, 6 🟡, 2 🟢. The founder question was skipped.
