# Competitor Psychology Radar — 2026-12-16

**Bot:** competitor-radar (scheduled for 12-15 20:37, ran 12-16 01:42)
**Verdict:** Nothing new to adopt since 12-15. This is the third pass in a row with no new signal. No code was changed, because no one was present to approve it and AskUserQuestion is not available in unattended runs.

## New since 12-15

| Competitor | Signal | Thyself verdict |
|---|---|---|
| Duolingo | Nothing new. Year in Review (12-07) and Explain My Answer going free (2027-01-01) were already logged | No change |
| Calm | A 2027 "Calm 365" paperback journal and wall calendar. This is physical merchandise. Shift (Oct 27) was already logged on 12-03 | Not adoptable, because Thyself has no physical product line |
| Headspace | Only older items came back: the Apple Watch app and Ebb's voice mode | No change |
| Truity / 16Personalities / Noom | Nothing dated December. Noom's latest news is from Aug to Sep 2026 (CFO hire, GLP-1 Companion) | No change |

## Ranked open gaps (re-verified today)

| # | Gap | Difficulty | Impact | Status |
|---|---|---|---|---|
| 12 | No page links to [src/app/wrapped/page.tsx](../src/app/wrapped/page.tsx). Re-grepped today and there are still zero inbound links. Add a December home-screen entry point and the `wrapped_opened` and `wrapped_shared` events | Easy | Medium-high (seasonal share spike) | **About 30 days left** before the Jan 15 window closes |
| 11 | [src/app/profile/page.tsx:2170](../src/app/profile/page.tsx) offers a "Lifetime Pro unlock" that no code grants, and uses a `♾️` emoji. `:2227` says "Leaderboard coming soon", which conflicts with the competitive-gamification ban | Easy | High (trust and diligence risk) | Open |
| 6 | [src/app/api/cron/send-drips/route.ts:174](../src/app/api/cron/send-drips/route.ts) skips contacts with no Enneagram type | Easy | Medium | Open |

**Recommended order:** 12, then 11, then 6. All three need the founder's go-ahead.

## Cadence

There has been no new competitor signal on 12-14, 12-15 or 12-16. Moving this task from daily to weekly would cut the noise. Changing the schedule needs the founder's approval.

## Sources

- [Duolingo blog: 2026 year in review](https://blog.duolingo.com/2026-year-in-review/)
- [EdTech Innovation Hub: Explain My Answer free for all users](https://www.edtechinnovationhub.com/news/duolingo-to-offer-all-users-ai-powered-feedback-tool-explain-my-answer-starting-in-the-new-year)
- [Calm News](https://www.calm.com/blog/category/Calm%20News)
- [Calm: Shift launch](https://www.calm.com/blog/press-releases/shift)
- [Headspace: new Apple Watch experience](https://www.headspace.com/articles/headspace-unveils-new-apple-watch-experience)
- [Noom: in the news](https://www.noom.com/blog/in-the-news/)
