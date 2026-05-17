# Stage 3 — Compose

## Purpose

Translate the chosen signature into per-page layout compositions. The signature gives visual continuity; compositions give the site structural variety. Without composition variety, the site reads as the same page repeated.

## Rule

**Each archetype (from forge-site) gets 3–5 compositions.** Each page within the archetype mixes 2–4 compositions in a stack. No page uses fewer than 2 compositions (= boilerplate) or more than 5 (= incoherent).

## How to pick

For each page in the site map, choose from `compositions/`:

| Page intent | Likely compositions |
|---|---|
| Landing / home | `hero-with-receipts`, `signature-readout-row`, `named-operator-row`, `case-study-stripe`, `closing-thesis-panel` |
| Methodology / about | `editorial-lede`, `numbered-pillar-stack`, `structural-pattern-list`, `refusal-list-panel` |
| Services / pricing | `engagement-readout-card`, `comparison-table`, `refusal-grid`, `chain-diagram` |
| Founders / team | `bio-card-row`, `lane-ownership-diagram`, `receipt-list-footer`, `role-design-panel` |
| Case studies / work | `case-study-readout`, `architecture-diagram-inline`, `stack-pill-row`, `pillar-trace-footer` |
| Evidence / data | `data-table-instrument`, `paired-ledger`, `use-rule-callout` |

For each composition, the per-page spec answers:

1. **Which composition is this?** (Name from `compositions/`)
2. **What signature treatment does it carry?** (Where the chosen signature appears within this composition)
3. **What's the imagery slot, if any?** (Hero image, inline diagram, none)
4. **What's the motion budget?** (Static, scroll-reveal, micro-interaction)

## Output

A per-page composition spec for each page in the site map. Format:

```
# Home page

1. Hero with receipts (compositions/hero-with-receipts.md)
   - Signature: instrument-readout in the metric-pill row under tagline
   - Imagery: full-bleed abstract scan-line texture behind hero
   - Motion: scroll-reveal on receipt pills (staggered, 80ms)

2. Signature readout row (compositions/signature-readout-row.md)
   - Three engagement shapes as instrument-readout cards
   - Imagery: none
   - Motion: hover-lift only

3. ...
```

Save to `compositions.md` in the project's design workspace.

## Composition order matters

A page reads as the cadence of its compositions. The most-used opening is `hero-with-receipts`, but the SECOND composition determines whether the page feels like an agency site or a documentation page:

- `signature-readout-row` immediately = "this is an agency that operates"
- `editorial-lede` immediately = "this is publishing, not delivery"
- `numbered-pillar-stack` immediately = "this is documentation"

Choose the second composition to set the page's intent, not just to display content.

## What this stage does NOT do

- Pick imagery (that is Stage 4)
- Specify motion in detail (that is Stage 4)
- Pick icons (that is Stage 4)
- Write markup (that is Stage 4)

Stage 3 is the composition map. Realization is Stage 4.
