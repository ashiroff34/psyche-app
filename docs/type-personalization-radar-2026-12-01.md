# Type-Aware Personalization Radar — 2026-12-01

Recheck pass. The last commit to touch `src/` is still `effec33` (2026-10-09), so the
full layer audit in `docs/type-personalization-radar-2026-10-09.md` still holds.

## Verdict

All 6 audited layers are personalized by type: daily CTAs, daily observations,
growth tips, the assessment result page, paywall copy, and lesson order.

Rechecked this pass:
- `src/components/CognitivePremiumGate.tsx:84` still calls `getPaywallCopy(profile.enneagramType).proBenefit`.
- The uncommitted `src/` diff (8 files, +289/-725) does not add or remove any `getPaywallCopy`, `useTypeAwareCopy`, `TYPE_*_COPY` or `enneagramType` references.

## Remaining generic surfaces (unchanged since 11-29)

| Rank | Surface | Minimal change |
|---|---|---|
| 1 | `src/components/RetestPrompt.tsx` | Has no `enneagramType` reference at all. Add an optional `enneagramType` prop and a `TYPE_RETEST_COPY: Record<number, {label, body}>`, keeping the current copy as the fallback. Also fix the banned `new Date(dateString)` at line 10. |
| 2 | `src/app/daily/page.tsx` and `src/app/enneagram/page.tsx` NextStepBanner labels | Route both through `useTypeAwareCopy()` with keys `nextstep.progress.label` and `nextstep.assess.label`. |
| 3 | `src/components/StreakFreezeShop.tsx` | Lowest value. Type-frame only the "why care" line. |

## Not done this pass

This run was unattended, so the founder could not pick a layer. No code was changed.
Uncommitted work in `src/` was left untouched.

Note: this radar has now returned the same result on 11-29, 11-30 (twice) and 12-01.
Until the founder picks a layer or `src/` changes, further runs add no new information.
