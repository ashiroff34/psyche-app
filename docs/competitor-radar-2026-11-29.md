# Competitor Psychology Radar — 2026-11-29

**Bot:** competitor-radar (scheduled)
**Competitors researched:** Duolingo, Headspace, 16Personalities, Noom, Truity, general personality/wellness retention
**Verdict:** One new gap found and specced (referral milestones display rewards that are never granted). No code changed. Gaps 6 and 7 from September still open.
**Specs:** [competitor-gaps-2026-11-29.md](priority-specs/competitor-gaps-2026-11-29.md)

---

## Note on process

The task calls for AskUserQuestion before implementing. That tool is not available in this unattended run. Last pass applied bug fixes directly; this pass's only finding changes a visible reward offer (including "Lifetime Pro"), which is a founder decision, so it is specced with two options rather than shipped.

## Findings

| # | Gap | Source | Difficulty | Impact | Status |
|---|---|---|---|---|---|
| 11 | Referral card shows "Lifetime Pro unlock ✓", "Exclusive chibi variant ✓", "Discord Philosopher role ✓" after N share sheet opens; none are granted. Also "Leaderboard coming soon" (conflicts with competitive-gamification ban) and emoji icons | 16Personalities referral program; Truity Trustpilot bait complaints | easy (Option A) / medium (Option B) | trust, review score, diligence | SPECCED, needs decision |
| 6 | Drip cron skips subscribers with no Enneagram type | carried over | easy | D3/D7/D14 email reach | OPEN |
| 7 | Onboarding `motivations` collected, never read | OneSignal "intent capture" 2026; Headspace personalization quiz | medium | D1 relevance | OPEN |

## Web research notes

- **Duolingo:** DAU growth re-accelerated through 2026 (Q2: 58.7M DAU, +23% YoY; a secondary Q3 summary says +29%). Credited to the "Green Machine" experimentation system and gaming partnerships, not a new named mechanic. Max discontinued for new users; exploring cosmetic in-app purchases over paywall friction. Thyself's token store is already in that direction.
- **Headspace:** No new dated experiment beyond the Irrational Labs study already logged 09-13 (quiz doubled course starts, plans +7.5% opens, active days unchanged).
- **16Personalities:** No new sharing mechanic. Subscriber referral program ("invite friends, earn rewards") is the relevant pattern, and it led to Gap 11.
- **Noom:** June 2026 RCT (4.1% loss vs 1.5% gain in control, company-reported); added ACT and DBT to its CBT lessons; July 2026 "Lose for Keeps" curated small challenges. Thyself `/sprint` is at parity.
- **Truity:** TrueYou app (10K+ Android installs, $7.99/mo, $49/yr). 2026 Trustpilot reviews complain the "free" test charges for results. Thyself's results page keeps the core type free; at parity, worth preserving.
- **General:** OneSignal's 2026 framing that one well placed intent question beats five onboarding screens reinforces Gap 7. Industry retention benchmarks cited: D1 25%, D7 8%, D30 4%.

## Recommended order if Arianna approves

1. Gap 11 Option A (honest referral card, about 20 minutes)
2. Gap 6 one-line drip fix
3. Gap 7 read motivations back
4. Gap 11 Option B when Priority 4 invite flow is picked up

## Sources

- [Pulse 2.0: Duolingo DAU 58.7M, record retention](https://pulse2.com/duolingo-daily-active-users-reach-58-7-million-as-retention-hits-record-84-and-social-accounts-top-1-billion-organic-impressions/)
- [Yahoo Finance: Duolingo Q4 earnings call highlights](https://finance.yahoo.com/news/duolingo-q4-earnings-call-highlights-041400802.html)
- [TradingKey: Duolingo Q3 transcript summary](https://www.tradingkey.com/news/transcripts/262272439-)
- [Irrational Labs: Headspace course starts case study](https://irrationallabs.com/case-studies/headspace-doubled-course-starts/)
- [Grow with 16Personalities: subscriber referrals](https://growwith16personalities.substack.com/p/announcing-subscriber-referrals)
- [Noom: free GLP-1 Companion](https://www.noom.com/in-the-news/noom-launches-free-version-of-its-powerful-glp-1-companion/)
- [Noom: Lose for Keeps campaign](https://www.noom.com/in-the-news/noom-launches-lose-for-keeps-campaign-with-rebel-wilson/)
- [AppBrain: Truity apps](https://www.appbrain.com/dev/Truity/)
- [Trustpilot: Truity reviews](https://uk.trustpilot.com/review/truity.com?page=3)
- [OneSignal: rethinking retention for 2026](https://onesignal.com/blog/how-leading-mobile-teams-are-rethinking-retention-for-2026/)
- [Userpilot: mobile app retention benchmarks](https://userpilot.com/blog/mobile-app-retention/)

---

## Addendum: second pass, same day (covers Calm, BetterUp, Enneagram Institute)

The first pass skipped three of the eight listed competitors. This pass covered them and rechecked the open gaps. **No new gaps found. No code changed.**

| Competitor | Tactic | Thyself status |
|---|---|---|
| Calm | Asked new users to set a daily reminder; that cohort retained about 3x better (Amplitude case study) | At parity: onboarding step 10 (implementation intention) plus `src/components/daily/ReminderPrompt.tsx` and the hub reminder card fixed on 09-13 (Gap 9) |
| BetterUp | Fall 2026 platform release pairs human coaches with automated coaching between sessions | Not adoptable: the "never label anything AI" rule and the no-new-features rule both apply. The closest fit, check-ins between sessions, is already tracked as Gap 10 |
| Enneagram Institute | Paid Zoom workshops by theme (Relationships, Three Instincts, Journey of Growth/Levels) | Content parity: the SEO hubs for relationships, subtypes and growth already cover these themes. Live cohorts are a services business and out of scope |

**Open gaps rechecked on 2026-11-29 (all still open):**
- Gap 11: `src/app/profile/page.tsx:2170` still offers "Lifetime Pro unlock", and line 2227 still says "Leaderboard coming soon"
- Gap 6: `src/app/api/cron/send-drips/route.ts:174` still skips subscribers when `enneagramType` is missing
- Gap 7: `motivations` is written only at `src/app/onboarding/page.tsx:728` and read nowhere

**Sources:** [Amplitude: Calm case study](https://www.amplitude.com/case-studies/calm), [Mack Collier: how Calm tripled retention by asking](https://mackcollier.substack.com/p/how-calm-tripled-retention-by-asking), [BetterUp Fall 2026 platform release](https://www.betterup.com/platform-releases/fall-2026), [Enneagram Institute authorized workshops](https://www.enneagraminstitute.com/workshops)
