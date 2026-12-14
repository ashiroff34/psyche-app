# Competitor Psychology Radar — 2026-12-14

**Bot:** competitor-radar (scheduled for 12-13 20:37, ran 12-14 15:11)
**Verdict:** One easy, time-sensitive gap: the year-end recap. No code was changed, because no one was present to approve it and AskUserQuestion is not available in unattended runs. Gaps 11 and 6 are still open.

## New since 12-07

| Competitor | Signal | Thyself verdict |
|---|---|---|
| Duolingo | Year in Review 2026 launched 2026-12-07, reached from a button on the home screen. Explain My Answer becomes free for everyone on 2027-01-01. Chess reached about 7M DAU in under a year | **Gap 12 (easy, seasonal):** Thyself already has a finished recap page, [src/app/wrapped/page.tsx](../src/app/wrapped/page.tsx) (995 lines), but no other page in `src/` links to it. Duolingo shows that a recap only works if it is easy to find in December, and its share step drives the viral peak. The fix is a polish edit, not a new feature: add a home-screen entry point that is visible from Dec 1 to Jan 15, and track it with a PostHog event (`wrapped_opened`, `wrapped_shared`). Explain My Answer is already covered, since Thyself explains every answer |
| Headspace / Sword | Still no confirmed closing. Pharmaphorum's headline says "buys", but other sources say the deal was pending as of late September | No change to the 12-07 acquisition note |
| Noom | Novo/Wegovy collaboration (12-01) and Noom Band wearable (HLTH, 11-16). Mindful Art Break is a weekly microhabit, but the results give no date for it | Clinical and hardware moves don't fit Thyself. Mindful Art Break is a weekly ritual, and that supports the existing reflective, non-competitive positioning. No action |
| Truity / 16Personalities | No releases found. 16P is reported at more than 1.57B tests taken | No change |
| Calm | Nothing found | No change |

## Ranked open gaps

| # | Gap | Difficulty | Impact | Status |
|---|---|---|---|---|
| 12 | Link `/wrapped` from the home screen in December, and track opens and shares | Easy | Medium-high: seasonal share spike (viral coefficient cohort) | **New.** The window closes around Jan 15 |
| 11 | [src/app/profile/page.tsx:2170](../src/app/profile/page.tsx) says it grants "Lifetime Pro unlock" at 25 referrals, but no code grants it. The row uses a `♾️` emoji, and "Leaderboard coming soon" conflicts with the ban on competitive gamification | Easy | High: an unfulfilled reward is a trust and diligence risk | Still open (file unchanged since ef53fc8) |
| 6 | [src/app/api/cron/send-drips/route.ts:174](../src/app/api/cron/send-drips/route.ts) skips contacts that have no Enneagram type | Easy | Medium | Still open |

**Recommended order:** 12 (time-sensitive), then 11A, then 6. All three need the founder's go-ahead.

## Sources

- [Duolingo blog: 2026 year in review](https://blog.duolingo.com/2026-year-in-review/)
- [EdTech Innovation Hub: Explain My Answer free for all users](https://www.edtechinnovationhub.com/news/duolingo-to-offer-all-users-ai-powered-feedback-tool-explain-my-answer-starting-in-the-new-year)
- [Yahoo Finance: Duolingo earnings call highlights](https://finance.yahoo.com/news/duolingo-q4-earnings-call-highlights-041400802.html)
- [HIT Consultant: Sword acquires Headspace](https://hitconsultant.net/2026/09/16/sword-acquires-headspace-300m-all-cash-ai-care-mental-health-platform/)
- [Pharmaphorum: Sword Health buys Headspace](https://pharmaphorum.com/news/sword-health-buys-headspace-200m-300m-deal)
- [Fierce Healthcare: Noom Band](https://www.fiercehealthcare.com/health-tech/hlth26-noom-expands-metabolic-health-strategy-new-wearable-noom-band)
- [Noom: Mindful Art Break](https://www.noom.com/in-the-news/noom-introduces-mindful-art-break-a-weekly-practice-designed-to-spark-awe-relieve-stress-and-boost-psychological-wellbeing/)
- [JobCannon: 16Personalities alternatives](https://jobcannon.io/compare/16personalities-alternatives)
