# Competitor Psychology Radar — 2026-12-15

**Bot:** competitor-radar (scheduled for 12-14 20:37, ran 12-15 11:35)
**Verdict:** Nothing new to adopt since 12-14. No code was changed, because no one was present to approve it and AskUserQuestion is not available in unattended runs. Gaps 12, 11 and 6 are re-verified as still open.

## New since 12-14

| Competitor | Signal | Thyself verdict |
|---|---|---|
| Duolingo | Nothing new. Year in Review (12-07) and Explain My Answer going free (2027-01-01) were already logged | No change |
| Headspace / Calm | Only older items came back: the Headspace Apple Watch app (May 2026), the Calm Sleep app, and Calm Play Store bug-fix updates (Nov 10) | No change |
| Truity / 16Personalities | Nothing found | No change |
| Industry (vendor blogs) | OneSignal and Adapty describe onboarding moving from "teaching" users to "qualifying" them by capturing intent in the first days. UXCam's 2026 benchmarks put average retention at about D1 25%, D7 8% and D30 4% | Onboarding is A/B-only (see the engagement-patterns memory). Any intent-capture question would have to ship as a PostHog-flagged variant, not as a replacement. The benchmarks are useful context for diligence, since Thyself's D30 target is 20% |

## Ranked open gaps (re-verified today)

| # | Gap | Difficulty | Impact | Status |
|---|---|---|---|---|
| 12 | No page links to [src/app/wrapped/page.tsx](../src/app/wrapped/page.tsx) (re-grepped and still zero inbound links). Add a December home-screen entry point and the `wrapped_opened` and `wrapped_shared` events | Easy | Medium-high (seasonal share spike) | **About 31 days left** before the Jan 15 window closes |
| 11 | [src/app/profile/page.tsx:2170](../src/app/profile/page.tsx) offers a "Lifetime Pro unlock" that no code grants, and uses a `♾️` emoji. `:2227` says "Leaderboard coming soon" | Easy | High (trust and diligence risk) | Open, file unchanged since ef53fc8 |
| 6 | [src/app/api/cron/send-drips/route.ts:174](../src/app/api/cron/send-drips/route.ts) skips contacts with no Enneagram type | Easy | Medium | Open |

**Recommended order:** 12, then 11A, then 6. All three need the founder's go-ahead.

## Cadence

This is the second pass in two days with no new signal. The competitor landscape moves monthly, not daily, so running this weekly is recommended.

## Sources

- [Duolingo blog: 2026 year in review](https://blog.duolingo.com/2026-year-in-review/)
- [EdTech Innovation Hub: Explain My Answer free for all users](https://www.edtechinnovationhub.com/news/duolingo-to-offer-all-users-ai-powered-feedback-tool-explain-my-answer-starting-in-the-new-year)
- [Headspace: new Apple Watch experience](https://www.headspace.com/articles/headspace-unveils-new-apple-watch-experience)
- [Calm on Google Play](https://play.google.com/store/apps/details?id=com.calm.android)
- [OneSignal: rethinking retention for 2026](https://onesignal.com/blog/how-leading-mobile-teams-are-rethinking-retention-for-2026/)
- [Adapty: how to increase app engagement](https://adapty.io/blog/how-to-increase-app-engagement/)
- [Pushwoosh: retention benchmarks 2026](https://www.pushwoosh.com/blog/increase-user-retention-rate)
