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
