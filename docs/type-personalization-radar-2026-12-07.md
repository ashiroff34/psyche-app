# Type-Aware Personalization Radar — 2026-12-07

Recheck pass. No commits have touched `src/` since `effec33` (2026-10-09), so the full audit in
`docs/type-personalization-radar-2026-10-09.md` still holds.

## Verdict

All 6 audited layers are still personalized by type: daily CTAs, daily observations, growth tips,
the assessment result page, paywall copy, and lesson order.

Rechecked this pass:
- Lines matching `enneagramType|userType`: `daily/page.tsx` (28), `growth/page.tsx` (7), `pricing/page.tsx` (2). Same as 12-06.
- `src/components/CognitivePremiumGate.tsx:84` still calls `getPaywallCopy(profile.enneagramType).proBenefit`.
- `src/app/onboarding/page.tsx:357` still falls back to `resolveTypeAwareCopy("reveal.welcome", result.type)`.
- Uncommitted `src/` diff unchanged (8 files, +289/-725).
- `RetestPrompt.tsx` and `StreakFreezeShop.tsx` still have 0 type references.

## Remaining generic surfaces (unchanged since 11-29)

1. `src/components/RetestPrompt.tsx`: optional `enneagramType` prop + `TYPE_RETEST_COPY`, current copy as fallback.
2. NextStepBanner labels in `src/app/daily/page.tsx` and `src/app/enneagram/page.tsx`: route through `useTypeAwareCopy()`.
3. `src/components/StreakFreezeShop.tsx`: type-frame the "why care" line only.

## Not done this pass

Unattended run, so the founder could not pick a layer. No code changed.

## Recheck (later run, same day)

Nothing changed since the 09:08 pass. No new `src/` commits. The type-reference counts are the same (28/7/2, and 0 in
`RetestPrompt.tsx` and `StreakFreezeShop.tsx`), the gate and onboarding call sites are still in place, and the
uncommitted `src/` diff is still 8 files, +289/-725. The same 3 generic surfaces remain. No code changed.
