# Content Radar — 2026-12-20

Read-only sweep. This run was scheduled for 12-19 and ran late. No commits have touched `src/` since the 12-16 run, so every open finding carries over unchanged.

## 1. Passion / fixation: STILL OPEN
- All 9 `passion` fields name the correct passion.
- `src/data/enneagram.ts:134` (Type 1 `fullDescription`) still says "Resentment (Ichazo's passion for the One)". Resentment is the fixation and Anger is the passion. Needs blinky review.
- Types 3, 6 and 9 mix the fixation name into the passion field ("rendered as Vanity", "Fear/Cowardice", "Sloth/Indolence"). Low severity.
- 8 of the 9 `fixation` fields leave out the canonical word. Only Type 3 names Vanity.

## 2. Countertypes: PASS (9/9)
The code marks sx/1, sp/2, sp/3, sp/4, sx/5, sx/6, so/7, sx/8 and so/9. The task spec's "sp/1" is wrong: sx/1 matches Naranjo and project memory. The spec should be corrected.

## 3. Tritypes: STILL OPEN
- `984` "The Gentle Warrior" (`src/data/tritypes.ts:221`) is an invalid tritype, because 9 and 8 are both gut types.
- "The Problem Solver" on `593` (line 61) is a banned-list name on a non-canonical key.
- "The Researcher" on 145 (line 150) is a banned-list name.

## 4. SEO page count
- By the spec's commands: 9 + 16 + 46 + 1 = **72**.
- Full inventory carried forward: **409 / 1000 (~41%)**. There are 255 `page.tsx` files (unchanged).

## 5. Compatibility: 36/36 unique pairs present
1+9 is served at `enneagram-9/enneagram-1`.

## Not done
AskUserQuestion was skipped because this was an unattended run. Nothing in `src/` was edited.
