# Conversion Radar — 2026-11-30

Automated pass. No code was changed. Nothing in `src/` has been committed since the 2026-11-29 pass (`adaa892`), so that report's findings stand.

## Re-verified

- `npx tsc --noEmit` passes on the current working tree, including the uncommitted changes.
- No user-facing "Upgrade to", "Go Pro" or "Get premium access" strings in `src/`. The upgrade CTAs are still framed around the 7-day trial and the benefit.
- Post-assessment hook, 7-day trial, annual-first anchoring, therapy price anchor, type-personalized loss frame and `/pricing` routing are unchanged since 2026-11-29.

## Still open (needs a founder decision, ranked)

1. **No cancel or manage-subscription path.** `/pricing` promises "Cancel anytime", but `src/` has no billing-portal route, cancel flow or "pause instead" screen.
   - Principle: risk reversal and trust.
   - Risk: chargebacks, plus auto-renewal-law exposure in diligence.
   - Fix: add `POST /api/billing-portal` (Stripe Billing Portal session) and a "Manage or cancel your plan" link for subscribers on `/pricing`. Turn on Stripe's cancellation reasons and retention coupon to get the save flow.
2. **Uncommitted trial-end-date work** (`PRO_TRIAL_END_KEY`, `formatTrialEnd` in `pro-pricing.ts`, `pricing/page.tsx`, `store/success`, `verify-purchase`). It typechecks. The same files also carry unrelated uncommitted edits, so I left it alone again.
   - Principle: risk reversal and no surprise charges.
   - Founder: review and commit.
3. **Social proof isn't quantified.** Fix once real numbers exist. Never invent a count.
4. **No lifetime tier.** The spec lists $149.99, but `pro-pricing.ts` has none. A lifetime card shown first would also be the strongest price anchor.
5. **Carried over:** the "restore" link on `/enneagram/learn` doesn't restore anything; plan cards don't list Type History, the cognitive path or Type Self Work; some perks have no mechanism behind them ("exclusive avatar outfits", "Priority new features").

## Why nothing was implemented

This was an unattended scheduled run, so no one could pick a gap to fix. Items 1 and 4 are new backend or pricing surface, which the no-new-features rule leaves to the founder.

## Recheck — afternoon pass

No `src/` commits since the morning pass. `npx tsc --noEmit` still passes. There's still no billing-portal or cancel code in `src/`. `PRO_TRIAL_DAYS = 7` is unchanged, and there's still no lifetime tier. The only CTA match is the `/store` intro ("go Pro for the Jungian depth tools..."), which is token-store copy and ends in a benefit, so it's fine. The ranked list above is unchanged, and nothing was implemented because this was an unattended run.
