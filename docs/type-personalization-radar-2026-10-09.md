# Type-Aware Personalization Radar — 2026-10-09

Audit of whether the app adapts messaging, CTAs, and triggers to the user's
Enneagram type. Scope: the 6 layers named in the radar brief.

## Verdict

Type-aware UX is broadly solid. Five of six layers are personalized through
real per-type data, not cosmetic color swaps. One gap was found and closed this
pass; three smaller generic surfaces remain and are listed below with proposed
changes.

## Layer-by-layer

| # | Layer | Status | Evidence |
|---|---|---|---|
| 1 | Personalized CTAs (daily / profile / growth) | Personalized | `src/app/daily/page.tsx` branches on `profile.enneagramType` at ~20 sites (type-specific insight, challenge, community voice, quiz pool filter via `q.typeSpecific`, growth edge). `src/app/growth/page.tsx:34` `getDailyPrompt(typeNum)`. `src/app/profile/page.tsx` type-scored bars, wing, integration line. |
| 2 | Daily observations | Personalized | `src/data/daily-observations.ts` is `Record<number, DailyObservationSet>` — 9 types x 4 rotating observations, each with its own `explorePrompt` and `practiceInstruction` toward that type's integration direction. `daily-insights.ts` (1,166 lines) and `integration-messages.ts` likewise keyed by type. |
| 3 | Growth tips | Personalized | `src/data/growth-edges.ts` keyed per type; growth page resolves prompts from `enneagramTypes` and allows type override via `selectedType`. |
| 4 | Assessment result page | Personalized | `src/app/enneagram/results/page.tsx` renders `typeData` throughout (name, alias, brief, wings, integration/disintegration lines, core wound, community voices from `communityVoicesByType`), plus `getPaywallCopy` for the upsell. |
| 5 | Paywall copy | Personalized | `src/data/type-paywall-copy.ts` carries a per-type `headline` / `lossFrame` / `proBenefit` triple (Riso-Hudson core-desire framing). Consumed by `/pricing`, `/enneagram/results`, `/cognitive/results`, `PostAssessmentUpsell`, `PostLessonUpgradeBanner` — and now the cognitive gate (see below). |
| 6 | Lesson progression | Personalized | `src/app/lessons/page.tsx:122` `orderUnitsForType()` hoists the user's own `type-N` unit to the front; `unit-02-your-type.ts` and `unit-24-your-core-question.ts` mark lessons `personalizeFor: "enneagramType"`. |

Supporting infrastructure already in place: `src/hooks/useTypeAwareCopy.ts` plus
`src/data/type-aware-copy.ts` (18 keyed copy slots covering hub headline,
reveal, store packs, journal empty state, reengagement, quiz completion, growth
gate, and per-assessment "why take this"), and per-type streak copy
(`TYPE_SAVER_COPY` in `StreakSaver.tsx`, 36 type keys in `streakMilestones.ts`,
type-aware notification bodies in `capacitor-notifications.ts`).

## Closed this pass

**`src/components/CognitivePremiumGate.tsx` — the one Pro gate with no
type-aware pitch.**

It was the only paywall surface in the app not reading `getPaywallCopy()`. The
gate is high-intent (the user hit a wall on the cognitive-functions section) and
offered two prices with a generic "unlock this and everything else" line. A Five
reads that locked section as missing source material; a Three reads it as an
unfinished profile. The generic line addressed neither.

Change: the component now reads `profile.enneagramType` via `useProfile` and
renders that type's `proBenefit` immediately above the Pro trial CTA, mirroring
the `PostLessonUpgradeBanner` pattern. Falls back to rendering nothing when no
type is set, so untyped users see the prior layout unchanged. `npx tsc --noEmit`
passes.

## Remaining gaps, ranked

### 1. `src/components/RetestPrompt.tsx` — generic re-assessment nudge (highest remaining)

Shown on `/dashboard` 30 days post-assessment. Copy is one fixed paragraph
("Research shows Enneagram self-knowledge often improves after studying the
theory...") and the component never receives the type at all. This is a
motivation-sensitive ask: a Six retakes for certainty, a Four because the first
result read generic, a Five to see the reasoning behind the score, a Nine will
read any retest nudge as pressure and dismiss it.

Minimal change: add an optional `enneagramType` prop (dashboard already holds
`profile`), add a `TYPE_RETEST_COPY: Record<number, { label: string; body: string }>`
to `src/data/type-paywall-copy.ts` or a sibling data file, and swap the fixed
`30 days of learning later` / body pair for the type variant with the current
text as the default. One component, one data file, no logic change.

Aside found while reading it: `RetestPrompt.tsx:10` uses `new Date(dateString)`,
the UTC-midnight parse pattern the project bans. It only drives a day count, so
the blast radius is an off-by-one day on the prompt's appearance, but it should
move to the `Intl.DateTimeFormat("en-CA")` approach used elsewhere.

### 2. `NextStepBanner` call sites — labels hardcoded per page

The component itself is presentational (label and sublabel passed in), so the
genericness lives in ~10 call sites. Most are fine as navigational labels, but
two are motivation-shaped and currently one-size-fits-all:
`src/app/daily/page.tsx:3331` ("Check your progress" / "See your XP, streaks,
badges, and how you rank") and `src/app/enneagram/page.tsx:381` ("Ready to find
your type?"). Progress-and-ranking framing lands for a Three and actively
repels a Nine.

`src/app/profile/page.tsx:1881` already does this correctly — it branches its
label on whether a type is known. The cheapest fix is to route the two
motivation-shaped labels through `useTypeAwareCopy()` with new keys
(`nextstep.progress.label`, `nextstep.assess.label`) rather than touch the
component.

### 3. `src/components/StreakFreezeShop.tsx` — generic purchase descriptions

"Protects your streak for 1 day if you miss your practice." / "Earn 2x tokens
for the next 24 hours." Functional, and arguably should stay literal on a
purchase surface. Lowest value of the three; listed for completeness. If
touched, type-aware framing belongs on the *reason to care* line, not the
mechanic.

## Note on autonomy

The project's no-new-features rule applies, so only the gap that reuses existing
per-type data through an existing helper was implemented. The three remaining
items are proposals awaiting Arianna's go-ahead; each names the file, the data
shape, and the conditional.
