# Journal style templates (reusable style config)

The renderer (`scripts/figure_tool.py`) accepts a `style` block in the spec. A
`template` is a reusable preset; per-case overrides change only the keys they name
and inherit everything else from the template. This is *style configuration*, not a
one-off manual tweak — the same spec re-renders identically on any machine because
every dimension is pinned to a concrete value.

> These presets are **starting points to adapt**, not literal copies of any
> journal's house style (real journals own their layouts). They exist so that
> "adjust font size / line width / colour / legend / panel layout for journal X"
> is a one-line, reproducible choice instead of a hidden manual edit.

## Templates

| template | base font | axis line | legend | palette idea | notes |
|---|---|---|---|---|---|
| `generic` | matplotlib default (10) | default | no frame, `best` | matplotlib tab10 | the renderer's original defaults |
| `nature` | 7 | 0.5 | no frame, upper-right | black/red/green/grey | compact, out-tick, open box (no top/right spine) |
| `science` | 6.5 | 0.5 | no frame, upper-right | colourblind-safe (Okabe–Ito) | smallest, for wide multi-panel |
| `cell` | 8 | 0.6 | no frame, upper-right | warm red/blue/green | slightly bolder, roomier |
| `pnas` | 8 | 0.6 | no frame, upper-right | blue/amber/green | balanced default for reports |

Every template pins, via `matplotlib.rcParams`, at least: `font.size`,
`axes.labelsize`, `axes.titlesize`, `xtick.labelsize`, `ytick.labelsize`,
`legend.fontsize`, `axes.linewidth`, `lines.linewidth`, `lines.markersize`,
`axes.spines.top`, `axes.spines.right`, `xtick.direction`, `ytick.direction`,
`axes.grid`, `figure.dpi` — plus a `palette`, a title font size, a legend frame
flag and a legend location.

## Override keys

```json
"style": {
  "template": "nature",
  "font_size": 7,          "label_size": 7,     "title_size": 8,
  "tick_size": 7,          "legend_size": 7,    "line_width": 0.8,
  "axes_line_width": 0.5,  "marker_size": 3,    "grid": false,
  "show_top_spine": false, "show_right_spine": false,
  "legend_loc": "upper right", "legend_frame": false, "dpi": 300,
  "colors": ["#000000", "#8B0000", "#1b7837", "#762a83"]
}
```

- `template` — one of the names above; an unknown name is reported
  `template_missing` and the renderer falls back to `generic` (never crashes).
- Every other key maps 1:1 to the renderer effect named by its value. Any key
  written into `style` that is **not** in this table is listed in
  `annotation_report.style_report.unrecognized_keys` and status becomes `partial`.
- `colors` overrides the series palette (used in bar / line / scatter / box / grid
  panels); heatmaps use `colormap` on the spec instead.

## Honest verification

After drawing, `annotation_report.style_report` re-reads the live matplotlib state
and compares it to the spec:

```json
{
  "status": "applied",
  "template": "nature",
  "template_missing": false,
  "unrecognized_keys": [],
  "overrides_applied": {"font_size": 7, "line_width": 0.8, "legend_loc": "upper right"},
  "palette": ["#000000", "#8B0000", ...],
  "legend_loc": "upper right",
  "verified": {
    "font.size":       {"declared": 7,   "actual": 7.0, "ok": true},
    "figure.dpi":      {"declared": 300, "actual": 300.0, "ok": true},
    "axes.linewidth":  {"declared": 0.5, "actual": 0.5, "ok": true},
    "legend.fontsize": {"declared": 7,   "actual": 7.0, "ok": true},
    "legend.frameon":  {"declared": false, "actual": false, "ok": true}
  },
  "notes": []
}
```

`status` is `applied` when nothing was dropped or mismatched; `partial` when a
declared key was unrecognized or a fact did not take effect; `failed` when the
template was unknown; `no_style` when no `style` block was given (defaults apply).
A fact that cannot be observed (e.g. no legend on a heatmap) is simply omitted, not
guessed.

## Example

Full spec fragment (see `examples/example_usecase.md` for the complete chart spec):

```json
{
  "chart_type": "bar",
  "categories": ["ctrl", "low", "high"],
  "series": [{"name": "replicateA", "values": [0.0, 0.6, 1.3], "errors": [0.05, 0.08, 0.11], "error_type": "sd", "n": 5}],
  "style": {"template": "nature", "font_size": 7, "line_width": 0.8},
  "source": {"file": "data.csv", "field": "log2fc", "records": [{"series": "replicateA", "category": "ctrl", "value": 0.0, "field": "log2fc", "row": "T1|r1|c1"}]}
}
```