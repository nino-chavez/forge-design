# Stage 1 — Recon

## Purpose

Establish constraints before picking anything. Audit the brand-kit, the existing reference set, and the buyer's adjacent visual context (their industry, their peers, what they will be compared against).

## Inputs

- `brand-kit.json` from forge-brand (post-review-pass)
- The brief (positioning, audience, anti-positioning)
- 3–5 reference agency/product sites in the buyer's adjacent space
- Any existing assets the buyer ships (logos, decks, social, product UI)

## What to audit

### Brand-kit audit
- **Identity**: Does the personality array (5–10 traits) point to a clear signature direction? List the traits and group them — do they cluster around "technical/precise," "editorial/considered," "energetic/loud," "documentary/observational," or another archetype?
- **Voice**: Read the voice attributes and structural patterns. The signature must reinforce the voice. If voice is "instrument-panel-direct" and you reach for "editorial-italic" as signature, you have a mismatch.
- **Palette**: Single-accent or dual-accent? Surface treatment (deep-near-black, warm-paper, mid-tone-soft)? The signature must accept these as constraints, not fight them.
- **Typography**: Display classification — slab-serif, geometric-sans, condensed, serif-italic — narrows the signature options. A site with a slab-serif display reaches for different signatures than one with a condensed-sans display.

### Reference audit
Pick references in the buyer's adjacent visual space. For an enterprise infrastructure agency: Vercel, Linear, Stripe Press, Anthropic, Resend, Cloudflare blog. For a creative agency: Pentagram, Collins, Instrument. For a developer tool: GitHub, Sentry, PostHog. For each:
- What is their signature visual move? Name it in 3–5 words.
- What layout patterns recur across their pages?
- What imagery style? (Photography, illustration, abstract, schematic, none.)
- What motion is present? (Subtle, scroll-triggered, type animation, none.)

### Adjacency audit
What will the buyer's prospects look at *before* this site? If a VP of Engineering opens TNA's site after closing Linear, the site must read as belonging to the same neighborhood. If it reads as belonging to a different neighborhood — generic AI agency, marketing landing page — the adjacency check failed.

## Output

A 1-page recon document with:

- **Constraint list** — what the brand-kit forces (display classification, palette weight, voice register)
- **Reference shortlist** — 3–5 references with named signature moves
- **Adjacency target** — the visual neighborhood the site must occupy
- **Signature shortlist** — 2–3 candidate signatures from `signatures/` to test against the constraints in Stage 2

Save to `recon.md` in the project's design workspace (for TNA: `wip/tna/brand/visual-identity/recon.md`).

## What this stage does NOT do

- Pick a signature. That is Stage 2.
- Generate imagery. That is Stage 4.
- Draft layouts. That is Stage 3.

Recon establishes constraints. Picking happens after constraints are explicit.

## Anti-pattern: skipping recon

The site fails to land because the wrong signature was chosen for the brand-kit. Symptom: tokens pass review, but the site reads boilerplate because the signature is fighting the typography, voice, or palette. Cure: do Stage 1.
