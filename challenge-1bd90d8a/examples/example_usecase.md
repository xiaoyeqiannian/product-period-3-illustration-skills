# Example use case (synthetic — NOT an official case answer)

This is a self-contained toy case to illustrate the full interface. It is
explicitly an **example**, not a formal test output.

## Value chart

`case_spec.json`:

```json
{
  "chart_type": "bar",
  "title": "Example: protein abundance (illustrative)",
  "xlabel": {"text": "Protein", "unit": null},
  "ylabel": {"text": "Abundance", "unit": "a.u."},
  "categories": ["p53", "BRCA1", "MDM2"],
  "series": [
    {"name": "control", "values": [1.0, 2.1, 0.8], "error_type": "sd", "errors": [0.1, 0.2, 0.1], "n": 6},
    {"name": "treated", "values": [1.8, 1.4, 2.2], "error_type": "sd", "errors": [0.2, 0.15, 0.25], "n": 6}
  ],
  "significance": [{"a": "p53", "b": "BRCA1", "label": "*"}],
  "source": {
    "file": "example_table.csv",
    "records": [
      {"series": "control", "category": "p53",   "value": 1.0, "error": 0.1,  "field": "abundance", "row": "Table1|r2|c2"},
      {"series": "control", "category": "BRCA1", "value": 2.1, "error": 0.2,  "field": "abundance", "row": "Table1|r3|c2"},
      {"series": "control", "category": "MDM2",  "value": 0.8, "error": 0.1,  "field": "abundance", "row": "Table1|r4|c2"},
      {"series": "treated", "category": "p53",   "value": 1.8, "error": 0.2,  "field": "abundance", "row": "Table1|r2|c3"},
      {"series": "treated", "category": "BRCA1", "value": 1.4, "error": 0.15, "field": "abundance", "row": "Table1|r3|c3"},
      {"series": "treated", "category": "MDM2",  "value": 2.2, "error": 0.25, "field": "abundance", "row": "Table1|r4|c3"}
    ]
  },
  "fig_caption": "Values are mean ± SD, n=6."
}
```

Run:

```bash
python3 scripts/figure_tool.py --spec case_spec.json --out example_out
```

Expected `example_out/`: `figure.svg`, `figure.png`, `figure.pdf`,
`mapping.json` (glyph `glyph:control:p53` → field `abundance`, row `Table1|r2|c2`,
`value_plotted` = 1.0 and `value_source` = 1.0 read from the record,
`source_verified` = true), `annotation_report.json`.
If a `series/category` pair has no record the glyph is reported as
`coverage.unverified`, and a `value` disagreeing with the plotted value is flagged
as `coverage.mismatched` — never silently claimed as traceable.

## Schematic

`case_spec.json`:

```json
{
  "title": "Example: minimal pathway (illustrative)",
  "width_in": 7.0, "height_in": 3.5,
  "groups": [{"id": "membrane", "label": "membrane", "x0": 0.05, "y0": 0.2, "x1": 0.95, "y1": 0.3}],
  "nodes": [
    {"id": "r", "label": "Receptor", "x": 0.1, "y": 0.08, "shape": "rounded_rect"},
    {"id": "kin", "label": "Kinase", "x": 0.45, "y": 0.5, "shape": "ellipse"},
    {"id": "tf", "label": "TF", "x": 0.8, "y": 0.5, "shape": "rect"}
  ],
  "edges": [
    {"from": "r", "to": "kin", "label": "activates", "source": "example text para 3"},
    {"from": "kin", "to": "tf", "label": "phosphorylates", "source": "example text para 4"}
  ]
}
```

Run `python3 scripts/draw_schematic.py --spec case_spec.json --out example_out`.