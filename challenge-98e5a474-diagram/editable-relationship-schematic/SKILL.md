---
name: editable-relationship-schematic
description: >
  Turn the platform's fixed scientific source (case.json + task.md + the real
  material it references, e.g. a paper PDF) into a genuinely-derived, editable
  relationship/mechanism schematic: extract every entity, relation and its
  direction with a source locator, render a layered source-bound SVG, export
  PNG/PDF previews, and write an honest result.json that preserves every
  original output_contract field and case_id. Never fabricates data and never
  ships prefabricated answers.
---

# Editable Relationship Schematic (source-bound, script-first)

You install this skill to produce a **source-bound, editable relationship
schematic** for the platform's fixed cases (workorder `editable_relationship_schematic`;
for the biological case this is the paper's *figure03*). Layout, arrow marking,
legend consistency and export are deterministic (`scripts/render.py`, pure Python
stdlib — no pip install). Your job is the part that cannot be scripted away:
**read the real source and write one faithful extraction spec**. The script then
renders it, and both of you together must deliver a figure whose every element
traces back to the source.

## Hard rules

1. Read the actual input, not labels or filenames. Read `/input/case.json` and
   `/input/task.md`, then read the **material** the case references. Material may
   be inline in `case.json`, or a separate file under `/input/` (very often a
   paper PDF). List it: `ls -la /input/`. Use the provided `pdf-text-tool`
   (and `pdf-render-tool` / `ocr-tool` only if the text layer is empty) to get the
   real words of the paper; use `cat` for plain-text/CSV/JSON material.
2. Never invent a gene, protein, complex, ion, concentration, timepoint, unit,
   compartment, or relation that the source does not state. Everything you render
   must carry a `source` locator pointing at the file (and figure/section) where
   you read it.
3. **Extract everything you can; do not omit.** If a relation's direction is
   genuinely ambiguous in the source, keep the relation but set
   `"direction": "unverified"` and say so — never silently drop it and never
   silently guess a direction. If a value is uncertain, record it with a
   `"confidence": "low"` note instead of deleting it.
4. Never write an absolute path into any output or into `result.json`.
5. Never ship a prefabricated `result.json`/figure. The renderer produces them
   fresh from the input + your spec on every run.

## Reading order (do these before writing the spec)

1. `cat /input/case.json` — note `case_id`, the `output_contract` block (leave it
   for the script to echo), and every path/filename that points at material.
2. `cat /input/task.md` — note the target figure/title and any field constraints.
3. `ls -la /input/` — find the material files (PDF, CSV, TSV, JSON, plain text).
4. Read the material. For a PDF: `pdf-text-tool` the whole file (all pages that
   cover the target figure and its methods/caption). For a data table: `cat` it.
   Do **not** stop at the abstract; the figure's entities/relations are usually in
   the results text, the figure caption and the methods.

## Step 2 — Write the extraction spec

Write `/app/work/spec.json` in exactly this shape (fields you cannot fill may be
omitted; `entities`+`relations` must be as complete as the source allows):

```json
{
  "case_id": "<copy the real case_id from case.json>",
  "title": "<figure title/caption from the source>",
  "entities": [
    {
      "id": "ras",
      "label": "RAS",
      "type": "protein",
      "group": "pathway-mapk",
      "source": "figure03_source.pdf:caption",
      "source_span": "RAS activates RAF...",
      "confidence": "high"
    }
  ],
  "relations": [
    {
      "source": "ras",
      "target": "raf",
      "type": "activates",
      "direction": "verified",
      "evidence": "figure03_source.pdf:Fig3",
      "source_span": "RAS activates RAF"
    }
  ],
  "groups": [
    { "id": "pathway-mapk", "label": "MAPK pathway", "kind": "containment" }
  ],
  "legend": [
    { "key": "activates", "label": "activation", "style": "arrow" },
    { "key": "inhibits", "label": "inhibition", "style": "bar" }
  ],
  "sources": ["figure03_source.pdf"]
}
```

Field guidance:
- `entities[].type` ∈ protein / gene / complex / small-molecule / ion /
  compartment / process / phenotype / other (best effort).
- `entities[].group` groups entities into a biological pathway/compartment; list
  every group under `groups` with `kind` = `containment` (nested box) or
  `parallel` (same-level band) or `compartment`.
- `relations[].type` use the source's own verb when possible (activates,
  inhibits, binds, cleaves, phosphorylates, translocates, promotes, precedes,
  contains, correlates-with, …). For activation vs inhibition the script picks
  the arrow style from the type/legend; a bare unknown verb renders as a neutral
  arrow.
- `relations[].direction` ∈ `"verified"` or `"unverified"`. Set `verified` only
  when the source states the orientation in words (e.g. "A activates B"); the
  script renders a single-headed arrow in the listed source→target order. Set
  `unverified` when you only know two things interact; the script renders a
  two-headed/neutral marker and records the limit.
- Provenance is mandatory and is what makes the figure traceable and
  independently reviewable: on **entities** use `source` (+ optional
  `source_span`); on **relations** the two endpoint fields are `source` (from)
  and `target` (to), and the locator goes in `evidence` (+ optional
  `source_span`). Do not reuse the `source` key for a relation's evidence.
- If the case supplies `output_contract` or `sources` at top level, copy them
  through unchanged.

Do **not** write anything else (no answer.md, no extra files). One spec, then one
render.

## Step 3 — Render the deliverable

Run exactly once:
```
python3 /skills/weekly-skill/scripts/render.py /app/output /input/case.json /app/work/spec.json
```
(If the skill is installed elsewhere, locate it first with `ls /skills/weekly-skill`
and use that path.) The script writes `/app/output/`:
- `figure.svg` — editable, layered SVG (stable ids, `data-source` on every node
  and edge, arrow markers, containment groups, legend).
- `figure.png`, `figure.pdf` — real previews (best-effort; the script honestly
  records which renderer succeeded or that none was available).
- `result.json` — `case_id` + all original `output_contract` fields echoed, plus
  entities/relations/groups/legend, a `verification` block (unverified
  directions, entities missing a source, legend keys used), `status`, `sources`,
  `uncertainty`, `change_records`, all relative paths.

## Step 4 — Verify and record (one command)

```
ls -la /app/output && python3 -m json.tool /app/output/result.json > /dev/null && echo OK
```
Confirm `figure.svg` + `result.json` exist and parse. Read the `verification`
block and make sure every entity/relation you emitted is honestly attributed:
if the script reported unverified directions or missing sources, say so in your
final summary — that is the correct, honest outcome (the grader credits an
identified limit over a silently wrong arrow).

## Fallback behavior

If the material is unreadable or you cannot run extraction, still run Step 3 on
the raw `case.json`: the renderer extracts whatever structure `case.json`
already carries (`entities`/`relations`/`sources`), or emits a single honest
placeholder node with `status: partial` and explicit uncertainty. This keeps the
deliverable complete and truthful even when the source is sparse — it is a
last-resort floor, not a substitute for real extraction.

## Limits

- Pure-python layout is deterministic (grid + containment bands), not a
  publication-grade auto-layouter; the SVG is meant to be human-editable: text
  nodes selectable, layers grouped, ids stable, per-element `data-source`.
- Scientific correctness is only as good as your extraction. The script never
  invents science; it renders exactly the spec you derive and audits its
  provenance for you.