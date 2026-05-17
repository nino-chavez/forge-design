# Signature support pattern: stamped-monogram

## Definition

A typographic mark used in place of a logo. Built from the brand's initials in the display font, with a single signature treatment — a dot, a colon, a bracket, a border-rule — in the accent color. Reads as a stamp on a shipped artifact, not as a marketing logo.

Supports `instrument-readout` and `editorial-italic` signatures. Does not work with `gradient-mesh` or `prismatic-shape` (those signatures want imagistic logos, not typographic).

## When to reach for it

- The brand has 2–4 letters that read cleanly as a monogram (TNA, BCSS, NCR, IBM)
- The display font has confident character at small sizes
- A real logo is deferred, not desired — the agency is named-operator-led, not visual-brand-led
- The brand wants to read as a *masthead* (publishing) or a *quality stamp* (engineering) rather than a wordmark

## When NOT to reach for it

- Brand name is longer than 4 letters (initials lose recognition)
- Display font is decorative or condensed (the mark won't carry)
- The brand needs a logo for partnership co-marketing where logos must visually balance other brand logos

## Variants

### A. Letters + accent terminator
`TNA.` — the period in accent color. Reads as "the end of a sentence" — emphatic, definitive, period-as-stamp.

```html
<span class="monogram">TNA<span class="monogram__terminator">.</span></span>
```

### B. Letters + accent separator
`T·N·A` — bullet separators in accent. Reads as a code namespace or a serial number. Reinforces "three named operators" visually.

### C. Letters in bordered stamp
`[TNA]` — letters inside a thin-bordered rectangle, like a quality-control stamp. Use sparingly — the bordered version reads heavy.

### D. Letters + colon (publishing)
`TNA:` — colon in accent. Reads as masthead label, "TNA: Architecture for AI adoption" — used when the monogram leads a tagline.

## Reference implementation

```css
.monogram {
  font-family: var(--font-display);
  font-weight: 600;
  letter-spacing: 0.02em;
  color: var(--color-fg);
}
.monogram__terminator { color: var(--color-accent); }
```

Apply at multiple sizes: nav (1.1rem), footer (1rem), favicon-adjacent (1.5rem), favicon (use SVG at 32px).

## Examples in the wild

- **NYT crossword "T" monogram** in red — single accent letter as identity
- **Time magazine bordered "TIME"** — classic stamped-monogram
- **YC's "YC"** — bordered stamp, register adjacent to this signature
- **NN/g "NN/g"** — separator variant
- **Anthropic's logo** is a glyph + wordmark; the wordmark "Anthropic" alone in the signature font is the monogram pattern at scale

## TNA control

TNA uses **variant A (terminator)** on nav and footer because the period reads emphatic and matches the "definitive practitioner" voice. Variant D (colon) is available for masthead applications (deck headers, email signatures, social card mastheads) but not used on the site nav.

The monogram is NOT replaced by a logo in the MVP. A logo decision is deferred until visual identity stabilizes. The monogram carries the brand surface in the interim, and is strong enough to ship publicly.

## Anti-patterns

- **Multiple monogram variants on the same surface.** Pick one variant per surface (site, deck, business card). Mixing reads chaotic.
- **Monogram + competing logo.** Don't run a logo alongside the monogram. Pick one.
- **Animated monograms.** The signature is *stamp* — stamps don't animate. Hover changes are fine; entrance animations are wrong.
- **Lowercase monograms.** `tna.` reads as username, not stamp. Caps only.
