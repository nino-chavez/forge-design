# Composition: hero-with-receipts

## Definition

A hero section pattern that pairs a single declarative headline with a row of mono "receipt pills" that quantify the claim. The pills read as instrument-panel status indicators below the headline, replacing the standard SaaS-hero pattern of (headline + subhead + two CTAs + product screenshot).

## When to reach for it

- Page is the brand's primary surface (home, top-of-funnel)
- The headline carries a single concept worth single-italicizing
- The brand has 3–4 quantifiable receipts that anchor the claim
- Hero imagery is intentionally absent or restrained to a single background texture

## When NOT to reach for it

- Page is functional (settings, signup, pricing detail)
- The brand cannot supply real numbers for the receipt pills — fake pills destroy the signature
- The hero must accommodate a product screenshot or demo video

## Structure

1. **Eyebrow** — mono uppercase tag, accent color
2. **Headline** — 2–3 lines of slab-display, mixing weight 500 italic accent for the load-bearing concept against weight 600 roman for the rest
3. **Body** — single paragraph of supporting prose, 1.0625rem, muted color
4. **Receipt pills** — 3–4 mono pills with quantified claims; first pill uses accent color, second uses secondary, third+ are muted

Optional: full-bleed scan-line texture behind the section. The texture must be low-contrast (under 10% lightness variance) — it is a *trace*, not an image.

## Reference implementation

```html
<section class="hero">
  <p class="eyebrow accent">Practitioner agency · enterprise AI adoption</p>
  <h1 class="hero__headline">
    We ship your<br/>
    <em class="hero__emphasis">AI adoption</em>,<br/>
    <span class="hero__muted">not your AI capability.</span>
  </h1>
  <p class="hero__body">
    Capability is "we built you a chatbot." Adoption is your team operating differently 90 days from now — and the change surviving the next quarterly planning cycle.
  </p>
  <div class="hero__receipts">
    <span class="pill accent">3 named operators</span>
    <span class="pill violet">6 published POV pillars</span>
    <span class="pill">4 shipped case studies</span>
  </div>
</section>
```

```css
.hero {
  position: relative;
  padding: 4rem 0 5rem;
}
.hero::before {
  content: "";
  position: absolute; inset: 0;
  background-image: repeating-linear-gradient(
    0deg,
    transparent 0px,
    transparent 3px,
    rgba(0, 212, 255, 0.012) 3px,
    rgba(0, 212, 255, 0.012) 4px
  );
  pointer-events: none;
  z-index: 0;
}
.hero > * { position: relative; z-index: 1; }

.hero__headline {
  font-family: var(--font-display);
  font-size: clamp(2.25rem, 6vw, 3.5rem);
  line-height: 1.1;
  letter-spacing: -0.022em;
  font-weight: 600;
  color: var(--color-fg);
  margin: 1.25rem 0 1.75rem;
}
.hero__emphasis {
  font-style: italic;
  font-weight: 500;
  color: var(--color-accent);
}
.hero__muted { color: var(--color-fg-muted); }
.hero__body {
  font-size: 1.0625rem;
  line-height: 1.7;
  color: var(--color-fg-muted);
  max-width: 36rem;
}
.hero__receipts {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-top: 1.75rem;
}
```

The scan-line `::before` overlay is the *trace* — it adds visual texture without imagery. It is 1.2% opacity cyan repeating at 4px intervals. At normal viewing distance, it reads as paper-weight texture, not as visible lines.

## Anti-patterns

- **Hero with stock background photography.** Defaults the signature toward marketing-hero, not instrument-readout.
- **Receipt pills with vague claims.** "Industry-leading", "trusted by hundreds" — these are the opposite of the signature. Pills must contain *real numbers*.
- **Two CTAs in the hero.** "Get started · Learn more" reads as SaaS marketing, not as agency. The hero closes with receipts; the CTAs (if any) live in a separate closing composition.
- **Italic on a functional noun.** "We ship your *AI adoption*" italicizes the concept (adoption is what we sell). "We ship your *AI* adoption" would italicize a category and reveal nothing.

## TNA control

Used on `/`, `/services`, `/founders`, `/work`, `/evidence`, `/how-we-ai`. The italic emphasis is present on `/` only; other pages use a functional headline.
