# Content Radar — 2026-12-01 (recheck)

Read-only sweep. No source files changed. None of the three audited data files
(`src/data/enneagram.ts`, `src/data/seo-entities/enneagram-subtypes.ts`,
`src/data/tritypes.ts`) has a commit since the 2026-10-09 sweep, so every finding in
`docs/content-radar-2026-10-09.md` is still open, with no fixes and no regressions.

## 1. Passion / fixation: PASS (labelling gap still open)
All 9 passions are correct. 8 of 9 `fixation` fields still leave out the canonical word
(only Type 3 names "Vanity"). Types 6 and 9 still pair the passion with the fixation
("Fear/Cowardice", "Sloth/Indolence").

## 2. Countertypes: PASS (9/9)
The code flags sx/1, sp/2, sp/3, sp/4, sx/5, sx/6, so/7, sx/8, so/9.
The task spec still lists **sp/1**. That is the spec's error, not the code's. The
Type 1 countertype is sx/1 (Zeal), which the code and project memory both use. The
spec should be corrected.

## 3. Tritypes: STILL OPEN
- **Invalid entry `984` "The Gentle Warrior"** is still present. It pairs two gut types
  and still prerenders a live page. This is a real data error.
- The `tritypes` array still has 55 entries where it should have 27 (duplicate pages
  under rival names).
- Names that collide or are misplaced: "The Strategist" on both 135 and 258; "The
  Messenger" on both 278 and 478; "The Problem Solver" sits on ordered key `593`,
  which is a 3-5-9 tritype, while Fauvre's Problem Solver is 2-5-9.
- "The Researcher" (145) is back, but it is plausibly Fauvre's own label. This needs a
  blinky ruling, not a blind revert.

## 4. SEO page count
| Bucket | Pages |
|---|---|
| Static SEO files (enneagram 119, cognitive 16, compatibility 46, personality 1, type-match 1) | 183 |
| `personality/[slug]` crossovers (16 × 9) | 144 |
| `enneagram/tritype/[code]` | 55 (27 legitimate) |
| `enneagram/subtypes/[slug]` (sitemap only, not prerendered) | 27 |
| **Total** | **409 (≈41%)**, or 380 legitimate (≈38%) |

`enneagram/subtypes/[slug]/page.tsx` still has no `generateMetadata`,
`generateStaticParams` or JSON-LD. That makes it the highest-leverage fix.

## 5. Compatibility: 36/36 unique pairs plus 9 same-type pairs present
1+9 still lives at `/compatibility/enneagram-9/enneagram-1`, which breaks the
ascending-order pattern every other pair follows.

## Recommended order (unchanged)
1. Subtype page metadata. 2. Delete tritype 984. 3. Get a blinky ruling, then cut tritypes to 27
with redirects. 4. Add hub page metadata. 5. Normalise the 1+9 route. 6. Fill in the fixation labels.
7. Refresh `docs/seo-tracker.md`. 8. Fix sp/1 to sx/1 in the task spec.
