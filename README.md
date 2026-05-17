# forge-design

The visual identity layer of the forge-family. Sits between `forge-brand` (tokens) and `forge-site` (delivery), and fills the gap that produced shitty-blog-layout sites despite passing token reviews.

## What this is

A **knowledge artifact**, not runtime code. Same structural pattern as `forge-site`: markdown + reference implementations + an opinionated playbook. Humans and AI agents consume it to translate a brand-kit into a *designed* site — not a documented one.

## What this fills

```
forge-brand    →  Tokens (colors, fonts, voice)              ✓ contract producer
forge-design   →  Visual identity (signature, layout, imagery, motion, icons)  ← THIS
forge-site     →  Delivery (archetypes, modules, playbook)   ✓ delivery patterns
```

Tokens are *values*. Visual identity is *examples and vocabulary*. forge-brand produces the first; forge-design provides the second; forge-site consumes both.

## Why this exists

A site that passes contrast checks, font compatibility checks, and consistency checks can still read as a documentation page dressed up. The reason: passing a token review does not mean a visual identity has been authored. Real agency sites have:

- A signature visual move that recurs across pages (Vercel's gradient triangles, Linear's gradient meshes, Stripe Press's iridescent product photography)
- Layout patterns that break grid monotony (full-bleed sections, asymmetric grids, oversized type moments)
- Imagery style references that inform every image generated
- Motion specifications beyond hover translate
- Iconography registers — not pills and emoji-style markers

None of these reduce to JSON fields. They live in a library of authored examples. That library is forge-design.

## Project structure

```
forge-design/
├── playbook/                # 5-stage process: Recon → Signature → Compose → Realize → Handoff
│   ├── 1-recon.md
│   ├── 2-signature.md
│   ├── 3-compose.md
│   ├── 4-realize.md
│   └── 5-handoff.md
│
├── signatures/              # The load-bearing visual moves library
│   ├── instrument-readout.md
│   ├── schematic-diagram.md
│   ├── stamped-monogram.md
│   ├── editorial-italic.md
│   └── ...
│
├── compositions/            # Page layout patterns
│   ├── hero-with-receipts.md
│   ├── asymmetric-content-rows.md
│   ├── full-bleed-stat.md
│   ├── sticky-side-column.md
│   └── ...
│
├── imagery/                 # Style systems for image-gen
│   ├── instrument-panel.md
│   ├── editorial-journalism.md
│   └── ...
│
├── motion/                  # Timing + easing + interaction recipes
│   └── instrument-motion.md
│
├── iconography/             # Icon style families
│   └── schematic-mono-line.md
│
├── references/              # Real agency sites annotated
│   ├── vercel.md
│   ├── linear.md
│   ├── stripe-press.md
│   ├── anthropic.md
│   └── resend.md
│
└── tna-control/             # TNA as the first reference implementation
    └── control-mapping.md   # Which forge-design patterns TNA uses + the receipt that proved them
```

## How TNA functions as control group

Every signature, composition, imagery style, motion recipe, and icon register in forge-design must justify itself against at least one specific TNA page or section. If a pattern doesn't serve TNA, it doesn't get added (yet). When TNA's site ships and works, the patterns it used are validated. When a future second brand application surfaces a pattern TNA didn't need, that pattern joins the library with its own justification.

This is the same extraction discipline that produced forge-site (extracted from ~15 client projects). forge-design is being extracted from TNA + N future brands. TNA is N=1.

`tna-control/control-mapping.md` is the running ledger of which patterns TNA pulls from forge-design and which forge-design fields TNA's needs surfaced.

## The five stages

| Stage | Input | Output |
|---|---|---|
| **1. Recon** | brand-kit.json, audit of references | Constraint list, reference shortlist |
| **2. Signature** | Personality + audience from brand-kit | One load-bearing signature move chosen from `signatures/` |
| **3. Compose** | Signature + archetype + content map | Per-page composition pulled from `compositions/` |
| **4. Realize** | Compositions + imagery direction + motion + icons | Reference implementation (HTML/SVG), image-gen runs queued, motion specs |
| **5. Handoff** | Reference implementation | Design system docs that forge-site templates consume |

## What forge-design does NOT contain

- Runtime code. No CLI, no API, no build tool. Markdown + reference implementations only.
- Tokens. Those live in forge-brand.
- Delivery patterns. Those live in forge-site (archetypes + modules).
- Content. That lives in forge-signal.
- Image generation. That lives in image-gen — forge-design's `imagery/` directory references image-gen style systems but does not produce images.

The discipline: one tool, one layer. Cross-layer concerns get a dedicated tool, not feature-creep on an existing one.

## Origin

Extracted in-flight from the TNA agency build (May 2026), where the absence of this layer produced multiple site iterations that passed token review and still read as documentation. Codified after the third visual iteration of TNA failed to land — concluding that what was missing was a *vocabulary*, not better tokens.

## Related

- **`tools/forge-brand`** — produces the brand-kit.json that forge-design reads
- **`tools/forge-site`** — consumes the design system docs forge-design produces
- **`tools/forge-signal`** — consumes the same brand-kit for content voice
- **`tools/image-gen`** — produces imagery using style systems referenced from forge-design's `imagery/`
- **`tools/specchain`** — orchestrates the work across all of the above
