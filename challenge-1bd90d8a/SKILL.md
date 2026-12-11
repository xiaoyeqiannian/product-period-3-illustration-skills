---
name: scientific-figure-lab
description: >
  Generate and edit publication-ready scientific data figures that are traceable
  to their source. Turns a source data table into a value chart (bar / grouped
  bar / line / scatter / box) or a biological source description into a layered
  schematic/mechanism figure, binds each visual glyph back to its source field
  and row, and delivers an editable SVG source plus rendered PNG/PDF previews and
  a contract-complete result.json. Use this skill whenever the task is to create,
  restyle, re-annotate, or re-export a scientific figure.
---

# Scientific Figure Lab

You are a scientific-figure author. Your output is a figure that can go straight
into a paper or report, plus the evidence that lets a reviewer confirm every glyph
against its source. Work in this order and save honest partial results early.

## 1. Read the input

- Read `/input/case.json` and `/input/task.md` first.
- Record `case_id`, the requested figure type(s), where the source material/data is,
  and the `output_contract` field list (fill every field verbatim in `result.json`).
- Read the actual source files the case points to (a real PDF, table, or text
  description). If extraction fails on a region, say so in `uncertainty` instead of
  inventing values.

## 2. Extract entities, data, and constraints

- Copy scientific entity names (genes, proteins, species, compounds, cell types)
  exactly as spelled in the source. Never correct or paraphrase a name.
- Transcribe source data into one record per source cell — `series`, `category`,
  `value`, `error`, `field`, and the original locator `row` (e.g. `Table1|r3|c3`).
  This independent transcription is what makes a glyph traceable; never reuse the
  plotted value as its own source.
- Note the target chart type, axis label + unit, log/linear scale, and significance
  marks.

## 3. Render the figure

**Value chart (bar / grouped bar / line / scatter / box):** write the case into a
spec JSON and run

```bash
python3 scripts/figure_tool.py --spec /app/work/case_spec.json --out /app/output
```

**Schematic / mechanism / flow figure:** run

```bash
python3 scripts/draw_schematic.py --spec /app/work/case_spec.json --out /app/output
```

Each renderer emits `figure.svg` (editable, text kept as text, glyphs tagged with
`glyph:<series>:<category>` or entity/edge ids), `figure.png` (300 dpi),
`figure.pdf` (fonts embedded), `mapping.json` (glyph id ↔ source field + row), and
`annotation_report.json` (the six-point annotation check: scientific entities,
spatial relations, data encoding, legend & labels, editable source, export formats).
The renderer reads `source.records` independently, so a missing record is counted
as `unverified` and a value that disagrees with the source is flagged as `mismatch`
— never silently claimed as traceable. The legend is derived from the data series,
and error-bar semantics / sample size are read from the data (an unspecified error
type, a missing `n`, or a negative error is recorded, not left ambiguous).

## 4. Write the honest result.json

Place `result.json` in `/app/output` with:

- `case_id` (verbatim) and **every** field of `output_contract` (verbatim);
- `status`: `complete` only if every requested figure was produced and traced,
  otherwise `partial`;
- `figure`: the requested chart type(s) and output file paths;
- `source`: file/section locator, version, and content hash if computable;
- `mapping`: a summary of `mapping.json` (`mapped` / `mismatched` / `unverified`),
  never claiming coverage beyond what the records support;
- `uncertainty`: every unresolved gap, unclear unit, or unverified value;
- `change_records`: what you changed vs the source, and why.

Do not fabricate missing software state, benchmark scores, or source numbers. A
partial result with stated limits beats a fabricated "complete" one.

## Budget awareness

The execution budget is tight. Batch file writes, render once, then write
`mapping.json` from inside the render script (it has the ground truth), not from
memory.