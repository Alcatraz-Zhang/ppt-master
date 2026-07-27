---
deck_id: smecp-research-report
kind: deck
category: brand
summary: 能源化工过程智能制造重点实验室组会、课题进展与科研评审汇报，用于清晰呈现研究问题、方法、实验和结果证据并支持讨论决策。
keywords: [能源化工, 智能制造, 科研汇报, 组会, 技术评审]
primary_color: "#004C93"
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
source_canvas_width: 960
source_canvas_height: 540
source_viewbox: "0 0 960 540"
replication_mode: fidelity
native_structure_mode: structured
page_count: 10
placeholders:
  01_cover: ["{{TITLE}}", "{{SUBTITLE}}", "{{AUTHOR}}", "{{DATE}}", "{{PAGE_NUM}}"]
  02a_content_text_media: ["{{PAGE_TITLE}}", "{{BODY}}", "{{MEDIA}}", "{{PAGE_NUM}}"]
  02b_content_four_quadrant: ["{{PAGE_TITLE}}", "{{QUADRANT_1}}", "{{QUADRANT_2}}", "{{QUADRANT_3}}", "{{QUADRANT_4}}", "{{PAGE_NUM}}"]
  02c_content_questions: ["{{PAGE_TITLE}}", "{{QUESTION_1}}", "{{QUESTION_2}}", "{{QUESTION_3}}", "{{PAGE_NUM}}"]
  02d_content_framework: ["{{PAGE_TITLE}}", "{{STEP_1}}", "{{STEP_2}}", "{{STEP_3}}", "{{STEP_4}}", "{{PAGE_NUM}}"]
  02e_content_method_compare: ["{{PAGE_TITLE}}", "{{METHOD_1}}", "{{METHOD_2}}", "{{METHOD_3}}", "{{PAGE_NUM}}"]
  02f_content_technical_split: ["{{PAGE_TITLE}}", "{{STEPS}}", "{{FORMULA_OR_CODE}}", "{{PAGE_NUM}}"]
  02g_content_experiment: ["{{PAGE_TITLE}}", "{{EXPERIMENT_SETUP}}", "{{METRICS_AND_BASELINES}}", "{{EXPERIMENT_NOTE}}", "{{PAGE_NUM}}"]
  02h_content_results: ["{{PAGE_TITLE}}", "{{RESULT_CHART}}", "{{RESULT_TABLE}}", "{{TAKEAWAY}}", "{{PAGE_NUM}}"]
  03_ending: ["{{THANK_YOU}}", "{{SUBTITLE}}", "{{CONTACT}}", "{{PAGE_NUM}}"]
---

# 能源化工过程智能制造重点实验室科研汇报 — Design Specification

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | 实验室组会、研究计划、阶段进展、方法说明、实验设计与结果复盘 |
| Intended audiences and outcomes | 面向导师、实验室成员与技术评审者；帮助受众快速理解研究问题、方法依据、实验设置与结果证据，并形成讨论或下一步判断 |
| Delivery and reading assumptions | 兼顾现场讲解与会后细读；高密度页面仍保留清晰的证据区、结论区和结构层级 |
| Representative narrative/page roles | 当前原型覆盖封面、文字与技术图、四象限、研究问题、研究框架、方法比较、步骤与公式/代码、实验设计、结果证据和结束页；实际项目按材料选择、重复和排序 |

- 视觉以白底、机构蓝页眉页脚、浅蓝灰内容面板和少量红色强调为核心，保持工程研究汇报的清晰、克制和可信。
- 全套原型使用一个 `SMECP Research Master`，由各 Layout 承载左上或右上的品牌锁定区及各自内容拓扑。

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| Laboratory blue | #004C93 | 品牌区、页脚、编号、结构线和主要强调 |
| Support blue | #00518E | 结论条与局部深色承载区 |
| Pale blue | #DFE4F2 | 内容面板、方法行和信息分区 |
| Panel gray | #F5F7FA | 技术图、表格和对象承载区 |
| Accent red | #C00000 | 风险、差异、重点结论和少量状态提示 |
| Primary text | #1F2A44 | 标题与正文 |
| White | #FFFFFF | 页面背景、蓝底反白文字 |

## III. Typography

