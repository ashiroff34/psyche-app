# Competitor Psychology Radar — 2026-12-01 (recheck)

**Bot:** competitor-radar (scheduled)
**Verdict:** No new adoptable gaps. No code changed. Gaps 6, 7 and 11 from the [2026-11-29 pass](competitor-radar-2026-11-29.md) are still open and still need a founder decision.

## Note on process

AskUserQuestion is not available in this unattended run, so nothing was implemented. Gap 11 changes a visible reward offer and Gap 6 changes outbound email, so both stay with Arianna.

## New since 11-29

| Competitor | Signal | Thyself verdict |
|---|---|---|
| Noom | Noom Band wearable unveiled 2026-11-16 at HLTH, bundled into enterprise programs in 2027 | Not adoptable: hardware, enterprise channel |
| Truity (TrueYou) | Release notes: "Sage" coach conversation history now saved; generated work and relationship style write-ups | Not adoptable: "never label anything AI" rule. Thyself already persists journal and type history |
| 16Personalities | Nothing new found. A third-party 16-type app advertises "interactive assessment review" (revisit your exact past answers) | Not adopted: new feature (no-new-features rule), low impact. `/history` and `/drift` already cover result-over-time |
| Headspace | Hiring for a personalization platform team; no dated onboarding change | Reinforces Gap 7 (motivations collected, never read) |
| Duolingo | No new dated mechanic beyond the streak and experimentation work already logged | At parity (streak, StreakSaver, earn-back specs) |
| General (Adapty, RevenueCat, Userpilot 2026) | First win in session one; contextual push; trial length matched to value cycle | Covered by onboarding step 10, push layer, and 7-day Pro trial |

## Open gaps, rechecked 2026-12-01

- **Gap 11** (easy, Option A): `src/app/profile/page.tsx:2170` still shows "Lifetime Pro unlock"; line 2227 still says "Leaderboard coming soon". Highest priority: it is a visible, ungranted reward.
- **Gap 6** (easy): `src/app/api/cron/send-drips/route.ts:174` still skips subscribers without an Enneagram type.
- **Gap 7** (medium): onboarding `motivations` still written and never read.

Recommended order is unchanged: 11A, then 6, then 7.

## Sources

- [Fierce Healthcare: Noom Band at HLTH26](https://www.fiercehealthcare.com/health-tech/hlth26-noom-expands-metabolic-health-strategy-new-wearable-noom-band)
- [the5krunner: Noom Band](https://the5krunner.com/2026/11/17/quick-read-noom-band/)
- [App Store: TrueYou](https://apps.apple.com/us/app/trueyou/id1637712857)
- [App Store: Personality Test 16 Archetypes](https://apps.apple.com/us/app/-/id6769140300)
- [Greenhouse: Headspace personalization role](https://job-boards.greenhouse.io/hs/jobs/7594981)
- [Duolingo blog: improving the streak](https://blog.duolingo.com/improving-the-streak)
- [Adapty: State of Onboarding 2026](https://adapty.io/blog/app-growth-strategies/)
- [RevenueCat: Celebs retention case](https://www.revenuecat.com/blog/growth/celebs-ai-app-retention)
- [Userpilot: app retention strategies](https://userpilot.com/blog/app-retention-strategies/)

## Second recheck (later 2026-12-01)

- No new dated competitor change found. The only signal was Duolingo's "Explain My Answer" (an AI feedback tool, rolling out to all learners). Thyself is already at parity: every quiz answer explains why it is right or wrong, as the CLAUDE.md learning rules require. Not adopted.
- Gap 11 still open: `src/app/profile/page.tsx:2170` ("Lifetime Pro unlock"), `:2227` ("Leaderboard coming soon").
- Gap 6 still open: `src/app/api/cron/send-drips/route.ts:174` skips contacts with no Enneagram type.
- Gap 7 unchanged (not re-verified this pass).

Sources: [Duolingo product highlights](https://blog.duolingo.com/product-highlights/), [EdTech Innovation Hub: Explain My Answer](https://www.edtechinnovationhub.com/news/duolingo-to-offer-all-users-ai-powered-feedback-tool-explain-my-answer-starting-in-the-new-year)
