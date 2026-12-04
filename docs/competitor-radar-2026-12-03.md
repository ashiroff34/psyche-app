# Competitor Psychology Radar — 2026-12-03 (recheck)

**Bot:** competitor-radar (scheduled)
**Verdict:** No new adoptable gaps. No code changed. Gaps 6, 7 and 11 from the [2026-11-29 pass](competitor-radar-2026-11-29.md) are still open and still need a founder decision.

## Note on process

This run had no one to ask (AskUserQuestion is not available unattended), so nothing was implemented. The open gaps change a visible reward offer (11) and outbound email (6), so they stay with Arianna.

## New since 12-01

| Competitor | Signal | Thyself verdict |
|---|---|---|
| Duolingo | A limited-time campaign that restores lost streaks to win back lapsed users (the search result gave no date) | Already specced: [streak-earn-back.md](priority-specs/streak-earn-back.md). A one-off "restore for returning users" campaign could run on that spec once it ships. No new spec needed |
| Calm | Shift (2026-10-27): bilateral-audio stress program, Premium only | Not adoptable: audio product, off-positioning |
| Headspace | Apple Watch rebuild with an SOS mode, driven by Apple Health (undated) | Not adoptable: watchOS app is a new feature, hardware dependent |
| Truity (TrueYou) | Nothing new beyond the Sage coach items logged 12-01 | Not adoptable ("never label anything AI") |
| 16Personalities | Nothing found | No change |

## Open gaps, rechecked 2026-12-03

- **Gap 11** (easy): `src/app/profile/page.tsx:2170` still shows "Lifetime Pro unlock"; `:2227` still says "Leaderboard coming soon". This is the top priority because the page shows a reward that is never granted. The "Leaderboard" line also conflicts with the ban on competitive gamification.
- **Gap 6** (easy): `src/app/api/cron/send-drips/route.ts:174` still skips contacts with no Enneagram type.
- **Gap 7** (medium): onboarding `motivations` are still never read outside `src/app/onboarding/`.

Recommended order is unchanged: 11A, then 6, then 7.

## Sources

- [PocketGamer.biz: Duolingo restoring lost streaks](https://www.pocketgamer.biz/duolingo-is-restoring-lost-streaks-for-a-limited-time-aiming-to-recover-lapsed-users/)
- [Duolingo blog: October 2026 update](https://blog.duolingo.com/october-2026-update/)
- [Calm: Shift](https://www.calm.com/blog/shift)
- [T3: Headspace for Apple Watch](https://t3.com/home-living/wellness/your-apple-watch-just-got-a-new-version-of-headspace-this-is-the-feature-im-excited-about)
- [App Store: TrueYou](https://apps.apple.com/us/app/trueyou/id1637712857)

## Second recheck (later 2026-12-03)

- **No new dated competitor changes.** Searches for Duolingo, 16Personalities, Truity and Headspace changes in December 2026 found nothing new. The only results were items already logged: Duolingo's Explain My Answer and Speaking Adventures, and TrueYou's Sage coach.
- **Correction to Gap 7: it is closed, not open.** `src/components/EngagementNudge.tsx:71` reads `profile.motivations`, and it is mounted in `src/app/layout.tsx`. It shipped in commit 02946e5 (2026-09-04, "goal-based nudge segmentation inspired by Noom"). The 11-29 claim that motivations are "read nowhere" came from a grep that missed this file, and the 12-01 and 12-03 passes repeated it without re-checking.
- **Gap 11 still open:** `src/app/profile/page.tsx:2170` ("Lifetime Pro unlock") and `:2227` ("Leaderboard coming soon").
- **Gap 6 still open:** `src/app/api/cron/send-drips/route.ts:174` skips contacts with no Enneagram type.

Recommended order is now 11A, then 6. Both still need Arianna's decision.

Sources: [Duolingo product highlights](https://blog.duolingo.com/product-highlights/), [EdTech Innovation Hub: Explain My Answer](https://www.edtechinnovationhub.com/news/duolingo-to-offer-all-users-ai-powered-feedback-tool-explain-my-answer-starting-in-the-new-year), [Yahoo Finance: Duolingo Q4 earnings call](https://finance.yahoo.com/news/duolingo-q4-earnings-call-highlights-041400802.html), [App Store: TrueYou](https://apps.apple.com/us/app/trueyou/id1637712857)
