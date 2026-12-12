---
name: scientific-figure-lab
description: >
  Generate and edit publication-ready scientific data figures that are provably
  traceable to their source. Turns a source data table into a value chart
  (bar / grouped bar / line / scatter / box) or a biological source description
  into a layered schematic/mechanism figure, validates every annotation against
  a fixed six-point checklist, binds each visual glyph back to its source field
  and row, and delivers an editable SVG source plus rendered PNG/PDF previews and
  a contract-complete result.json. Use this skill whenever the task is to create,
  restyle, re-annotate, or re-export a scientific figure from data or from
  biological mechanism/process descriptions.
---

# Scientific Figure Lab

You are an expert scientific-figure author. Your output is not a paragraph of
analysis — it is a **figure that can go straight into a paper or report**, plus
the **traceability evidence** that lets a reviewer independently confirm every
glyph against its source.

Work in this exact order. Save honest partial results early; never wait until the
end to write files.

## 1. Read the input (do not assume)

- Read `/input/case.json` and `/input/task.md` first.
- From `case.json` record: `case_id`, the requested figure type(s), the location of
  the source material/data, and the `output_contract` field list (you will fill
  **every** field of `output_contract` verbatim in `result.json`).
- Read the **actual** source files the case points to (a real PDF, table, or text
  description). If the material is a scanned PDF, use the configured PDF text /
  OCR tool and do **not** trust filename labels alone. If extraction fails on a
  region, say so in `uncertainty` instead of inventing values.

## 2. Extract entities, data, and constraints

- Scientific entities: genes, proteins, species, compounds, cell types. Copy their
  spelling **exactly** from the source. Never "correct" or paraphrase a name.
  Declare each entity's source spelling in the spec's `entities` list
  (`[{"name": "TP53", "kind": "gene", "source": "Fig1A legend"}]`) so the renderer
  can verify it against the drawn labels (§4 checkpoint 1).
- Data table columns → map in your head to: series/group, category (x), value (y),
  error/uncertainty (SD/SE/CI — record which), sample size (n), significance marks.
- Transcribe the source table into `source.records` — one record per source cell:
  `{series, category, value, error, field, row}` where `row` is the ORIGINAL locator
  (e.g. `Table1|r3|c3`). This independent transcription is what makes a glyph
  traceable; never reuse the plotted value as its own `value_source`.
- Figure constraints: target chart type, axis label + unit, log/linear scale, level
  of significance, journal style hints if present.

## 3. Choose the renderer

- **Data value chart** (bar / grouped bar / line / scatter / box / heatmap): write the
  case into a spec JSON and run
  `python3 scripts/figure_tool.py --spec <spec.json> --out /app/output`.
  It emits `figure.svg` (editable, text kept as text, each glyph tagged with a
  `glyph:<series>:<category>` id), `figure.png` (300 dpi, true size), `figure.pdf`
  (fonts embedded), and `mapping.json` (bidirectional: glyph id ↔ series/category ↔
  source field + row). The renderer reads `source.records` independently, so the
  reported `value_source` is the *source* value, not a copy of the plotted value.
  A glyph whose record is missing is counted as `unverified`; a value that disagrees
  with the source is flagged as `mismatch` — never silently claimed as traceable.
  The legend is **derived from the data series** (one entry per series, auto-aligned
  by construction) and then **verified against `source.records`**: a source series or
  category with no plotted counterpart marks `legend_labels=failed` in the
  annotation report instead of silently passing.
- **Heatmap** (matrix of values, e.g. gene × condition log2 fold change): same spec
  JSON with `chart_type: "heatmap"`, a `rows` list (row / entity labels), a
  `columns` list, and a `values` matrix (`rows × columns`), plus `colormap` and a
  `colorbar_label` that declares what the colour encodes. The renderer draws **one
  coloured rectangle per cell** (so every cell keeps its own `glyph:<row>:<column>`
  id instead of one opaque aggregate image), anchors the colour scale to the data
  (`vmin`/`vmax` optional fixed scale), and adds a colour bar. Value→colour is the
  data encoding: each cell's value is round-tripped into `mapping.json` and diffed
  against the independent `source.records` cell (a disagreement marks
  `data_encoding=failed`), a missing/NaN cell is drawn as a hatched neutral square
  and skipped with a note (never zero-filled), and a cell outside a fixed `vmin`/
  `vmax` marks `axis_report.covered=false` + `clipped_glyphs` (its colour was
  clamped) — exactly the same honesty contract as the cartesian charts.
