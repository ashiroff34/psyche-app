# Conversion Radar — 2026-11-29

First conversion pass since 2026-09-14 (pm). No code was changed this pass. Details below.

## Re-verified, still solid

- Post-assessment hook, 7-day trial (`PRO_TRIAL_DAYS`), annual-first anchoring, therapy price anchor,
  type-personalized headline and loss frame (`getPaywallCopy`), gate routing to `/pricing`,
  trial-framed CTAs, and the `GATE_FEATURES` message-match callout added 2026-09-14.
- Since then, `effec33` brought `CognitivePremiumGate` onto `getPaywallCopy()`, so every Pro gate
  now shows type-aware copy.
- `npx tsc --noEmit` passes on the current working tree.

## Uncommitted work found in the tree (not mine, left as is)

There is an uncommitted change set across `api/verify-purchase/route.ts`, `store/success/page.tsx`,
`pricing/page.tsx` and `data/pro-pricing.ts` (`PRO_TRIAL_END_KEY`, `formatTrialEnd`). It shows the
date the free trial converts to a charge on the success screen and on `/pricing`.

- Principle: **risk reversal kept**. `/pricing` promises "no charge until day 7", but the success
  screen announced an active paid subscription on day 0. Naming the renewal date reduces surprise
  refunds and chargebacks.
- It typechecks. The same files also hold other unrelated uncommitted edits (onboarding, analytics,
  date-utils, a deleted `personality/[mbti]-enneagram-[type]` route). I left all of it alone so I
  wouldn't commit someone else's half-finished work. **Founder: review it and commit it if it's done.**

## New finding

**The pricing page promises "Cancel anytime" (`src/app/pricing/page.tsx:513`), but users have no
in-app way to cancel.** There is no Stripe billing-portal route, no cancel or pause flow, and no
"manage subscription" link anywhere in `src/`.

- Principle: **trust and risk reversal.** A risk-reversal promise only lowers checkout anxiety while
  it's true. A user who can't find the exit files a chargeback instead of cancelling, and
  chargebacks look worse in diligence than churn does.
- Compliance: auto-renewing trials sold to US users are covered by state auto-renewal laws (for
  example California's ARL), which require online cancellation as easy as signup. Missing
  cancellation would come up in an acquirer's legal diligence.
- Proposed change (backend plus UI, so a founder decision under the no-new-features rule):
  1. `POST /api/billing-portal`: creates a Stripe Billing Portal session for the customer and
     redirects to it. Stripe hosts the cancel UI and can offer "pause instead" natively.
  2. For subscribers, `/pricing` shows "Manage or cancel your plan", linking to that route.
  3. In the Stripe portal config, turn on cancellation reasons and the retention coupon. That is
     the "here's what you'll lose / pause instead" save flow, with no custom screen to build.
- Metric: chargeback rate, voluntary churn share (cancels vs failed renewals), `cancel_reason`
  mix.

## Still open (carried over)

- The "restore" link on `/enneagram/learn:197` goes to a sales page and doesn't restore anything.
  It needs a Stripe customer lookup by email, and it overlaps with the billing-portal work above.
- Plan cards still don't list Type History, the cognitive path, or Type Self Work for direct
  visitors. That's a layout call.
- Recurring 500-token grant on `invoice.paid`; "exclusive avatar outfits" and "Priority new
  features" have no mechanism behind them; streak-loss dead end under 3 tokens; social proof isn't
  quantified; no lifetime tier.
