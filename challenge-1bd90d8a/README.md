# Scientific Figure Lab

A Skill for **creating and editing publication-ready scientific data figures** and
for keeping every visual glyph traceable to its source. It covers both value charts
(bar / grouped bar / line / scatter / box) and layered schematic / mechanism /
flow figures.

## What it does

1. **Data → glyph mapping, explained.** Value charts are rendered from a JSON spec
   and every bar / point / box gets a stable `glyph:<series>:<category>` id; a
   `mapping.json` then pins that id to the source field and row. The `value_source`
   is read from an **independent** `source.records` transcription — not copied from
   the plotted value — so a reviewer can round-trip each glyph back to the data and
   catch transcription errors (see `coverage.mismatched`).
2. **Schematic / mechanism figures, editable.** `draw_schematic.py` draws nodes,
   edges, compartments and free annotations as editable SVG groups, each carrying
   its source locator in `mapping.json`.
3. **Fixed six-point annotation check.** Scientific entities, spatial relations,
   data encoding, legend & labels, editable source, export formats (see
   `references/annotation_checklist.md`). The legend is auto-aligned to the data
   series and verified against the source records (`legend_report.aligned`);
   error-bar semantics and sample size are read from the data and rendered into
   the figure caption, with an `error_semantics` report in
   `annotation_report.json` that flags an unspecified error type, a missing `n`,
   or a negative error value — never left ambiguous. Axis tick / unit magnitude is
   also verified: `annotation_report.axis_report` reports the data range next to the
   declared unit and sets `covered=false` + `clipped_glyphs` (and
   `data_encoding=failed`) when a glyph or its error bar falls outside the drawn
   y-limits, or when a log axis would hide non-positive data. Significance markers
   are anchored and their threshold declared (`significance_report`). Scientific
   entity names are declared in the spec `entities` list and verified byte-exact
   (`scientific_entities_report`): a case/punctuation variant or an absent name
   sets `scientific_entities=failed` instead of a vacuous pass. Spatial relations
   are measured, not assumed: after a real canvas draw the renderer reports
   `spatial_relations_report` with any tick label / axis label / legend (chart) or
   node / edge / group / annotation label / title (schematic) that is clipped at
   the canvas edge (`clipped_labels`) or overlaps another label
   (`overlapping_labels`), setting `spatial_relations=failed`.
4. **Editable + export triple.** Every figure ships `figure.svg` (editable, text
   kept as text), `figure.png` (300 dpi) and `figure.pdf` (fonts embedded), plus
   `annotation_report.json`.
5. **Reusable journal style config.** Add a `style` block to the spec — a named
   template (`generic` / `nature` / `science` / `cell` / `pnas`) plus per-case
   overrides for font size, line width, colour palette, legend position, spines and
   dpi — and the renderer applies it and proves "declared == applied" in
   `annotation_report.style_report` (an unknown template or unrecognized style key
   is flagged, never silently ignored). See `references/style_templates.md`.

## When to use

- "Draw a bar/line/scatter/box figure from this table."
- "Re-draw / restyle / re-annotate this scientific figure."
- "Make an editable schematic of this pathway/mechanism."

Not for: statistical-method selection or significance computation (a separate
concern); this Skill renders and validates, it does not invent statistics.

## Usage

The platform runs this Skill per fixed case; the working directory inside the
harness is `/app/work` and outputs belong in `/app/output`.

Value chart:

```bash
python3 scripts/figure_tool.py --spec /app/work/case_spec.json --out /app/output
```

Schematic:

```bash
python3 scripts/draw_schematic.py --spec /app/work/case_spec.json --out /app/output
```

See `examples/example_usecase.md` for a full spec and the expected outputs
(the example is synthetic and is **not** an official case answer).

## Requirements & install

- Python 3.10+, `matplotlib` and `numpy` (the `scientific-python` tool listed in
  `environment/resources.yaml`). No other runtime dependency.
- A CJK font (e.g. Noto Sans CJK SC) is recommended for Chinese labels; the tools
  auto-detect a CJK font and fall back gracefully, recording the choice.

## Outputs

| file | role |
|---|---|
| `figure.svg` | editable vector source |
| `figure.png` | 300 dpi raster preview |
| `figure.pdf` | vector export with embedded fonts |
| `mapping.json` | bidirectional glyph ↔ source mapping |
| `annotation_report.json` | six-checkpoint self-report |

## Source binding (honest traceability)

Value charts bind each glyph to an independent source cell via the spec's
`source.records` list:

```json
"source": {
  "file": "source.csv",
  "records": [
    {"series": "control", "category": "p53", "value": 0.0,
     "error": 0.05, "field": "log2fc", "row": "Table1|r2|c2"}
  ]
}
```

`mapping.json.coverage` reports, honestly:

- `mapped` — glyphs bound to a real source record;
- `total`  — all rendered glyphs;
- `mismatched` — glyphs whose plotted value disagrees with the source record
  (`data_encoding` is marked `failed` in the annotation report);
- `unverified` — glyphs with no source record (never claimed as traceable).

## Limits & failure handling

- If a source column is missing or a cell is empty, the Skill skips that glyph and
  records it in `result.json.uncertainty` instead of zero-filling.
- If a plotted value disagrees with the transcribed source, the renderer flags a
  `mismatch` and marks `data_encoding` failed rather than silently passing.
- If a glyph or its error bar falls outside the drawn y-limits (e.g. a fixed
  `ylim` clips a tall bar), or a log axis is asked to show non-positive data, the
  renderer records it in `annotation_report.axis_report` and marks
  `data_encoding` failed instead of silently producing a wrong figure.
- If a declared scientific entity is misspelled (case/punctuation variant) or
  missing from the figure labels, the renderer records it in
  `annotation_report.scientific_entities_report` and marks
  `scientific_entities` failed instead of silently passing.
- If a tick label / axis label / legend (chart) or a node / edge / group /
  annotation label / title (schematic) is clipped at the canvas edge or overlaps
  another label, the renderer records it in
  `annotation_report.spatial_relations_report` and marks `spatial_relations`
  failed instead of silently passing.
- If no CJK font is found, the renderer keeps the CJK string editable in the SVG
  and records which glyphs are uncovered in `annotation_report.notes` (PNG/PDF
  preview may show fallback glyphs); labels can then be transliterated with the CJK
  preserved in `mapping.json`.
- A `partial` `result.json` that lists exactly what is missing beats a fabricated
  `complete` one.

## Self-check

After rendering, confirm: `figure.svg` is non-empty XML with `<text>` elements,
`figure.png` starts with PNG magic bytes and has the right pixel size
(width_in×300, height_in×300), `figure.pdf` starts with `%PDF`, and
`mapping.json.coverage` shows `mapped == total`, `mismatched == 0`,
`unverified == 0` for a fully-sourced case.