# Competitor Psychology Radar — 2026-12-06 (recheck)

**Bot:** competitor-radar (scheduled)
**Verdict:** Nothing new that Thyself can adopt. No code was changed. Gaps 11 and 6 from the [2026-11-29 pass](competitor-radar-2026-11-29.md) are still open and still need a founder decision.

## Process note

No one was present to answer, since AskUserQuestion is not available in unattended runs, so nothing was implemented. The project rule against new features also applies: each priority goes to Arianna for a decision before any work starts.

## New since 12-04

| Competitor | Signal | Thyself verdict |
|---|---|---|
| Noom | On 2026-12-01 Noom announced a collaboration with Novo to offer Wegovy through its clinician-led care platform | Not adoptable: a prescription and clinical care channel, off-positioning |
| Duolingo | No new December 2026 announcement. Results were items already logged (Explain My Answer and others) | No change |
| Headspace | Nothing new. The Apple Watch app (May 2026) and Ebb voice mode (Dec 2025) are already logged | No change |
| Truity (TrueYou) | Only App Store listings came back. No release news | No change |
| 16Personalities | Nothing found | No change |
| Calm | Nothing found | No change |
| General retention (vendor blogs) | OneSignal and Userpilot say one well-placed question in days 0 to 3 beats five onboarding screens. RevenueCat says trial length should match the value cycle | Already covered: onboarding is A/B only (see engagement memory), and the 7-day trial is live on /pricing |

## Open gaps, re-verified 2026-12-06

- **Gap 11** (easy, highest priority): `src/app/profile/page.tsx:2170` still offers "Lifetime Pro unlock" at 25 referrals, but no code grants this reward. `:2227` still says "Leaderboard coming soon", which conflicts with the ban on competitive gamification. Neither file has had a commit since 2026-04-25 (ef53fc8).
- **Gap 6** (easy): `src/app/api/cron/send-drips/route.ts:174` still skips contacts with no Enneagram type (`if (!signupDate || !enneagramType) continue;`).

The recommended order is unchanged: 11A, then 6.

## Cadence suggestion

This is the fifth pass in eight days to find no new adoptable competitor change. Running this radar weekly would cost less and lose little.

## Sources

- [Noom: Noom and Novo collaboration](https://www.noom.com/?p=26036361)
- [Fierce Healthcare: Noom Band at HLTH26](https://www.fiercehealthcare.com/health-tech/hlth26-noom-expands-metabolic-health-strategy-new-wearable-noom-band)
- [Duolingo blog: product highlights](https://blog.duolingo.com/product-highlights/)
- [Headspace: Apple Watch experience](https://www.headspace.com/articles/headspace-unveils-new-apple-watch-experience)
- [App Store: TrueYou](https://apps.apple.com/us/app/trueyou/id1637712857)
- [OneSignal: rethinking retention for 2026](https://onesignal.com/blog/how-leading-mobile-teams-are-rethinking-retention-for-2026/)
- [RevenueCat: AI app retention study](https://www.revenuecat.com/blog/growth/ai-app-retention-study)
