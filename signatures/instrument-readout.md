# Signature: instrument-readout

## Definition

A recurring visual treatment that renders content as if it were a reading from a dashboard, terminal, or measurement instrument. The page surfaces look and behave like operating panels: bordered cards with mono labels, metric-display headers (giant numbers + tiny labels), cited-source mono footers, schematic diagrams instead of decorative imagery.

The visual move is **information rendered as instrumentation, not as marketing copy**.

## When to reach for it

- Brand voice contains "technical," "instrument-panel," "documentary-precise," "infrastructure-grade," "receipt-driven," or adjacent attributes
- Display typography is slab-serif (IBM Plex Serif, Roboto Slab) or geometric-sans-with-mono-accent
- Buyer is a senior engineering or product leader who reads dashboards daily
- Adjacency target is Linear, Stripe Press, Anthropic, Resend, Cloudflare blog
- The content itself is metric-shaped (counts, durations, status, citations)

## When NOT to reach for it

- Voice is energetic, playful, or consumer-facing
- Buyer is non-technical (marketing leader, sales VP, executive sponsor without engineering background)
- Content is narrative or emotional (founder story, manifesto, mission)
- Display typography is condensed, script, or display-decorative

## Required brand-kit constraints

- Surfaces: deep near-black background (#08–#12 range), low-saturation card surfaces
- Accent: single saturated accent color used for "live" elements (data values, mono labels, indicator strips)
- Mono font: required. The signature reads through the mono font on metadata.
- Display font: must be confident, capable of carrying both heading and numeric metric display

## Reference implementation pattern

Three component shapes carry the signature:

### 1. Metric readout card

```html
<article class="readout-card">
  <header class="readout-card__header">
    <span class="readout-card__num">01</span>
    <h3 class="readout-card__title">Card title</h3>
  </header>
  <p class="readout-card__body">Body content.</p>
  <p class="readout-card__inset">
    <span class="readout-card__inset-label">Reach for it when</span>
    Inset clarification.
  </p>
  <footer class="readout-card__footer">
    <span class="meta-label">source</span> Citation.
  </footer>
</article>
```

```css
.readout-card {
  background: var(--color-card);
  border: 1px solid var(--color-border-subtle);
  border-radius: 0.375rem;
  position: relative;
  overflow: hidden;
}
.readout-card::before {
  content: "";
  position: absolute; inset: 0 auto 0 0; width: 3px;
  background: linear-gradient(180deg, var(--color-accent), var(--color-secondary));
  opacity: 0.6;
}
.readout-card__num { font-family: var(--font-mono); color: var(--color-accent); font-size: 0.75rem; letter-spacing: 0.08em; }
.readout-card__inset { border-left: 2px solid var(--color-border); padding-left: 0.75rem; color: var(--color-fg-muted); }
.readout-card__inset-label { display: block; font-family: var(--font-mono); color: var(--color-accent); font-size: 0.65rem; letter-spacing: 0.08em; text-transform: uppercase; }
.readout-card__footer .meta-label { font-family: var(--font-mono); color: var(--color-fg-faint); font-size: 0.65rem; text-transform: uppercase; letter-spacing: 0.08em; }
```

### 2. Metric display header

```html
<div class="metric-display">
  <span class="metric-display__value">270+</span>
  <span class="metric-display__label">Signal Dispatch pieces · 308 commits · 8 streams</span>
</div>
```

The display font carries the giant number; mono carries the explanatory label. The eye reads the number first; the label is the receipt.

### 3. Cited footer

A `meta-row` pattern that closes every claim with a citation in mono. Repeats across cards, sections, and pages. This is the receipt-driven voice rendered visually.

## Examples in the wild

- **Linear's roadmap pages** — every claim closes with a status pill in mono
- **Stripe Press book pages** — chapter numbers in mono, body in serif
- **Cloudflare blog** — terminal-bordered code blocks recur as the signature, even when not inside a code section
- **Anthropic research papers** — figure captions in mono, body in serif, citations footnoted in mono

## Anti-patterns

- **Decorative mono.** Using JetBrains Mono on body text "for technical feel" — the signature is about *role separation*, not aesthetic overlay. Mono is reserved for metadata, citations, labels, and values.
- **Skeuomorphic terminal frame.** Wrapping the whole page in a fake terminal window with traffic-light buttons. The signature is *instrument*, not *retro nostalgia*.
- **Random metric callouts.** Pulling big numbers out of context for visual interest. Every metric display must reference a real, citable value. The signature dies the moment a reader catches a fake number.
- **Mixed with editorial-italic.** These two signatures don't co-exist on the same page; the registers fight.

## TNA control

This is TNA's chosen signature.

| TNA page | How it carries the signature |
|---|---|
| `/` (home) | Engagement-shape readout cards, founder-readout row, work-stripe with mono stack labels, closing thesis with `meta-row` |
| `/how-we-ai` | Pillars as numbered readout cards with cyan-corner indicator stripe; "Reach for it when" inset is the canonical readout pattern |
| `/services` | Diagnose / Build / Embed as readout cards with pill time-boxes and `meta-row` price-note footer |
| `/work` | Case-study readouts with stack-pill headers, cited-source mono footers, architecture diagrams inline |
| `/evidence` | The pure form — a data-table that IS the instrument-readout |
| `/founders` | Receipt-list footer of each bio card uses the signature; bio body content does NOT (different register) |
