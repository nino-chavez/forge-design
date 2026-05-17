# Composition: schematic-pipeline-diagram

## Definition

A full-width inline SVG diagram showing a multi-stage process as a horizontal sequence of bordered boxes connected by accent-color arrows. Each stage has a slab-display title centered in the box, with a mono output label above. Used to replace prose descriptions of a pipeline or process.

The diagram IS the content. There is no decorative version of this composition.

## When to reach for it

- The page describes a process with 4–7 stages
- Each stage has a clear input/output
- Prose alone would require 3+ paragraphs to describe what the diagram shows in a glance

## When NOT to reach for it

- Process has fewer than 3 stages (overkill) or more than 8 (overflows)
- Stages are not strictly sequential (use a node-and-edge graph instead)
- The page is functional and doesn't need to teach the process

## Reference implementation

```html
<figure class="pipeline-figure">
  <svg viewBox="0 0 860 240" role="img" aria-label="Recon to Handoff pipeline" class="pipeline-svg">
    <defs>
      <marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 0 L 10 5 L 0 10 z" fill="var(--color-accent)" />
      </marker>
    </defs>
    <g font-family="var(--font-mono)" font-size="10" fill="var(--color-fg-muted)" stroke="var(--color-border)" stroke-width="1.5">
      <rect x="20"  y="90" width="120" height="60" rx="5" fill="none" />
      <rect x="170" y="90" width="120" height="60" rx="5" fill="none" />
      <rect x="320" y="90" width="120" height="60" rx="5" fill="none" />
      <rect x="470" y="90" width="120" height="60" rx="5" fill="none" />
      <rect x="620" y="90" width="120" height="60" rx="5" fill="none" />
      <rect x="770" y="90" width="80"  height="60" rx="5" fill="none" />
      <text x="80"  y="125" text-anchor="middle" font-family="var(--font-display)" font-size="14" fill="var(--color-fg)" stroke="none">Recon</text>
      <text x="230" y="125" text-anchor="middle" font-family="var(--font-display)" font-size="14" fill="var(--color-fg)" stroke="none">Diagnose</text>
      <text x="380" y="125" text-anchor="middle" font-family="var(--font-display)" font-size="14" fill="var(--color-fg)" stroke="none">Prescribe</text>
      <text x="530" y="125" text-anchor="middle" font-family="var(--font-display)" font-size="14" fill="var(--color-fg)" stroke="none">Build</text>
      <text x="680" y="125" text-anchor="middle" font-family="var(--font-display)" font-size="14" fill="var(--color-fg)" stroke="none">Iterate</text>
      <text x="810" y="125" text-anchor="middle" font-family="var(--font-display)" font-size="14" fill="var(--color-fg)" stroke="none">Handoff</text>
      <text x="80"  y="75" text-anchor="middle" stroke="none">current state</text>
      <text x="230" y="75" text-anchor="middle" stroke="none">named blocker</text>
      <text x="380" y="75" text-anchor="middle" stroke="none">scoped plan</text>
      <text x="530" y="75" text-anchor="middle" stroke="none">deployed artifact</text>
      <text x="680" y="75" text-anchor="middle" stroke="none">codified learnings</text>
      <text x="810" y="75" text-anchor="middle" stroke="none">trained owner</text>
    </g>
    <g stroke="var(--color-accent)" stroke-width="1.5" fill="none">
      <line x1="140" y1="120" x2="168" y2="120" marker-end="url(#arrow)" />
      <line x1="290" y1="120" x2="318" y2="120" marker-end="url(#arrow)" />
      <line x1="440" y1="120" x2="468" y2="120" marker-end="url(#arrow)" />
      <line x1="590" y1="120" x2="618" y2="120" marker-end="url(#arrow)" />
      <line x1="740" y1="120" x2="768" y2="120" marker-end="url(#arrow)" />
    </g>
  </svg>
  <figcaption class="pipeline-caption">
    <span class="meta-label">pipeline</span> Recon → Diagnose → Prescribe → Build → Iterate → Handoff. Adapted from big-blueprint.
  </figcaption>
</figure>
```

```css
.pipeline-figure {
  margin: 2.5rem 0;
  padding: 1.5rem;
  background: var(--color-surface);
  border: 1px solid var(--color-border-subtle);
  border-radius: 0.5rem;
}
.pipeline-svg { width: 100%; height: auto; display: block; }
.pipeline-caption {
  margin-top: 1rem;
  padding-top: 0.875rem;
  border-top: 1px solid var(--color-border-subtle);
  font-family: var(--font-mono);
  font-size: 0.75rem;
  color: var(--color-fg-muted);
}
.pipeline-caption .meta-label {
  color: var(--color-fg-faint);
  text-transform: uppercase;
  letter-spacing: 0.08em;
  margin-right: 0.4rem;
}
```

## Anti-patterns

- **Rounded arrows or curved connectors.** The signature is schematic; arrows are straight orthogonal lines only.
- **Gradient fills inside boxes.** Boxes are transparent with stroke only. Filling them reads as a flowchart, not a schematic.
- **Animated stages.** The diagram reads at a glance; animation slows it down and reduces credibility.
- **Decorative shadows.** No `box-shadow`, no `filter: drop-shadow`. The signature is austere drafting.

## TNA control

Used on `/how-we-ai` (the canonical pipeline). Variants on `/founders` (lane-ownership diagram, 2 actors + shared substrate) and `/work` (4 case-study architecture diagrams). All hand-drafted inline SVG; never AI-generated.
