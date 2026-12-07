# Competitor Psychology Radar — 2026-12-07

**Bot:** competitor-radar (scheduled)
**Verdict:** No new product tactic for Thyself to adopt. One new signal for the acquisition strategy (Sword Health buying Headspace). No code was changed. Gaps 11 and 6 are still open.

## Process note

No one was present to answer, since AskUserQuestion is not available in unattended runs, so nothing was implemented. The rule against new features also applies.

## New since 12-06

| Competitor | Signal | Thyself verdict |
|---|---|---|
| Headspace | Regulatory filings (Aug 2026) show Sword Health buying Headspace's parent, OrangeDot, in an all-cash deal. Axios Pro reported a price of $200–300M. Closing was expected by early Q4 2026, and Oregon OHA filed a preliminary review on 2026-09-28. This pass found no confirmation that the deal has closed | **Acquisition intel, not a tactic.** A consumer wellness brand once valued around $3B sold for a fraction of that to a clinical and B2B buyer that wanted its employer reach. That supports the memory note that acquirers pay for distribution and proof that users stay, not for consumer brand alone. Consider adding Sword-type clinical/B2B buyers to the acquirer tier list as an outside chance (founder call) |
| Calm | Calm 365 paperback journal and 2027 wall calendar (physical merchandise) | Not adoptable now: physical products are off-priority for a solo founder |
| Duolingo | Nothing dated December 2026. Explain My Answer, Speaking Adventures and chess are already logged | No change |
| Truity (TrueYou) | Only App Store listings came back. An undated note says Sage chat history is now saved | No change. Thyself does not label anything "AI", and an AI coach is a new feature |
| 16Personalities | Nothing found | No change |
| Noom | Not searched again: it was covered on 12-06 (Novo/Wegovy) | No change |

## Open gaps, re-verified 2026-12-07

- **Gap 11** (easy, highest priority): [src/app/profile/page.tsx:2170](../src/app/profile/page.tsx) still offers "Lifetime Pro unlock" at 25 referrals, but no code grants it. `:2227` still says "Leaderboard coming soon", which conflicts with the ban on competitive gamification.
- **Gap 6** (easy): [src/app/api/cron/send-drips/route.ts:174](../src/app/api/cron/send-drips/route.ts) still skips contacts with no Enneagram type.
- Neither file has changed since ef53fc8 (2026-04-25). The recommended order is still 11A, then 6.

## Cadence

This is the sixth pass in nine days with no adoptable product change. Running this radar weekly is recommended.

## Sources

- [STAT: Sword Health to acquire Headspace, per regulatory filing](https://www.statnews.com/2026/08/25/sword-health-to-acquire-headspace-per-regulatory-filing/)
- [MobiHealthNews: Sword to acquire Headspace in all-cash deal](https://www.mobihealthnews.com/news/sword-health-acquire-headspace-all-cash-deal)
- [Healthcare Dive: Sword Health to acquire Headspace](https://www.healthcaredive.com/news/sword-health-to-acquire-headspace/828873/)
- [Oregon OHA 090 transaction summary](https://www.oregon.gov/oha/HPA/HP/HCMOPageDocs/090-transaction-summary.pdf)
- [Calm News](https://www.calm.com/blog/category/Calm%20News)
- [Duolingo blog: product highlights](https://blog.duolingo.com/product-highlights/)
- [App Store: TrueYou](https://apps.apple.com/us/app/trueyou/id1637712857)
