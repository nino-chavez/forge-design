# Composition: signature-readout-row

## Definition

A row of 2–4 readout cards that carry the brand's signature treatment in its most concentrated form. Each card combines a slab-display name, mono pill metadata, body prose, and (optional) mono footer. Used as the *second composition* on landing pages because it immediately establishes the signature without requiring scroll.

This is the canonical surface of the `instrument-readout` signature.

## When to reach for it

- Page needs 3 parallel offerings (engagement shapes, service tiers, product features) displayed at equal weight
- Brand uses the `instrument-readout` signature
- Content is structured: each card has the same fields (time-box, price, signal, work)

## When NOT to reach for it

- Cards have unequal weight (one is primary, two are supporting) — use asymmetric grid instead
- Cards exceed 4 — collapse to a stacked list, or split into two rows with a divider
- Content is narrative — readout cards strip narrative

## Structure per card

1. **Header row**: name (slab-display, weight 700) on the left + 1–2 mono pills on the right
2. **Buyer-signal quote** (optional): italic body in left-border inset, muted color
3. **Work description**: 1 paragraph, body font, soft color
4. **Fixed deliverables**: mono ▸ bulleted list, body color
5. **Footer**: meta-row with "price note" or "exit shape" label in mono

The card has a left-edge gradient indicator (cyan→violet, 3px wide, 60% opacity) that runs the full height. This is the `indicator-card` pattern — the *single* unmistakable mark of the instrument-readout signature.

## Reference implementation

```html
<section class="readout-row">
  <p class="eyebrow">Three engagement shapes</p>
  <div class="readout-row__grid">
    <article class="readout-card">
      <header class="readout-card__header">
        <h3 class="readout-card__name">Diagnose</h3>
        <div class="readout-card__pills">
          <span class="pill accent">2–4 weeks</span>
          <span class="pill">Fixed bid</span>
        </div>
      </header>
      <p class="readout-card__signal">Buyer signal: "We bought tools, nothing stuck."</p>
      <p class="readout-card__body">Compressed big-blueprint Stage 1 + 2…</p>
      <ul class="readout-card__list">
        <li><span class="mark">▸</span> Adoption diagnostic</li>
        <li><span class="mark">▸</span> Initiative scorecard</li>
        <li><span class="mark">▸</span> 90-day plan</li>
      </ul>
      <footer class="readout-card__footer">
        <span class="meta-label">price note</span> Buyer gets artifacts even without Build.
      </footer>
    </article>
    <!-- repeat for Build, Embed -->
  </div>
</section>
```

```css
.readout-row__grid { display: grid; gap: 1rem; }

.readout-card {
  position: relative;
  background: var(--color-card);
  border: 1px solid var(--color-border-subtle);
  border-radius: 0.5rem;
  padding: 1.5rem 1.75rem 1.5rem 2rem;
  overflow: hidden;
}
.readout-card::before {
  content: "";
  position: absolute; inset: 0 auto 0 0; width: 3px;
  background: linear-gradient(180deg, var(--color-accent), var(--color-secondary));
  opacity: 0.6;
}

.readout-card__header {
  display: flex; justify-content: space-between; align-items: baseline;
  flex-wrap: wrap; gap: 0.75rem; margin-bottom: 1rem;
}
.readout-card__name {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 1.5rem;
  letter-spacing: -0.015em;
  color: var(--color-fg);
}
.readout-card__pills { display: flex; gap: 0.5rem; flex-wrap: wrap; }

.readout-card__signal {
  font-style: italic;
  color: var(--color-fg-muted);
  border-left: 2px solid var(--color-border);
  padding: 0.1rem 0 0.1rem 0.75rem;
  margin-bottom: 1rem;
  font-size: 0.875rem;
}
.readout-card__body { font-size: 0.875rem; color: var(--color-fg-soft); line-height: 1.7; margin-bottom: 1.25rem; }
.readout-card__list { list-style: none; padding: 0; margin: 0 0 1.25rem; }
.readout-card__list li { display: flex; gap: 0.75rem; font-size: 0.875rem; color: var(--color-fg-soft); margin-bottom: 0.5rem; line-height: 1.55; }
.readout-card__list .mark { color: var(--color-accent); font-family: var(--font-mono); font-size: 0.75rem; padding-top: 0.2rem; }

.readout-card__footer {
  font-family: var(--font-mono);
  font-size: 0.75rem;
  color: var(--color-fg-subtle);
  padding-top: 0.875rem;
  border-top: 1px solid var(--color-border-subtle);
}
.readout-card__footer .meta-label {
  color: var(--color-fg-faint);
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-size: 0.65rem;
  margin-right: 0.25rem;
}
```

## Anti-patterns

- **Indicator stripe used as decorative color block.** The stripe is the signature's mark — using it on every card on every page dilutes the move. Reserve for readout cards specifically.
- **Mixed card sizes in a row.** Readout cards in a row must be equal weight. Asymmetric weighting (one large + two small) is a different composition.
- **Hover entrance animations.** Subtle hover-lift (-2px + glow shadow) is the only acceptable motion. Entrance animations on scroll are off-pattern for readout-row.

## TNA control

Used on `/` (three engagement shapes), `/services` (three engagement shapes, larger format with deliverable detail), `/how-we-ai` (six pillar readouts, numbered variant).
