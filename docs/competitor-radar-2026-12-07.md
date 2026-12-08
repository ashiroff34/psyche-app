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

## Recheck — 2026-12-07 (second scheduled firing)

**Verdict:** Nothing new to adopt. No code changed.

| Competitor | Signal | Thyself verdict |
|---|---|---|
| Headspace / Sword | Still no closing announcement; latest coverage (HIT Consultant, 2026-09-16) says "up to $300M", closing expected early Q4 | No change to the acquisition note above |
| Duolingo | Android Authority (2026-11-19): users can opt out of full-screen event interstitials; tested on a small group, with a wider release planned for December | **Design guardrail, not a feature:** keep `MilestoneCelebration` sparing and dismissible. Interstitial fatigue was real enough that Duolingo added an opt-out |
| Truity / 16Personalities | No releases found (TrueYou 1.0.4 has no release notes) | No change |

**Gaps re-verified:** Gap 11 (`src/app/profile/page.tsx:2170`, `:2227`) and Gap 6 (`src/app/api/cron/send-drips/route.ts:174`) are still open. Neither file has changed since ef53fc8. New detail on Gap 11: the 25-referral row also uses an emoji icon (`♾️`), which breaks the no-emoji UI rule, so fix it in the same edit.

### Sources (recheck)
- [HIT Consultant: Sword acquires Headspace](https://hitconsultant.net/2026/09/16/sword-acquires-headspace-300m-all-cash-ai-care-mental-health-platform/)
- [Pharmaphorum: Sword Health buys Headspace](https://pharmaphorum.com/news/sword-health-buys-headspace-200m-300m-deal)
- [Android Authority: Duolingo event screen opt-out](https://androidauthority.com/duolingo-event-screen-opt-out-3737299)
- [App Store: TrueYou](https://apps.apple.com/us/app/trueyou/id1637712857)
