# editable-relationship-schematic — 使用与方法说明

一个「脚本优先」的科研示意图生成 Skill：把平台的固定科研材料（case.json + task.md +
材料原文，如论文 PDF 的 figure03）转换成来源可追溯、可继续编辑的机制/关系示意图，同时交付
可编辑源文件（分层 SVG）与合规导出件（PNG/PDF）。workorder = `editable_relationship_schematic`。

## 适用场景

- 科研流程、结构关系、机制链条 / 信号通路的示意图生成（如 JAK-STAT、MAPK 等通路）。
- 需要「来源可核验 + 可继续编辑 + 多格式导出」的关系型图稿。
- 不适用：统计图表的数值计算与统计方法、海报封面版式、艺术插画与图像美化、论文正文写作。

## 限制

- 纯 Python 布局是确定性网格 + containment 分组，并非出版级自动布局器；图稿以「可继续编辑」为目标，
  文本节点可选中、图层分组、id 稳定、逐元素 `data-source`。
- 科学正确性上限等于材料抽取质量：脚本绝不编造科学内容，只忠实渲染你抽取的 spec 并审计其来源；
  材料本身缺失、含糊的信息会在 `uncertainty`/`status=partial` 中如实暴露，而不被凭空补全。
- 导出件（PNG/PDF）依赖运行时渲染器（优先浏览器无头，其次 rsvg/inkscape/ImageMagick）；不可用时
  如实记录「未渲染」，不伪造导出件。

## 关键方法

1. **模型只做一件无法脚本化的事**：读真实材料，写一份忠实抽取 spec（实体/关系/分组/图例）。
   模型不画图、不排版、不导出，因此不会再出现「抑制画成激活、上下游颠倒、包含画成并列」这类
   自由发挥错误。
2. **确定性脚本保证交付**：`scripts/render.py`（纯 Python 标准库，无需 pip install）无条件产出
   分层 SVG（稳定 id、每个节点与每条边带 `data-source`）、真实 PNG/PDF 渲染、以及含 `case_id` +
   全部 `output_contract` 字段 + `sources` + `uncertainty` + `change_records` 的 `result.json`。
3. **来源强制可核验**：实体必填 `source`，关系必填 `evidence` 与 `direction`；方向不明确标
   `unverified` 渲染双向，不静默丢、不静默猜。相对「不读材料只套模板」的基线，这一步把
   图稿的每个元素钉回来源，满足「审稿人挑不出错」的可核验要求。

## 调用步骤（平台运行时）

1. 平台把 Skill 安装到 `/skills/weekly-skill`，输入挂载在 `/input/case.json` 与 `/input/task.md`。
2. 模型读 `/input/case.json`（记 `case_id`、`output_contract`、材料路径）、`/input/task.md`，
   并 `ls -la /input/` 定位材料文件。
3. 读材料（PDF 用 `pdf-text-tool`；数据表/正文用 `cat`），完整抽取实体/关系/分组/图例写入
   `/app/work/spec.json`。
4. 运行一次：
   ```bash
   python3 /skills/weekly-skill/scripts/render.py /app/output /input/case.json /app/work/spec.json
   ```
5. 校验：
   ```bash
   ls -la /app/output && python3 -m json.tool /app/output/result.json > /dev/null && echo OK
   ```

## 输入与输出

- 输入：`/input/case.json`（含 `case_id`、`output_contract`、`materials`、可选
  `entities`/`relations`）+ `/input/task.md` + 材料原文。
- 输出（`/app/output/`）：
  - `figure.svg` — 可编辑分层源文件（稳定 id、`data-source`、含 containment 分组与图例）；
  - `figure.png` / `figure.pdf` — 真实导出件（如实记录所用渲染器，或记录未渲染）；
  - `result.json` — `case_id`、`status`、`title`、`editable_source`、`exports`、
    `entities`/`relations`/`groups`/`legend`、`verification`、`sources`、`uncertainty`、
    `change_records`；全部相对路径，无绝对路径。

## 失败处理与降级

- 材料不可读：仍按 `case.json` 既有结构渲染，或输出单个诚实占位节点，`status=partial`，
  并在 `uncertainty` 明确列出缺口。
- PNG/PDF 无可用渲染器：`result.json` 如实记录「未渲染」，不伪造导出件。
- 关系方向不明：标 `unverified`，渲染为双向标记，并计入 `verification`，不静默猜方向。

## 自查方法

- 看 `result.json` 的 `verification` 块：`entities_missing_source` /
  `relations_unverified_direction` / `relations_without_evidence` 应为空，或把缺口如实列出。
- 确认 `case_id` 与输入一致且非占位，`output_contract` 字段完整回显，无绝对路径。
- 确认 `figure.svg` 逐元素可追溯（每个节点/边带 `data-source`，图例键与关系类型一致）。

## 文件

- `SKILL.md` — Skill 契约与硬规则。
- `scripts/render.py` — 确定性渲染器（渲染 + 导出 + provenance 审计）。
- `examples/` — 最小调用示例（输入 + 调用方式 + 示意输出，均标注为示例）。
- `GITHUB_URL.txt` — 公开作品链接（第一行链接，第二行作品相对路径）。