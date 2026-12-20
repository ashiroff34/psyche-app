# Competitor Psychology Radar — 2026-12-20

**Bot:** competitor-radar (scheduled for 12-19 20:37, ran 12-20 00:37)
**Verdict:** There is still nothing new to adopt. This is the fourth pass in a row with no new signal (12-14, 12-15, 12-16, 12-20). I changed no code, because AskUserQuestion is not available in unattended runs and the project rule says to surface work to the founder, not build it.

## New since 12-16

| Competitor | Signal | Thyself verdict |
|---|---|---|
| Duolingo | Nothing new. Year in Review (12-07) and Explain My Answer going free (2027-01-01) were already logged | No change |
| Headspace | Sword's purchase (up to $300M, all cash) was already logged on 12-04, 12-06, 12-07 and 12-14. Still no confirmation that the deal has closed | Comparable deal already captured. A wellness app selling well below its peak valuation is a reminder to show revenue proof, not just MAU |
| Noom | Noom Band wearable (Nov 16) was already logged. Noom and Novo partnership for Wegovy access (Dec 1) | Not adoptable, because these are clinical and hardware moves |
| Calm / Truity / 16Personalities / Enneagram Institute | Nothing dated December | No change |

## Ranked open gaps (re-verified today against the code)

| # | Gap | Difficulty | Impact | Status |
|---|---|---|---|---|
| 12 | No page links to [src/app/wrapped/page.tsx](../src/app/wrapped/page.tsx). I grepped again today and found zero inbound links. Add a December home-screen entry point and the `wrapped_opened` and `wrapped_shared` events | Easy | Medium-high (seasonal share spike) | **About 26 days left** before the Jan 15 window closes. This is the most time-sensitive item |
| 11 | [src/app/profile/page.tsx:2170](../src/app/profile/page.tsx) offers a "Lifetime Pro unlock" that no code grants, and uses a `♾️` emoji. Line `:2227` says "Leaderboard coming soon", which conflicts with the competitive-gamification ban | Easy | High (trust and diligence risk) | Open |
| 6 | [src/app/api/cron/send-drips/route.ts:175](../src/app/api/cron/send-drips/route.ts) skips contacts with no Enneagram type (`if (!signupDate \|\| !enneagramType) continue;`) | Easy | Medium | Open |

**Recommended order:** 12, then 11, then 6. All three need the founder's go-ahead.

## Cadence

There has been no competitor signal for four runs in a row. Moving this task from daily to weekly would cut the noise. Changing the schedule needs the founder's approval.

## Sources

- [Duolingo blog: 2026 year in review](https://blog.duolingo.com/2026-year-in-review/)
- [EdTech Innovation Hub: Explain My Answer free for all users](https://www.edtechinnovationhub.com/news/duolingo-to-offer-all-users-ai-powered-feedback-tool-explain-my-answer-starting-in-the-new-year)
- [HLTH: Sword to acquire Headspace in a deal worth up to $300M](https://hlth.com/insights/news/sword-to-acquire-headspace-in-deal-worth-up-to-300m)
- [STAT: Sword Health to acquire Headspace](https://www.statnews.com/2026/08/25/sword-health-to-acquire-headspace-per-regulatory-filing/)
- [Fierce Healthcare: Noom Band](https://www.fiercehealthcare.com/health-tech/hlth26-noom-expands-metabolic-health-strategy-new-wearable-noom-band)
- [Noom and Novo collaboration](https://www.noom.com/?p=26036361)
- [Truity: Enneagram for the workplace](https://truity.com/page/counselors-enneagram)
