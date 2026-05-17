# Stage 2 — Signature

## Purpose

Pick the single load-bearing visual move that becomes the brand. Two signatures dilute each other. The signature is the repeatable thing that recurs across pages and gives the site visual continuity.

## Rule

**One signature per brand.** Subordinate visual moves use compositions (Stage 3), not additional signatures.

## How to pick

Cross-reference Stage 1 output against `signatures/`:

| If recon says... | Reach for... |
|---|---|
| Display is slab-serif + voice is technical-direct + adjacency is Stripe Press / Linear | `instrument-readout`, `stamped-monogram`, `schematic-diagram` |
| Display is geometric-sans + voice is energetic + adjacency is Vercel / Resend | `gradient-mesh`, `prismatic-shape` |
| Display is serif-italic + voice is editorial + adjacency is Stripe Press / Collins | `editorial-italic`, `documentary-photo` |
| Display is condensed-sans + voice is athletic + adjacency is sports-media | `compressed-headline`, `lockup-stamp` |

These are pairings, not rules. The actual pick is judgment against the specific brand-kit + reference set.

## What a signature must do

A signature must:

1. **Recur across at least 4 pages** without reading as repetitive. If it can only carry the home page, it is not a signature — it is a hero treatment.
2. **Scale across sizes** — works as a 1200px hero element AND as a 24px favicon-adjacent mark.
3. **Survive monochrome** — if the brand strips to one color, the signature still works.
4. **Be describable in 3–5 words.** "Instrument readout with mono labels." "Iridescent product photography." "Gradient mesh on dark surface." If you can't name it tersely, it isn't load-bearing.

## What a signature is NOT

- A logo. A logo can express the signature; it is not the signature itself.
- A color choice. Color is a brand-kit token.
- A font choice. Typography is a brand-kit token.
- A page template. Templates express the signature; they are not the signature.

## Output

A 1-page signature decision document with:

- **Chosen signature** — name from `signatures/*.md`
- **Why this signature for this brand** — three sentences. Map back to the brand-kit personality, voice, and adjacency target.
- **Three places the signature will recur** — name specific pages or sections where it appears
- **Anti-uses** — places where the signature would be wrong (e.g., "we will not use schematic-diagram on the founders page because human bios need a different register")

Save to `signature.md` in the project's design workspace.

## TNA control example

For TNA the recon output produced:
- Slab-serif display (IBM Plex Serif)
- Voice attributes: instrument-panel-direct, receipt-driven, documentary-precise
- Adjacency: Linear, Stripe Press, Anthropic
- Refusal: pamphlet, generic-enterprise, AI-clipart

The signature pick that fits: **instrument-readout** — recurring metric-display + terminal-bordered cards + schematic diagrams + cited-source mono footers. The signature recurs on home (engagement-shape readouts), how-we-ai (pillar readouts), services (deliverable readouts), work (case-study readouts with architecture diagrams), evidence (literal data table = the most pure form of the signature).

Anti-uses: founders page does NOT use instrument-readout for the bio content itself — human bios need an editorial register, so the signature appears only in the receipt-list footer of each bio card.

See `tna-control/control-mapping.md` for the full TNA signature application.
