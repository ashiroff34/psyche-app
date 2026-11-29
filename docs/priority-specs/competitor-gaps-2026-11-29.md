# Competitor Gaps — 2026-11-29

Spec output of the 2026-11-29 competitor radar pass. Continues numbering from [competitor-gaps-2026-09-13.md](competitor-gaps-2026-09-13.md).

---

## Gap 11 — Referral milestones show rewards that are never granted

**Source:** 16Personalities subscriber referral program (Oct 2025: "invite friends, earn rewards"). Their rewards key off a confirmed referral, and the reward is delivered. Thyself's referral card does neither for three of its four tiers.

**What exists today** (`src/app/profile/page.tsx`)

- `ReferralBlock` (line ~1901) counts a "share" each time `navigator.share()` resolves. It awards 25 tokens on the first share and 50 tokens at 5 shares (`REFERRAL_MILESTONE_COUNT`). Those two awards work.
- `ReferralLeaderboard` (line ~2173) renders `EXTENDED_MILESTONES` (line 2166):
  - 3 shares → "Exclusive chibi variant"
  - 5 shares → "50 bonus tokens" (granted, see above)
  - 10 shares → "Discord Philosopher role"
  - 25 shares → "Lifetime Pro unlock"
- Each row turns green with a ✓ once `psyche-referral-share-count` reaches the count. Nothing in `src/` grants the chibi variant, the Discord role, or Lifetime Pro. A user who opens the share sheet 25 times sees "Lifetime Pro unlock ✓" and stays on the free tier.
- The card also says "Leaderboard coming soon", which conflicts with the competitive-gamification ban in project memory (leaderboards are a brand-fit failure; opt-in friend-only is the only acceptable form).
- Milestone icons are emojis (🎭 ⚡ 🔮 ♾️ 🔒), which breaks the no-emoji UI rule.

**Why it matters**

- Trust: a visible "unlocked" reward that never arrives is the kind of thing that turns into a 1-star review. Truity's 2026 Trustpilot complaints are almost entirely about a perceived free-then-charge bait; this is the same shape.
- Diligence: an acquirer reading the code will find a "Lifetime Pro" promise keyed to an unverified client-side counter. Either it is an unhonored promise or, if later wired up, a free-Pro exploit (open share sheet, cancel, repeat — `navigator.share()` resolves on some platforms even when the user picks nothing useful).

**Decision needed from Arianna** (do not ship without one)

Option A, honest minimum (easy, about 20 minutes):
1. Remove the three ungranted tiers from `EXTENDED_MILESTONES`, keep the two token tiers that are actually paid out (1 share → 25, 5 shares → 50).
2. Delete the "Leaderboard coming soon" paragraph.
3. Replace emoji icons with lucide icons already imported in the file (or text marks).
4. `npx tsc --noEmit`, commit `fix: referral card only shows rewards that are granted`.

Option B, real referral attribution (medium, 1 to 2 sessions):
1. Count a referral only when an invitee lands via `/r?code=…` (already writes `psyche-referral-code` in `src/app/r/page.tsx`) and completes the first assessment.
2. Record it server side (Supabase `referrals` table: referrer_code, invitee_id, completed_at) so the counter can't be inflated from the client.
3. Grant rewards from that count. Lifetime Pro at 25 confirmed referrals is defensible then; at 25 share sheet opens it is not.
4. PostHog: `referral_attributed`, `referral_reward_granted { tier }`. This also gives the viral coefficient chart already flagged as a pending diligence cohort (`share_card_*_post_result`).

Recommendation: ship A now, consider B only when Priority 4 (compatibility invite flow) is picked up, since both need the same attribution plumbing.

---

## Carried over (still open, rechecked this pass)

- **Gap 6** — `src/app/api/cron/send-drips/route.ts:174` still `continue`s when `enneagramType` is 0, so subscribers without a type get no drip. Outward-facing email change, needs sign-off.
- **Gap 7** — onboarding still writes `motivations` and nothing else in `src/` reads it. This is the "intent capture" pattern OneSignal and Headspace both point to; the data is already collected and unused.
- **Gaps 8 and 10** — unchanged, see the 09-13 spec.

## Checked and at parity (no action)

- **Free core result:** `src/app/enneagram/results/page.tsx` gates one block behind `proUnlocked` (line ~1394); the type result itself is free. Thyself does not repeat Truity's "free test, pay for results" complaint pattern. Keep it that way.
- **Short curated challenges** (Noom "Lose for Keeps", July 2026): `/sprint` covers this.
- **Monetization without friction** (Duolingo cosmetic IAP direction, 2026): token store covers this.