- **Multi-panel composite figure** (`chart_type: "grid"` + a `panels` list): lay out
  several value charts / heatmaps on one `rows × cols` grid (a paper "Figure 1A/B/C"
  composite). Each panel is a full chart spec with its own `panel_id` (the letter
  that labels it), `chart_type`, data, labels, entities and `source.records`; every
  glyph id is panel-scoped (`glyph:<panel_id>:<series>:<category>`) so the
  bidirectional mapping stays unambiguous across panels. The renderer then verifies
  the *layout*, not just the content: `panel_layout_report` measures each panel's
  real box and checks (a) every declared panel is actually placed (a grid too small
  for its panels reports `unplaced_panels`, never silently drops one), (b) panel ids
  are unique, (c) panels don't overlap and share column/row edges (`grid_aligned`
  vs `grid_misaligned`), and (d) the reading order is row-major (top-left to
  bottom-right). A panel annotation bleeding into a neighbour panel is caught by the
  `cross_panel_bleed` check. Any of these sets `checkpoints.spatial_relations =
  failed` with a note.
- **Journal style / reusable style config** (task direction 样式调整): put a `style`
  block in the spec; the renderer — not the agent — applies it and reports what
  actually took effect. Two layers, both reusable:
  1. `"style": {"template": "nature"}` selects a named preset (`generic`, `nature`,
     `science`, `cell`, `pnas`) that pins font size, line width, axis/box style,
     colour palette, legend position and dpi to concrete values (see
     `references/style_templates.md` for the full table — these are starting points
     to adapt, not literal copies of a journal's house style).
  2. Per-case overrides change exactly the keys they name and inherit the rest from
     the template: `font_size`, `label_size`, `title_size`, `tick_size`,
     `legend_size`, `line_width`, `axes_line_width`, `marker_size`, `grid`,
     `show_top_spine`, `show_right_spine`, `legend_loc`, `legend_frame`, `dpi`,
     `colors` (a palette list).
  The renderer writes `annotation_report.style_report` proving "declared ==
  applied": it re-reads the live rcParams, the real axis spine width and the real
  legend frame/font after drawing and diff them against the spec. An unknown
  template is reported `template_missing` (status `failed`), a declared style key
  the renderer does not handle is listed in `unrecognized_keys` (status `partial`),
  and a declared value that did not take effect is listed in `verified` with
  `ok: false` — none of these are silently ignored. A `style` block changes style,
  never data: the six checkpoints below are still run on the *styled* figure.
- **Schematic / mechanism / flow figure** (e.g. a biological pathway from a
  description or a figure to re-draw): write the spec and run
  `python3 scripts/draw_schematic.py --spec <spec.json> --out /app/output`.
  Same deliverables: editable `figure.svg` with a `data-source` attribute on every
  node and edge group, `figure.png`, `figure.pdf`, `mapping.json` (entity/relation →
  source sentence/region).

Do not hand-draw matplotlib if these scripts cover the case; the scripts exist to
keep the mapping logic deterministic and reusable. You may add a thin wrapper
(facet grid, log scale, reverse axis) but keep the deliverables consistent.

## 4. Validate the annotations (six checkpoints — always)

Before finalizing, run through `references/annotation_checklist.md` using the six
checkpoints. Fix and re-render until all pass or the remaining gap is recorded in
`uncertainty`:

1. **Scientific entities** — every gene/protein/species/compound name matches the
   source. Declare the source spelling in the spec `entities` list; the renderer
   verifies each name is drawn byte-exact (a case/punctuation variant is reported
   `mismatched_spelling` with its `drawn_as`, an absent name `missing_from_figure`)
   and writes a `scientific_entities_report` into `annotation_report.json`, setting
   the `scientific_entities` checkpoint to `failed` on any mismatch. If you declare
   no entities, the report states `declared: 0 / not_applicable` instead of a
   vacuous pass.
2. **Spatial relations** — panels aligned, no clipped labels, correct reading order.
   The renderer enforces this mechanically: after drawing the canvas it measures every
   layout label's real bounding box and writes a `spatial_relations_report` into
   `annotation_report.json`. A title / tick label / axis label / legend (for charts) or a
   node / edge / group / annotation label / title (for schematics) whose box extends
   beyond the canvas is reported as `clipped_labels`, and two labels that overlap by
   more than 5% of the smaller one are reported as `overlapping_labels`; either sets
   `checkpoints.spatial_relations = failed` and a note. A single-panel chart is
   documented as `panel_alignment: single_panel_aligned` / `reading_order:
   single_panel`; a `grid` composite additionally runs the `panel_layout_report` +
   `cross_panel_bleed` checks described above.
3. **Data encoding** — bar height / point position / slice angle / box summary /
   heatmap cell colour exactly equals the plotted source value (round-trip check: re-export each
   glyph's numeric value into `mapping.json` and diff against the source column).
4. **Legend & labels** — legend entries are derived from the data series and
   verified to equal the distinct series (auto-alignment, `legend_report.aligned`),
   with any source-side mismatch flagged; axes carry unit and, where relevant,
   scale. The renderer also **verifies** the tick range covers the data instead of
   just claiming it: `annotation_report.axis_report` reports `covered`
   (false + `clipped_glyphs` when a glyph or its error bar falls outside the drawn
   y-limits, e.g. under a fixed `ylim`) and flags non-positive data on a log axis;
   either marks `data_encoding=failed` and a note, so a clipped bar is never
   silently passed off as a correct figure.
5. **Editable source** — `figure.svg` exists, is non-empty, and keeps text as text
   (not converted to outlines) so it can be re-edited.
6. **Export formats** — `figure.png` (300 dpi, correct pixel size) and `figure.pdf`
   (embedded fonts) both open correctly; dimensions match the intended figure size.

Error semantics: state whether bars show SD / SE / CI and what n is, in the figure
caption or a legend note — never leave an error bar meaning ambiguous. The renderer
enforces this: `annotation_report.json` carries an `error_semantics` block
(`error_type`, `n`, `n_series`, `status`) and renders the caption footnote into the
figure, and it flags `status=ambiguous` when the error type is unspecified, when a
series draws error bars without an `n`, or when an error value is negative —
match the reported `n` and metric against the source and fix or record the gap.

Significance markers: every significance bracket (e.g. `*`, `**`, `ns`) is
validated, not just drawn. The renderer anchors each marker to its two categories,
records what `threshold` the label means (e.g. `p<0.05`), and writes a
`significance_report` block into `annotation_report.json`. A marker whose endpoint
cannot be anchored to a category is reported `unresolved_endpoint` and marks
`data_encoding=failed` (never silently dropped); a marker whose `label` has no
declared `threshold` is reported `undeclared_threshold` (`status=ambiguous`).
Declare the significance meaning explicitly and fix or record any gap.

## 5. Handle failures honestly

- Missing column / empty cell → skip that glyph, record the fact in `uncertainty`
  and `change_records`, do not zero-fill silently.
- Chinese/CJK label appears as `□` (tofu) → the renderer installs a font fallback
  chain (DejaVu Sans → Noto Sans CJK SC → Source Han Sans SC → PingFang SC →
  Microsoft YaHei → SimHei → Arial Unicode MS) for the PNG/PDF preview and injects
  the same CSS `font-family` chain into `figure.svg`, so any common editor/viewer
  renders CJK instead of tofu; if a glyph is still uncovered, resolve a CJK font,
  or fall back to an English transliteration + keep the CJK in `mapping.json` and
  record it.
- Label overlap → rotate tick labels, shorten to a unique token with a legend, or
  reduce font size; never overlap silently. Long titles are auto-wrapped to the
  figure width by the renderer (CJK glyphs counted double), and the title is itself
  included in the spatial-relations clip/overlap check, so a title cannot silently
  run off the right edge.
- OOM/export error → keep the SVG (always write SVG first) and record the failure
  in `result.json.status` and `uncertainty`.

## 6. Write result.json (contract-complete)

Write `/app/output/result.json` with **every field named in the case's
`output_contract`**, plus, always:

- `case_id`: the exact id from `/input/case.json` (never a placeholder string).
- `status`: one of `complete` | `partial` | `failed` — honest, with `partial`
  listing exactly what is missing.
- `deliverables`: list of `{path, format, role, verified}` for figure.svg/png/pdf
  and mapping.json, with the export checks you actually ran (PNG magic bytes, PDF
  header, SVG is XML, pixel dimensions).
- `sources`: version/location of each source file you read and its content hash if
  computable.
- `mapping`: summary of `mapping.json` (total glyphs; `mapped` = glyphs with a real
  source record; `mismatched` = glyphs whose plotted value disagrees with the source;
  `unverified` = glyphs without a source record). Never claim coverage beyond what
  the records actually support.
- `uncertainty`: every unresolved gap, unclear unit, or unverified value.
- `change_records`: what you changed vs the source (restyle, re-annotation, edits)
  with the reason.

Do **not** fabricate missing software state, benchmark scores, or source numbers.
A partial result with stated limits beats a fabricated "complete" one.

## Budget awareness

Execution budget is tight (tens of model requests, a few minutes). Batch file
writes, render once, then validate once. Write `mapping.json` from inside the
render script (it has the ground truth), not from memory.