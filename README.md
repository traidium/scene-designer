# Scene Designer — Location & Scene Still Design Skill (v0.2)

An AI-agent skill that designs **production-grade location and scene stills** for film production — and the localized edits that produce them. Built by reverse-engineering the prompts behind award-level location work: empty locations, stylized world sets, show-lighting spectacles, and multi-panel location reference sheets generated from grey blockout layouts.

The stills this skill writes are not final art. They are **binding references**: layout contracts, colour maps and light plans that later control video-generation prompts.

## Core philosophy

1. **The location exists before anything in it** — air, light state and wear are described before any object.
2. **Light is physics, not decoration** — every light names source, direction, falloff, pools, contact shadows and spill limits; the frame exposes for its hero highlight.
3. **One landmark per frame** — composition, thirds and the eye-path follow a single anchor.
4. **Materials named, scale anchored, counts exact** — "oak parquet", "as tall as a three-storey house", "exactly one cabin and one car".
5. **Style is two locked layers** — MATTER (what the world is made of) and OPTICS (lens character + film emulation), each named verbatim and reused word-for-word across a project.
6. **Negatives are scars** — every repeated model failure becomes one "MUST NOT" line; hero colours are hexed and their look-alikes banned.
7. **References are contracts** — every input gets USED FOR + NEVER TAKE; a blockout layout is binding: blocks become objects in exactly those places.
8. **Default world: empty** — no people, no readable text, "one continuous image", unless the brief explicitly breaks the rule.

## What's inside

| File | Purpose |
|------|---------|
| `SKILL.md` | Intake workflow (incl. Step 0: blockout-first), self-check, 7 output families (A–G) |
| `references/world-law.md` | Ontology blocks, never-miniature clause, signature motifs, wear levels |
| `references/light.md` | Single-source hierarchy, expose-for rule, pools and gaps, edit relighting |
| `references/framing.md` | Landmark rule, camera-as-body, empty-location wrapper, 360° sheets, edit structures, consuming the sheet before video |
| `references/material-scale.md` | Naming convention, scale anchors, counts, prop ledgers, the unmarked-object rule |
| `references/optics.md` | Lens-as-character, film-emulation blocks, guard lines |
| `references/blockout-pipeline.md` | The grey layout contract: blockout template, accent-colour ID rules, verification step |
| `references/failure-modes.md` | 16 observed failure → fix pairs (the scar library) |

## The seven families

- **A** — single empty-location still · **B** — stylized-world still (stop-motion / painted 3D) · **C** — show-lighting spectacle · **D** — localized edit · **E** — view-through-window edit · **F** — reverse-angle continuity · **G** — multi-panel location reference sheet (G1 = blockout stage, G2 = finished sheet)

## From layout to video reference

With no layout source the skill first generates a grey blockout sheet, then the finished 4-panel sheet. Before any video use, **slice the sheet into separate panel files** — the video model cannot read quadrants. Each sliced panel gets ONE exclusive role in the video prompt (geography/materials/fixed positions); its framing is never taken.

## License

MIT — see [LICENSE](LICENSE).

---

Created by Rezkino
