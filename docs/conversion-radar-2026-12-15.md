# Conversion Radar — 2026-12-15

Automated pass. No code was changed.

- Last `src/` commit is still `effec33` (2026-10-09). Uncommitted `src/` diff unchanged from 2026-12-14 (8 files, +289/-725, founder's own work, not touched).
- `PRO_TRIAL_DAYS = 7` (`src/data/pro-pricing.ts:26`) is unchanged and already optimal.
- `src/` still has no match for `cancelSubscription`, "pause instead" or `149.99`: no cancel/pause flow, no lifetime anchor.

Open list (unchanged, see `docs/conversion-radar-2026-11-30.md`):
1. Cancel / manage-subscription path with a "pause instead" screen (loss aversion at churn). Needs founder decision.
2. Commit the uncommitted trial-end-date work (founder's own work).
3. Social proof with real numbers, once they exist. Never fabricated.
4. Lifetime tier ($149.99) as price anchor. Needs founder decision.
5. Small carried-over items.

Nothing implemented: unattended run, every open item needs a founder decision.
Recommendation (repeated): pause this radar until new `src/` work lands.
