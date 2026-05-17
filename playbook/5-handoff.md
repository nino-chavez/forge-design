# Stage 5 — Handoff

## Purpose

Package the realized visual identity into a form forge-site templates can consume, and the brand owner can audit. Handoff is the boundary where forge-design's output becomes forge-site's input.

## Output package

A single `<project>/brand/visual-identity/HANDOFF.md` document that contains:

1. **Signature card** — name, three-sentence rationale, three recurrence sites, anti-uses (Stage 2 output, condensed)
2. **Composition map** — table of every page → compositions used (Stage 3 output, condensed)
3. **Reference implementation index** — links to every file in `compositions/`, `imagery/`, `icons/`, `motion.css`
4. **Token dependencies** — which brand-kit tokens each composition reads (so forge-brand changes don't silently break the visual identity)
5. **Audit checklist** — the brand owner runs through this before ship:
   - Does every page use 2–5 compositions? (No fewer, no more.)
   - Does the signature recur on at least 4 pages?
   - Is the imagery consistent in style across slots?
   - Do hover and scroll states behave per `motion.css`?
   - Are icons from the chosen family, or did mixed registers slip in?

## What forge-site receives

forge-site's `playbook/4-renovate.md` step now has explicit visual identity inputs:

```
forge-design/HANDOFF.md     →  used as the "design system" input
forge-design/compositions/  →  reference implementations to port into the site's framework
forge-design/imagery/       →  assets to deploy with the site
forge-design/icons/         →  icon set to wire into the site
forge-design/motion.css     →  motion tokens to import into the site's global CSS
```

This is the contract between forge-design and forge-site. forge-site templates do not invent visual decisions — they implement the handoff.

## What feeds back into forge-design

After the project ships:

1. **New signatures, compositions, imagery styles, motion recipes, icon families** discovered during the project get extracted into the appropriate forge-design directory.
2. **Anti-patterns** discovered (signatures that didn't recur as expected, compositions that fought the signature) get added to the affected pattern's "anti-pattern" section.
3. **`tna-control/control-mapping.md`** (or the equivalent for the next brand) gets updated with the final pattern usage.

This is how forge-design grows. Patterns are extracted from shipped work, not authored speculatively.

## What this stage does NOT do

- Deploy the site. That is forge-site.
- Generate copy. That is forge-signal.
- Run the brand-kit review. That is forge-brand.

Handoff is the boundary. forge-design's job ends here.

## Anti-pattern: handoff without audit

Shipping the handoff without running the audit checklist produces silently-broken visual identity downstream. The brand owner can't catch a signature that didn't recur on 4 pages by reading prose — they need the checklist.
