# Annotation checklist & style defaults

Run these six checkpoints on every figure before marking it `complete`. Any
unresolved gap goes into `result.json.uncertainty`, never silently dropped.

## Six checkpoints

1. **Scientific entities** — genes/proteins/species/compounds spelled exactly as in
   the source. Italicize gene names that the source italicizes (e.g. species and
   gene symbols), keep protein names upright, do not "improve" nomenclature.
   The render scripts enforce this mechanically: declare source spellings in the
   spec `entities` list. `analyze_scientific_entities` verifies each name is drawn
   byte-exact (`ok`), flags a case/punctuation variant as `mismatched_spelling`
   (with `drawn_as`), and an absent name as `missing_from_figure`; both set
   `checkpoints.scientific_entities = failed` and add a note. With no entities
   declared, the report states `declared: 0 / not_applicable` instead of a vacuous
   pass.
2. **Spatial relations** — multi-panel alignment, no clipped tick labels / legends
   outside the canvas, correct panel order (A, B, C … left-to-right, top-to-bottom).
   The render scripts enforce this mechanically: after `fig.canvas.draw()` they
   measure each layout label's real bounding box and write a
   `spatial_relations_report` into `annotation_report.json`. For a value chart the
   scope is the tick labels, axis labels and legend; for a schematic it is the
   title plus node / edge / group / annotation labels (the axes are off, so their
   tick labels are not considered). A label whose box extends past the canvas edge
   (it would be cut off in the saved PNG/PDF/SVG) is reported as `clipped_labels`;
   two labels whose boxes intersect by more than 5% of the smaller one are reported
   as `overlapping_labels`; either sets `checkpoints.spatial_relations = failed` and
   adds a note. Both renderers always emit a single panel
   (`panel_alignment: single_panel_aligned`, `reading_order: single_panel`).
3. **Data encoding** — every plotted value round-trips to its source cell:
   bar height, point (x,y), slice angle/area, box median/quartiles/whiskers. The
   render scripts write the plotted numeric value per glyph into `mapping.json`
   (`value_plotted`) and read `value_source` from the **independent** `source.records`
   transcription; diff the two. A present-but-different cell is a `mismatch`; a
   missing record is `unverified` — both must surface, not silently pass.
4. **Legend & labels** — legend entries are derived from the plotted data series
   (one entry per series, so the legend is auto-aligned by construction) and then
   verified against `source.records`: a source series/category that has no plotted
   counterpart (or a plotted series with no source) marks `legend_labels=failed` in
   `annotation_report.json`. Each axis has a label and unit
   (`Concentration (µM)`, `Expression (log2 FC)`); tick range contains all data;
   log scale is labelled when used. The renderer enforces the tick-range claim for
   the y-axis via `annotation_report.axis_report`: `covered=false` +
   `clipped_glyphs` when a glyph or its error bar falls outside the drawn limits
   (e.g. a fixed `ylim`), and `log_nonpositive_glyphs` when a log axis would hide
   non-positive data — both set `data_encoding=failed` and a note instead of
   silently clipping a bar.
5. **Editable source** — `figure.svg` is valid XML, text is kept as `<text>` (not
   paths), and major glyphs carry a stable id (`glyph:<series>:<category>` for
   charts, `data-source` attributes on node/edge groups for schematics).
6. **Export formats** — `figure.png` matches the intended size at 300 dpi
   (`width_in * 300`, `height_in * 300`) and begins with PNG magic bytes;
   `figure.pdf` begins with `%PDF` and embeds fonts; both render without error.

## Error-bar semantics (state it explicitly)

- `sd` = standard deviation of the sample; `se` = standard error of the mean;
  `ci95` = 95% confidence interval. Always record which is used and what n is, in
  the caption or a legend note. If the source does not say, record
  `"error_type": "unspecified_in_source"` — do not guess.
- `figure_tool.py` enforces this mechanically and writes an `error_semantics`
  block into `annotation_report.json` (`error_type`, `n`, `n_series`,
  `n_missing_series`, `status`) and renders the caption footnote into the figure.
  `status=ambiguous` means the error type is unspecified, a series draws error
  bars without declaring `n`, or a negative error value was found — each of these
  is also written to `annotation_report.notes`. Treat an ambiguous status as a
  gap to fix (or to record in `result.json.uncertainty`), not as silence.

## Significance marks

- Use a single consistent convention (e.g. `* p<0.05, ** p<0.01, *** p<0.001,
  ns = not significant`) and state it in the caption.
- Only draw brackets when the source provides the comparison; otherwise leave them
  out and note the absence.

## Style defaults (journal-ish baseline)

- Figure width: 3.5 in (single column) or 7 in (double column); height derived from
  panel count; keep aspect ratio sane — no squashed or stretched panels.
- Font: sans-serif base; axis/label text ≥ 7 pt at final size; title/caption as
  separate note, not baked into the raster if a template says so.
- Colors: colorblind-safe categorical palette
  `#1f77b4 #ff7f0e #2ca02c #d62728 #9467bd #8c564b #e377c2 #7f7f7f`; avoid red-green
  only encodings where a condition is encoded by hue.
- Transparent background for PNG unless the template requires white.

## CJK / font fallback

- Detect missing glyphs (tofu `□` / `.notdef`) by checking each non-ASCII code
  point against the chosen font's glyph cmap (the render scripts do this and report
  `cjk_font_covered` + which glyphs are uncovered in `annotation_report.notes`).
  Prefer a bundled/system CJK font in order: `Noto Sans CJK SC`, `Source Han Sans SC`,
  `WenQuanYi Zen Hei`, `PingFang SC`, `Microsoft YaHei`, `SimHei`,
  `Arial Unicode MS`, `STHeiti`, `Songti SC`.
- The render scripts also install this chain as the matplotlib `font.sans-serif`
  fallback (so the PNG/PDF preview resolves CJK per-glyph) and inject the same CSS
  `font-family` chain into `figure.svg` (`<style id="font_fallback_chain">`) so any
  common editor/viewer renders CJK instead of tofu, even on a machine without the
  first-listed font.
- Even when no CJK font is available, `figure.svg` keeps the CJK string as editable
  `<text>`; only the PNG/PDF *preview* may show fallback glyphs. In that case use an
  English transliteration for the preview text and keep the exact CJK string in
  `mapping.json` + `result.json.uncertainty`.