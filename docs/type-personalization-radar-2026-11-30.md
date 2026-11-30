# Type-Aware Personalization Radar — 2026-11-30

Recheck pass. The last commit to touch `src/` is still `effec33` (2026-10-09), so the
full layer audit in `docs/type-personalization-radar-2026-10-09.md` still holds.

## Verdict

All 6 audited layers are personalized by type: daily CTAs, daily observations,
growth tips, the assessment result page, paywall copy, and lesson order.

Rechecked this pass:
- `src/components/CognitivePremiumGate.tsx:84` still reads `getPaywallCopy(profile.enneagramType).proBenefit`.
- The uncommitted diff in `src/app/pricing/page.tsx` (16 lines) does not touch the type-aware copy.

## Remaining generic surfaces (same as 11-29)

| Rank | Surface | Minimal change |
|---|---|---|
| 1 | `src/components/RetestPrompt.tsx` | Add an optional `enneagramType` prop and a `TYPE_RETEST_COPY: Record<number, {label, body}>`, with the current copy as the fallback. Also fix the banned `new Date(dateString)` at line 10. |
| 2 | `src/app/daily/page.tsx:3331` and `src/app/enneagram/page.tsx:381` NextStepBanner labels | Route both through `useTypeAwareCopy()` with keys `nextstep.progress.label` and `nextstep.assess.label`. |
| 3 | `src/components/StreakFreezeShop.tsx:147,159` | Lowest value. Type-frame only the "why care" line. |

## Not done this pass

This run was unattended, so the founder could not pick a layer. No code was changed.
Uncommitted work in `src/` was left untouched.

## Recheck — 2026-11-30 afternoon

No change. The last `src/` commit is still `effec33` (2026-10-09).
- `CognitivePremiumGate.tsx:84` still calls `getPaywallCopy(profile.enneagramType)`.
- `RetestPrompt.tsx` is still generic, and line 10 still has the banned `new Date(dateString)`.
- Uncommitted `src/` diff (8 files, mostly onboarding, pricing and store success) does not touch type-aware copy paths.

Unattended run, so no layer was picked and no code was changed. Rank 1 is still RetestPrompt.
