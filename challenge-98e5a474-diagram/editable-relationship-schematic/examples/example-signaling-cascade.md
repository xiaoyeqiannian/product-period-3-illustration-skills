# 最小调用示例

> **标注**：本文件是**示意示例**，仅用于说明接口与完整使用流程；输入、调用与输出均为
> 演示性小案例，**不冒充平台 3 个固定正式案例的结果或白板**。正式案例由平台运行时提供并评分。

## 1. 输入（示意）

`/input/case.json`（节选，`case_id=example-signaling-cascade`）：

```json
{
  "case_id": "example-signaling-cascade",
  "title": "Illustrative kinase cascade (example)",
  "output_contract": {
    "editable_source_file": {"type": "svg", "required": true},
    "export_files": {"type": ["png", "pdf"], "required": true},
    "source_and_change_records": {"type": "object", "required": true}
  },
  "materials": [
    {"kind": "figure_caption", "text": "Kinase K1 phosphorylates K2, which then activates transcription factor TF."}
  ]
}
```

`/input/task.md`：

```text
# editable_relationship_schematic

Generate an editable relationship schematic from the provided biological sources.
```

## 2. 抽取（模型写入 `/app/work/spec.json`）

```json
{
  "case_id": "example-signaling-cascade",
  "title": "Illustrative kinase cascade (example)",
  "entities": [
    {"id": "k1", "label": "K1", "type": "protein", "group": "cascade",
     "source": "case.json:materials[0].figure_caption.text", "source_span": "Kinase K1 phosphorylates K2"},
    {"id": "k2", "label": "K2", "type": "protein", "group": "cascade",
     "source": "case.json:materials[0].figure_caption.text", "source_span": "K1 phosphorylates K2"},
    {"id": "tf", "label": "TF", "type": "protein", "group": "cascade",
     "source": "case.json:materials[0].figure_caption.text", "source_span": "activates transcription factor TF"}
  ],
  "relations": [
    {"source": "k1", "target": "k2", "type": "phosphorylates", "direction": "verified",
     "evidence": "case.json:materials[0].figure_caption.text", "source_span": "K1 phosphorylates K2"},
    {"source": "k2", "target": "tf", "type": "activates", "direction": "verified",
     "evidence": "case.json:materials[0].figure_caption.text", "source_span": "which then activates transcription factor TF"}
  ],
  "groups": [{"id": "cascade", "label": "Kinase cascade", "kind": "containment"}],
  "legend": [
    {"key": "phosphorylates", "label": "phosphorylation", "style": "arrow"},
    {"key": "activates", "label": "activation", "style": "arrow"}
  ]
}
```

## 3. 调用

```bash
python3 /skills/weekly-skill/scripts/render.py /app/output /input/case.json /app/work/spec.json
```

## 4. 示意输出（`/app/output/`）

- `figure.svg` — 分层 SVG：3 实体 / 2 关系，节点与边带 `data-source`，含图例与 containment 分组；
- `figure.png` / `figure.pdf` — 导出件（`result.json` 的 `exports` 记录实际渲染器）；
- `result.json` — 示意结构：

```json
{
  "case_id": "example-signaling-cascade",
  "status": "complete",
  "editable_source": "figure.svg",
  "exports": [{"format": "png", "path": "figure.png"}, {"format": "pdf", "path": "figure.pdf"}],
  "entities": [
    {"id": "k1", "label": "K1", "type": "protein", "source": "case.json:materials[0].figure_caption.text"}
  ],
  "verification": {
    "n_entities": 3, "n_relations": 2,
    "entities_missing_source": [],
    "relations_unverified_direction": [],
    "relations_without_evidence": [],
    "complete": true
  },
  "sources": ["case.json:materials[0].figure_caption.text"]
}
```

> 正式运行在平台固定案例上产出 `case_id`、`status`、`output_contract` 回显与 provenance 校验
> 由 `scripts/render.py` 确定性生成，见 `SKILL.md` 与 `result.json`。