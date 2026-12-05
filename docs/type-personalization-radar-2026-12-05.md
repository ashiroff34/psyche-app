# Type-Aware Personalization Radar — 2026-12-05

Recheck pass. No commits have touched `src/` since `effec33` (2026-10-09), so the full audit in
`docs/type-personalization-radar-2026-10-09.md` still holds.

## Verdict

All 6 audited layers are still personalized by type: daily CTAs, daily observations, growth tips,
the assessment result page, paywall copy, and lesson order.

Rechecked this pass:
- Lines matching `enneagramType|userType`: `daily/page.tsx` (28), `growth/page.tsx` (7), `pricing/page.tsx` (2).
  The pricing count was logged as 3 on 12-04. That is a counting difference, not a regression: the file
  was last modified on 2026-10-09, and both matches (`framework` choice at :215, `getPaywallCopy` at :250)
  are present in the working tree and in HEAD.
- `src/components/CognitivePremiumGate.tsx:84` still calls `getPaywallCopy(profile.enneagramType).proBenefit`.
- Onboarding still falls back to `resolveTypeAwareCopy("reveal.welcome", result.type)` (`src/app/onboarding/page.tsx:357`).
- Uncommitted `src/` diff unchanged (8 files, +289/-725).
- `RetestPrompt.tsx` and `StreakFreezeShop.tsx` still have 0 type references.

## Remaining generic surfaces (unchanged since 11-29)

1. `src/components/RetestPrompt.tsx`: optional `enneagramType` prop + `TYPE_RETEST_COPY`, current copy as fallback.
2. NextStepBanner labels in `src/app/daily/page.tsx` and `src/app/enneagram/page.tsx`: route through `useTypeAwareCopy()`.
3. `src/components/StreakFreezeShop.tsx`: type-frame the "why care" line only.

## Not done this pass

Unattended run, so the founder could not pick a layer. No code changed.

## Recheck (second pass, 2026-12-05)

No `src/` commits since the first pass. Counts are the same: daily 28, growth 7, pricing 2,
RetestPrompt 0, StreakFreezeShop 0. `CognitivePremiumGate.tsx:84` and `onboarding/page.tsx:357` are
still in place, and the uncommitted `src/` diff is still 8 files, +289/-725. The same 3 generic
surfaces remain. No code changed (unattended run).
