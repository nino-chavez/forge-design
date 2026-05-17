# forge-design — Agent Instructions

## What this directory is

A knowledge artifact for the visual identity layer of the forge-family. Read this file first when invoked against this directory.

## Operating rules

1. **No new pattern enters the library without a real reference implementation.** Every `signatures/*.md`, `compositions/*.md`, etc. must include working HTML/CSS/SVG that demonstrates the pattern. Theory without implementation is rejected.

2. **Every pattern justifies itself against a control case.** Right now the control is TNA (`tools/forge-design/tna-control/`). When a second brand application exists, the requirement becomes: pattern must serve at least one shipped reference implementation. Speculative patterns are rejected.

3. **Signatures are load-bearing. Pick exactly one per brand.** A signature is the single repeatable visual move that becomes the brand. Two signatures dilute each other. Subordinate moves use compositions, not additional signatures.

4. **Compositions inherit from the signature.** A composition is a page-layout pattern that expresses the signature in a specific shape (hero, content row, footer, etc.). If a composition contradicts the signature, the composition is wrong.

5. **Imagery, motion, and iconography are subordinate to the signature.** They reinforce it; they do not introduce competing aesthetics. If the signature is "instrument-readout," the iconography is schematic-mono-line, not filled-humanist.

6. **Do not add tokens to the brand-kit from this directory.** Token decisions belong in forge-brand. If forge-design surfaces a token need (e.g., a new gradient stop), the fix is to extend forge-brand's schema, not encode the value in a forge-design file.

7. **Follow the forge-site authoring style.** Each pattern file has: definition, when to reach for it, when not to, reference implementation, examples in the wild, anti-patterns. Same shape as forge-site's archetype and module files.

## Stage entry points

When asked to "run forge-design for X":
1. Read `playbook/1-recon.md` to scope the audit
2. Read `playbook/2-signature.md` and pick from `signatures/`
3. Read `playbook/3-compose.md` and pull from `compositions/`
4. Read `playbook/4-realize.md` and produce reference implementation
5. Read `playbook/5-handoff.md` and ship design system docs

## TNA control mapping

The active control case is TNA (`Signal-x-Studio-LLC/tna`). Every pattern added during the TNA build must update `tna-control/control-mapping.md` with which TNA page/section it serves.

## What to refuse

- Adding a signature without a reference implementation.
- Adding a composition that doesn't trace to the chosen signature.
- Encoding a JSON contract field in any forge-design file — those belong in forge-brand.
- Producing a pattern speculatively because "an agency might want it." Speculative work bloats the library and dilutes the discipline.
- Building runtime code in this directory. forge-design is markdown + reference implementations only.
