# TNA Control Mapping

> The TNA brand is the active control case for forge-design. Every pattern in forge-design must justify itself against at least one specific TNA page or section. This file is the running ledger of what TNA uses and why.

**Project**: `Signal-x-Studio-LLC/tna`
**Active iteration**: visual identity v3 (post forge-design)
**Status**: forge-design scaffolded; TNA reference implementation pending

## Chosen signature

**`signatures/instrument-readout.md`**

Three sentences of rationale:
1. TNA's voice attributes (`instrument-panel-direct`, `receipt-driven`, `documentary-precise`) demand the signature read as instrumentation, because anything else fights the voice.
2. Display typography (IBM Plex Serif) and the cyan + violet + mint Enterprise Terminal palette were *both* picked downstream of this signature — they would not work as well for `editorial-italic` or `gradient-mesh`.
3. Adjacency target (Linear, Stripe Press, Anthropic) all use signature treatments in the instrument-readout family.

## Supporting patterns

- `signatures/schematic-diagram.md` — used on `/how-we-ai`, `/founders`, all four case studies on `/work`
- `signatures/stamped-monogram.md` — variant A (`TNA.`), used in nav and footer; carries the brand surface until logo decision
- `signatures/editorial-italic.md` — used sparingly on `/` hero ("AI adoption" italic cyan) and on `/services` engagement-shape buyer-signal quotes

## Compositions used

| Page | Compositions | Status |
|---|---|---|
| `/` | hero-with-receipts, signature-readout-row (engagement shapes), named-operator-row (founders), case-study-stripe (work), closing-thesis-panel | TODO: author each composition file |
| `/how-we-ai` | editorial-lede, numbered-pillar-stack (with schematic-diagram), refusal-list-panel | TODO |
| `/services` | hero-with-receipts, engagement-readout-card, refusal-grid | TODO |
| `/founders` | hero-with-receipts, bio-card-row (with lane-ownership-diagram inline on Travis), role-design-panel | TODO |
| `/work` | hero-with-receipts, case-study-readout (with architecture-diagram-inline) | TODO |
| `/evidence` | hero-with-receipts, data-table-instrument, use-rule-callout | TODO |

The compositions listed above need their own `compositions/*.md` files authored. Each will be authored *after* I produce TNA's reference implementation that proves the composition works — not speculatively.

## Imagery direction

`imagery/instrument-panel.md` (TODO):
- Hero textures: scan-line abstract, deep-near-black base, single accent gradient sweep
- Section dividers: schematic-line patterns derived from circuit-trace aesthetic
- Founder portraits: deferred — will use stamped-monogram tiles in the interim
- Case study heroes: schematic-diagram instead of imagery (the diagram IS the hero)

## Motion direction

`motion/instrument-motion.md` (TODO):
- Timing scale: 80ms / 120ms / 200ms / 320ms (already in TNA's global.css)
- Easing: precision curves (mechanical, not playful)
- Scroll reveals: staggered fade-up on receipt pills only (80ms stagger, 200ms duration)
- Hover lifts: -2px translate + accent-color glow shadow on cards

## Iconography direction

`iconography/schematic-mono-line.md` (TODO):
- 1.5px stroke, no fill, no rounded ends, no decoration
- Starter set of 12 icons needed for TNA: github, arrow-right, check, x, info, warning, link-external, copy, file, folder, terminal, search

## Patterns TNA does NOT use (anti-uses worth recording)

- `gradient-mesh` signature — wrong register
- `prismatic-shape` signature — wrong register
- Decorative imagery, lifestyle photography, abstract art for art's sake — schematic-diagram replaces all of these
- Animated typography on hero — the signature is austere, not animated
- Logo-as-image — deferred; stamped-monogram is the active mark

## What TNA's needs surfaced for forge-design

Patterns I would not have authored without TNA pushing on the gap:

1. **The distinction between signature and supporting pattern.** Initial scaffolding had everything labeled `signatures/`. TNA needs ONE signature (instrument-readout) + three supporting patterns (schematic-diagram, stamped-monogram, editorial-italic) that reinforce it without competing. This distinction now lives in `playbook/2-signature.md`.

2. **The "anti-uses" requirement on every signature.** TNA's founders page demonstrates that even when a signature is the chosen one, it cannot apply to every section. The bio body uses a different register than the receipt-list footer. Without this rule, signatures get over-applied and the page reads monotone.

3. **The composition-order-matters rule** (`playbook/3-compose.md`). TNA's home page tested whether starting with `editorial-lede` vs `signature-readout-row` would set a different page intent. The second composition determines whether the page reads as agency vs documentation. This was not obvious until TNA's home read as documentation.

These insights are the value of having a control case while authoring the abstraction.

## Next moves

1. **Author the 6 compositions TNA needs** in `compositions/*.md` (after I produce a working reference implementation for each on the TNA site)
2. **Author `imagery/instrument-panel.md`** and queue image-gen runs against the style
3. **Author `motion/instrument-motion.md`** from TNA's current motion.css
4. **Author `iconography/schematic-mono-line.md`** with a starter 12-icon set as inline SVG
5. **Apply forge-design output to TNA's site** — this is when "set aside TNA" lifts and TNA becomes the first shipped reference implementation

Until step 5 lands, TNA's site stays in its current v3 state.
