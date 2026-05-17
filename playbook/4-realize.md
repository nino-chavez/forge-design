# Stage 4 — Realize

## Purpose

Produce the reference implementation. Compositions become markup. Imagery slots get filled. Motion specs become CSS. Icon needs become SVG. This is the stage where forge-design output becomes something forge-site can consume.

## Inputs

- Signature decision (Stage 2 output)
- Per-page composition spec (Stage 3 output)
- brand-kit.json (tokens)

## Tasks

### A. Markup for each composition

For each composition in the spec, produce the working HTML/CSS that implements it. This becomes a *reference implementation*, not a generic template — it ships with the actual signature treatment baked in.

Store under the project's design workspace: `<project>/brand/visual-identity/compositions/<name>.html`.

### B. Imagery queue

For each imagery slot in the composition spec, queue an `image-gen` run using a style system from `imagery/`. Save outputs to `<project>/brand/visual-identity/imagery/`.

For hero treatments, scan-line textures, schematic diagrams, abstract backgrounds — these are AI-generated. For diagrams (pipelines, architectures), draft as inline SVG by hand because deterministic diagrams beat AI re-rolls.

### C. Motion specifications

Encode motion as CSS custom properties in a `motion.css` shipping alongside the reference implementations:

```css
:root {
  /* Timing scale */
  --motion-instant: 80ms;
  --motion-quick: 120ms;
  --motion-glide: 200ms;
  --motion-considered: 320ms;

  /* Easing — instrument-readout signature uses precise, mechanical curves */
  --ease-snap:       cubic-bezier(0.4, 0, 0.2, 1);
  --ease-flow:       cubic-bezier(0.25, 0.1, 0.25, 1);
  --ease-precision:  cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
```

Recipes for common interactions (scroll-reveal, hover-lift, focus-ring) go in `motion/<signature>.md`.

### D. Iconography

Pick or extend an icon style family from `iconography/`. For the chosen signature, render a starter set (10–15 icons) as inline SVG. Save to `<project>/brand/visual-identity/icons/`.

For instrument-readout signatures: icons should be schematic, mono-line, 1.5px stroke, no fill, no rounded ends. They read as drafting symbols, not consumer-app icons.

## Output

A `<project>/brand/visual-identity/` directory containing:

```
visual-identity/
├── signature.md                  # decision from Stage 2
├── compositions.md               # per-page spec from Stage 3
├── compositions/                 # working markup per composition
│   ├── hero-with-receipts.html
│   └── ...
├── imagery/                      # generated and hand-drafted images
│   ├── hero-scan-texture.webp
│   └── pipeline-diagram.svg
├── motion.css                    # tokens + recipes
└── icons/                        # 10–15 starter icons as inline SVG
    └── *.svg
```

This is what forge-site's templates will consume in Stage 5 of the forge-site playbook (Renovate). The visual identity is now expressed in artifacts, not in prose.

## What this stage does NOT do

- Wire up the actual production site. That is forge-site's job.
- Define the content. That is forge-signal's job.
- Modify the brand-kit. That is forge-brand's job. If you find yourself wanting to change tokens, go back to forge-brand and re-export.

## Anti-pattern: realizing without composing

The compositions spec from Stage 3 is the contract. Implementing markup directly from the brand-kit without going through Stage 3 produces the failure mode that motivated forge-design existing in the first place — passing token review, failing the agency-look read.

If you reached this stage and don't have a Stage 3 composition spec, go back. Do not skip.
