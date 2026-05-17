# Signature support pattern: schematic-diagram

## Definition

Hand-drafted SVG diagrams in a deliberately constrained drafting style — thin strokes, mono labels, schematic boxes-and-lines, no decoration, no color flourish. The diagram reads as a *blueprint* or *circuit schematic*, not a "modern infographic."

This is a *supporting pattern* to a chosen signature, not a signature on its own. It pairs with `instrument-readout` (most commonly), and can pair with `editorial-italic` in publishing contexts.

## When to reach for it

- Case studies that have a meaningful architecture
- Methodology pages that describe a pipeline or flow
- Founder pages that describe collaboration patterns (e.g., lane-ownership)
- Anywhere prose is currently doing the work of a diagram

## When NOT to reach for it

- The diagram exists for decorative reasons — fill with imagery instead
- The system being diagrammed isn't worth understanding in detail — cut the section instead
- The signature is `gradient-mesh` or other non-technical move — schematic-diagram will fight the signature

## Drafting constraints

- **Stroke**: 1.5px, single color (border color from brand-kit, occasionally accent for highlighted edges)
- **Type**: mono only (labels) and display only (titles). No body font in diagrams.
- **Boxes**: rounded-rectangle at 4–6px radius, 1.5px stroke, transparent fill
- **Arrows**: thin line + small filled triangle head (8x8px). No curved arrows; only orthogonal or 45°.
- **Color use**: monochrome by default. Single accent stroke per diagram for the "load-bearing edge." Mint for verified state. Amber for warning state. Never more than 2 accent colors per diagram.
- **Spacing**: generous. Whitespace > 50% of the diagram bounding box.
- **Labels**: above or to the right of the entity they label, never inside. Short labels — under 4 words ideally.

## Reference implementation

```html
<svg viewBox="0 0 800 240" role="img" aria-label="Recon to Handoff pipeline">
  <g font-family="var(--font-mono)" font-size="11" fill="var(--color-fg-muted)" stroke="var(--color-border)" stroke-width="1.5">
    <!-- Stage boxes -->
    <rect x="20"  y="80" width="120" height="60" rx="5" fill="none" />
    <rect x="180" y="80" width="120" height="60" rx="5" fill="none" />
    <rect x="340" y="80" width="120" height="60" rx="5" fill="none" />
    <rect x="500" y="80" width="120" height="60" rx="5" fill="none" />
    <rect x="660" y="80" width="120" height="60" rx="5" fill="none" />

    <!-- Stage labels -->
    <text x="80"  y="115" text-anchor="middle" font-family="var(--font-display)" fill="var(--color-fg)" font-size="14">Recon</text>
    <text x="240" y="115" text-anchor="middle" font-family="var(--font-display)" fill="var(--color-fg)" font-size="14">Diagnose</text>
    <text x="400" y="115" text-anchor="middle" font-family="var(--font-display)" fill="var(--color-fg)" font-size="14">Prescribe</text>
    <text x="560" y="115" text-anchor="middle" font-family="var(--font-display)" fill="var(--color-fg)" font-size="14">Build</text>
    <text x="720" y="115" text-anchor="middle" font-family="var(--font-display)" fill="var(--color-fg)" font-size="14">Handoff</text>

    <!-- Output labels (above) -->
    <text x="80"  y="60" text-anchor="middle">current state</text>
    <text x="240" y="60" text-anchor="middle">named blocker</text>
    <text x="400" y="60" text-anchor="middle">scoped plan</text>
    <text x="560" y="60" text-anchor="middle">deployed artifact</text>
    <text x="720" y="60" text-anchor="middle">trained owner</text>

    <!-- Connectors -->
    <g stroke="var(--color-accent)" fill="var(--color-accent)">
      <line x1="140" y1="110" x2="172" y2="110" />
      <polygon points="172,106 180,110 172,114" />
      <line x1="300" y1="110" x2="332" y2="110" />
      <polygon points="332,106 340,110 332,114" />
      <line x1="460" y1="110" x2="492" y2="110" />
      <polygon points="492,106 500,110 492,114" />
      <line x1="620" y1="110" x2="652" y2="110" />
      <polygon points="652,106 660,110 652,114" />
    </g>
  </g>
</svg>
```

The same drafting language scales to:
- Lane-ownership diagrams (2 actors, shared substrate, asymmetric commit-count edge)
- Architecture diagrams (per case study — Cloudflare Worker + Codemode sandbox, Supabase RLS + auth modes, etc.)
- Methodology pipeline (Recon → Diagnose → Prescribe → Build → Iterate → Handoff)

## TNA control

| TNA page | Diagram |
|---|---|
| `/how-we-ai` | Recon→Handoff pipeline (the canonical example above) |
| `/founders` | Lane-ownership diagram showing Travis architect-owns + Nino lead-implements relationship, with the 9/19 commit count as edge weights |
| `/work` (Rally HQ) | Three-auth-mode diagram showing magic-token / PIN / session each routing to RLS policy |
| `/work` (ask-bc) | Hybrid Next.js + CF Worker architecture with Codemode sandbox |
| `/work` (AI Hive) | Three-substrate-primitives diagram (Blackboard + MCP tools + Constitution files) |
| `/work` (QuantifAi) | Pluggable auth toggle showing the AUTH_PROVIDER env var routing |

Each diagram justifies its existence by replacing a paragraph of prose with something faster to read and harder to fake.

## Anti-patterns

- **Lucidchart aesthetic** — drop shadows, gradient fills, glossy 3D effects. The signature dies. Strip all of these.
- **Animated diagrams** — unless the animation reveals information that a static diagram cannot (sequence ordering, system state changes). Motion for motion's sake reduces credibility.
- **Generated diagrams** — AI image models cannot produce schematic-diagram correctly because the constraint set (1.5px stroke, mono labels, no decoration) is too narrow for statistical generation. Hand-draft as inline SVG.
