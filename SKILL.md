---
name: biological-mechanism-pathway
description: >
  从已发表文献（论文 PDF、正文、图注、表格）抽取生物机制/信号通路中的实体与关系，
  生成按区室布局、分图层的可编辑 SVG 通路图，并导出真实 PNG/PDF 预览与可核验的
  result.json。触发场景：需要依据原始文献绘制或修订“生物机制图 / 通路图 / 信号通路
  示意图 / 分子互作图”，且必须区分基因、蛋白、家族、复合物、物种与区室、核对激活/
  抑制/结合/修饰/转运的方向与不确定性。不触发：统计图表与数据绘图、实验流程图、
  Graphical Abstract 海报、科普插画，也不得推演文献未明确给出的新机制、实验步骤或
  优化干预。
---

# 生物机制图与通路图（biological-mechanism-pathway）

本 Skill 把“读原始文献 → 抽取实体关系 → 布局绘图 → 导出 → 校验”做成一条可复核的
链路。核心承诺：**图上每个节点、每条边都能回到原始文献的某页/某图/某句；交付物同时
包含可继续编辑的分层 SVG 与真实 PNG/PDF 预览；不补造机制。**

## 1. 输入发现（在 /input 内读真实文件）

1. 读 `/input/case.json`：取 `case_id`、`output_contract`（**逐字段完整保留到
   result.json**）及任务约束。
2. 读 `/input/task.md`：确认题目要求、目标格式、画布/分辨率/字体等硬约束。
3. 列出并读取 `/input` 下全部实际材料（PDF、图片、文本、表格）。PDF 用 `pdftotext`
   或已解析的文本层读取；只依据真实文件内容，不凭文件名、领域标签或预设答案补造。
4. 建立检查表：原始材料清单、可编辑范围、禁止改动项、目标格式、output_contract 逐项。

## 2. 抽取（LLM 判断，规则见 references/）

按 `references/entity_typing.md` 抽取实体：区分 **gene / protein / family / complex /
rna / compound / species / compartment**，保留 `original_name`、`synonyms`、物种、
区室与 `source{locator, verbatim}`。同名不同类/不同物种必须拆成不同 `id`。

按 `references/relation_mapping.md` 抽取关系：只取原文**明确给出**的 **activation /
inhibition / binding / modification / transport**，归一被动句（`from`=作用者、
`to`=被作用者），记录 `asserted_regulator`/`asserted_target` 供方向复核，登记
`uncertainty` 与反馈环。**不得**推演新机制、补中间步骤、画未明说的因果边。

## 3. 写模型

把抽取结果写成 `<work>/model.json`（`work` 默认 `/app/work`）。schema 见
`scripts/schema.py` 顶部注释；字段：`title`、`canvas`、`compartments`、
`entities`、`relations`、`feedback_loops`、`uncertainty_notes`、`source`。
不确定项放进 `uncertainty_notes`，缺材料/无法判定单独记录，不硬画。

## 4. 执行脚本（确定性步骤，脚本在 scripts/ 下）

脚本只接受显式输入输出路径，失败返回非零。顺序执行：

```
python scripts/pipeline.py --input /input --work /app/work --output /app/output
```

`pipeline.py` 会依次：读 model.json → 生成分层 `figure.svg` → 渲染 `figure.png`/
`figure.pdf` → 写 `check.json` → 写 `result.json`。也可分步运行：

- `python scripts/svg_builder.py model.json --out figure.svg`
- `python scripts/render.py figure.svg --png figure.png --pdf figure.pdf --dpi 300`
- `python scripts/check_svg.py model.json figure.svg --out check.json`
- `python scripts/write_result.py --case case.json --model model.json --check check.json \
   --artifact figure.svg --artifact figure.png --artifact figure.pdf --backend cairosvg --out result.json`

## 5. 依赖

- Python ≥ 3.8，标准库即可生成 SVG 与校验。
- 渲染 PNG/PDF：优先 `cairosvg`，回退 `svglib`+`reportlab`（见 `references/export_fonts.md`）。
  两者都缺时仍交付 SVG/model/check，`result.json.status=partial` 并如实说明未渲染原因。

## 6. 失败分支与异常处理

- 材料缺失 → `status=partial`/`incomplete`，`limitations` 写明缺什么，不伪造。
- 方向/端点颠倒、同名冲突、图例不符 → `check_svg.py` 报 `fail`，先修复 model 再重跑。
- 渲染后端缺失 → 保留 SVG 与校验报告，PNG/PDF 缺失在 result.json 中说明。
- 描述矛盾 → 保留冲突证据与限定词，列入 `uncertainty_notes`，不擅自选一边。
- 预算紧张 → 尽早落盘首版 SVG 与 result.json，再增量完善。

## 7. 输出与复核

`/app/output` 交付：`figure.svg`、`figure.png`、`figure.pdf`、`model.json`、
`check.json`、`result.json`。result.json 必须含：`case_id`（原样）、
`output_contract`（全字段原样）、`status`、`sources`、`uncertainty`、`changes`、
`limitations`、`render_backend`、产物清单。

- **原稿与修改**：`model.json` 是保留的原始抽取稿（可编辑事实来源），随输出一并
  交付；若在起始稿或上一版模型上修改，逐条写入 `result.json.changes`
  （before/after/理由/未改内容/回退方式），不得静默覆盖。
- **来源**：每个实体/关系在 `result.json.evidence` 中携带 `locator` 与 `verbatim`，
  可回到原文。
- **导出检查**：`check.json` 记录方向、端点、图例、重叠、同名消歧的逐项结果，
  `render_backend` 记录 PNG/PDF 实际渲染后端。

开发期合成自测（正常、端点颠倒、同名冲突、材料缺失四条路径，均为合成示例、不冒充
正式案例）见工作区与 `submission/` 平级的 `checks/` 目录，不随本包发布。
