# Signature support pattern: editorial-italic

## Definition

A specific typographic treatment where key phrases in the headline are set in *italic display font* in the accent color, while the rest of the headline stays in roman display. Reads as editorial emphasis — the move a magazine pull-quote makes, not the move a SaaS hero makes.

Supports `instrument-readout` and `editorial-italic` signatures. The pairing with `instrument-readout` is intentional: the readout signature is austere; the italic provides a single point of human warmth in the headline without compromising the signature.

## When to reach for it

- Display font has a *real* italic (designed, not synthesized). IBM Plex Serif Italic qualifies. Most geometric sans italics do not.
- Brand voice has a literary, considered, or publishing register alongside its technical register
- The headline has a *load-bearing concept* worth singling out

## When NOT to reach for it

- Italic in the display font is synthesized (browser-slanted roman) — the result looks like a font bug, not an editorial move
- Display font is condensed-sans or geometric-sans without italic depth (Bebas Neue, Oswald, Roboto)
- The headline is purely functional ("Pricing", "About") — italic emphasis on a functional headline is overwrought

## Reference implementation

```html
<h1>
  We ship your
  <em>AI adoption</em>,
  <span class="muted">not your AI capability.</span>
</h1>
```

```css
h1 em {
  font-style: italic;
  font-weight: 500;        /* italic at lower weight reads more literary */
  color: var(--color-accent);
}
h1 .muted { color: var(--color-fg-muted); }
```

The italic is at *lower weight* than the surrounding roman because:
- IBM Plex Serif Italic 500 has more design character than Italic 700
- The lower weight creates a tonal shift (lighter, more considered) rather than a louder shout
- Reading research: italic at lower weights pairs with roman at higher weights cleanly

## Examples in the wild

- **Stripe Press book covers** — italic display in accent color is a recurring move
- **New York Times Magazine** — italic phrases inside roman headlines
- **Linear's marketing pages** — sparing use of italic display in headlines for the load-bearing concept
- **Apple "Designed by Apple"** — single italic word in an otherwise austere line

## TNA control

| TNA page | Application |
|---|---|
| `/` hero | "AI adoption" italic cyan in the line "We ship your *AI adoption*, not your AI capability." This is the canonical use. |
| `/how-we-ai` | NOT used. The methodology page is austere; the readout signature carries the whole page. Adding italic would compete. |
| `/founders` | Used SPARINGLY on the section transition or default-judgment-call quotes (which are already italic in the readout pattern) |
| `/services` | Each engagement-shape buyer-signal quote uses italic — but in the body, not in the heading. This is "italic-as-attribution," a related but distinct pattern. |

The italic is *the single human moment* in TNA's otherwise austere visual identity. That is its job. Over-using it dilutes the move.

## Anti-patterns

- **Italic everywhere.** Italic on every page heading dilutes the move. Use sparingly — once per hero, at most twice per page.
- **Italic without accent color.** Italic in white loses the editorial signal. The accent color is what makes the move register.
- **Italic on functional words.** "Three *engagement* shapes" — italicizing "engagement" doesn't reveal anything. Italic must single out a *concept*, not a noun.
- **Italic + bold.** Italic should be at lower-or-equal weight than the surrounding roman. Italic-bold reads decorative, not editorial.