| Role | Font stack | Application |
| --- | --- | --- |
| Chinese title and body | `"Microsoft YaHei", "微软雅黑", sans-serif` | 中文标题、正文、卡片和问题陈述 |
| Latin labels and numerals | `"Segoe UI", "Microsoft YaHei", sans-serif` | 编号、方法标签、技术标注和页码 |
| Laboratory wordmark | `"Bahnschrift Condensed", "Arial Narrow", sans-serif` | 页眉中的英文实验室名称 |
| Footer text | `Calibri, "Microsoft YaHei", sans-serif` | 网站和联系邮箱 |

正文基线约 20 px；标题与高密度技术内容在实际项目中可由 Strategist 依据材料容量调整。

## IV. Signature Design Elements

- 正文页左上为标题区，右上为蓝色品牌锁定区；封面和结束页将品牌锁定区移至左上，延续历史汇报的识别方式。
- 页面底部使用整宽机构蓝页脚，固定显示 `smecp-lab.ecust.edu.cn` 与 `zy.zhang@mail.ecust.edu.cn`，右侧保留原生页码 slot。
- 技术图片、公式、代码、表格和图表均进入无异形蒙版的矩形对象区；不复用历史研究截图，不依赖装饰性照片或全幅裁切。
- 信息密度在“解释型文本页”和“证据型对象页”之间切换；卡片、步骤与比较页使用稳定网格，结果页保留独立结论条。
- 实验室圆形标识为唯一打包的源资产；历史 think-cell/OLE 残留、个人信息、研究内容图表与公式均不进入模板资产池。

## V. Page Roster

| File | Master | Layout key | PowerPoint picker name | Visual character and structural capacity | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | SMECP Research Master | smecp_cover | SMECP Cover | 左上品牌锁定区、居中标题簇、大面积留白；适合研究主题、汇报人和日期 | 标题、副标题、汇报人、日期、页码 |
| `02a_content_text_media.svg` | SMECP Research Master | smecp_text_media | SMECP Text and Media | 左侧解释文本、右侧矩形技术图/流程图对象区；中等密度 | 页面标题、正文、媒体对象、页码 |
| `02b_content_four_quadrant.svg` | SMECP Research Master | smecp_four_quadrant | SMECP Four Quadrant | 2×2 浅色卡片与编号角标；适合痛点、贡献或维度归纳 | 页面标题、四个象限对象、页码 |
| `02c_content_questions.svg` | SMECP Research Master | smecp_questions | SMECP Research Questions | 三条横向问题带与左侧编号块；强调研究问题的递进关系 | 页面标题、三个问题、页码 |
| `02d_content_framework.svg` | SMECP Research Master | smecp_framework | SMECP Research Framework | 四步横向框架与连接箭头；适合研究路线或流程总览 | 页面标题、四个步骤、页码 |
| `02e_content_method_compare.svg` | SMECP Research Master | smecp_method_compare | SMECP Method Comparison | 三行方法比较面板与 A/B/C 标签；适合方法差异和取舍 | 页面标题、三种方法、页码 |
| `02f_content_technical_split.svg` | SMECP Research Master | smecp_technical_split | SMECP Technical Split | 左侧步骤说明、右侧公式/伪代码承载区；高密度技术说明 | 页面标题、步骤、公式或代码对象、页码 |
| `02g_content_experiment.svg` | SMECP Research Master | smecp_experiment | SMECP Experiment Design | 双栏实验设置与指标/基线区，底部补充说明带 | 页面标题、实验设置、指标与基线、实验说明、页码 |
| `02h_content_results.svg` | SMECP Research Master | smecp_results | SMECP Results Evidence | 左图右表的证据布局，底部蓝色结论条；适合实验结果与对比 | 页面标题、结果图、结果表、核心结论、页码 |
| `03_ending.svg` | SMECP Research Master | smecp_ending | SMECP Ending | 左上品牌锁定区、居中结束语与联系信息；与封面形成首尾呼应 | 结束标题、副标题、联系信息、页码 |

## VI. Assets

| File | Dimensions | Intended usage |
| --- | --- | --- |
| `smecp_lab_logo.png` | 156 × 157 px | 封面、正文和结束页的实验室圆形品牌标识 |

## VII. Placeholder Overrides

`placeholders:` frontmatter 将不同科研原型的语义槽位显式化：研究问题、框架步骤、方法比较、实验设置和结果证据使用各自的可读标记；通用标题、正文、日期和页码继续使用规范词汇。
