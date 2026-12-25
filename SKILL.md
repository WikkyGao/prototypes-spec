---
name: prototypes-spec
slug: prototypes-spec
displayName: prototypes-spec
version: 1.6.0
description: >
  从原型工具导出的 HTML 目录（或单个 HTML 文件）中自动识别页面结构、页面内容、控件和交互，
  生成 PRD（产品需求文档）、功能清单、测试用例、数据字典、页面跳转关系图、用户故事、开发计划，
  以及系统概要说明书、详细说明书、数据库设计说明书、试运行报告、维护手册、操作手册、
  应用软件清单、系统参数配置说明、培训计划、服务计划、功能与性能测试报告等开发交付物。

  支持的原型工具：
  - Axure RP（完整支持：页面树/控件/交互全提取）
  - 墨刀 Mockplus（离线 HTML 演示包：页面文本和控件）
  - MasterGo（离线标注导出：画板信息）
  - 蓝湖 Lanhu（Schema JSON 或导出 HTML）
  - 其他工具导出的 HTML（退化为通用 HTML 解析）

  当用户提到以下任何内容时，**必须**使用此技能：
  - Axure 原型、RP 原型、axure 导出、原型 HTML、原型文件
  - 墨刀、mockplus、mockplus 导出、墨刀离线包
  - MasterGo、mastergo 导出、mastergo 离线标注
  - 蓝湖、lanhu、蓝湖导出、蓝湖 schema
  - 原型转 PRD、原型转文档、原型生成文档、根据原型写需求、根据原型生成
  - 原型分析、解析原型、分析原型页面、原型提取
  - 系统概要说明书、概要设计、详细说明书、详细设计、数据库设计说明书、数据库设计、表结构设计
  - 试运行报告、试运行方案、维护手册、运维手册、操作手册、用户手册
  - 应用软件清单、软件清单、系统参数配置说明、参数配置说明
  - 培训计划、培训方案、用户培训、培训安排、课程安排
  - 服务计划、服务方案、运维服务计划、SLA、服务级别
  - 功能测试报告、性能测试报告、功能与性能测试报告、测试报告、压测报告
  - 根据 PRD 生成培训计划/服务计划/测试报告
  - 用户上传了 .html 文件或文件夹，并提到这是原型、设计稿、产品原型
  - 用户说"帮我从这个原型生成/输出/导出"等类似表述
  - 涉及 "原型" + "文档/PRD/需求/功能/测试" 的组合
  - 用户发来一个包含多个 html 文件、data 目录、resources 目录的文件夹，要求分析或生成文档

  这是原型转开发文档的专用技能，支持多种主流原型工具，不是通用文档或设计工具技能。
compatibility: python3, openpyxl, python-docx (optional)
---

# 原型 → 开发交付物生成器

## 0. 强规则（唯一权威表述，正文只引编号）

| # | 强规则 | ✅ 正例 | ❌ 反例 |
|---|---|---|---|
| G1 | 解析后先让用户圈选页面，未圈选前不得生成；用户回复 `all`/全部才全量 | 用 `--list-pages` 展示 18 页，等用户回复 `1,3-7` 后跑 `--pages "1,3-7" --json` | 解析完直接按全部页面生成 PRD |
| G2 | 字段只来自原型可见内容：标签须在 `texts` 中、类型从控件推断，缺失标"待确认"或"（推测）"，禁止臆想 | 标签后只有"请选择"→类型填"下拉"，英文字段名留空待确认 | 给"客户名称"补上 `name: customer_name`、必填=是 |
| G3 | 模糊字段（`ambiguous_fields`）先与用户确认再写入 PRD/数据字典 | 列出 ambiguous_fields 清单问用户，确认后才写入字段表 | 把"标签后无控件"的字段直接当输入框写进数据字典 |
| G4 | 生成 PRD 前必须询问截图（相关页面 / 现状截图），不得静默省略 | 问"是否将各页渲染为全页截图嵌入？"用户拒绝后省略小节 | 不询问也不写截图小节，直接出 PRD |
| G5 | 未提供的时间、人员、执行结果、SLA、性能指标、字段类型/默认值/索引/接口/参数一律标"待确认/待执行"，不得编造 | 试运行报告执行结果写"待执行"，测试报告通过率写"待确认" | 为测试报告编造"通过率 98%、响应 120ms" |
| G6 | 功能测试报告与性能测试报告合并为单份 `测试报告.md`；每个 xlsx 独立单文件多 sheet，不跨交付物合并 | 用户同时要功能+性能报告 → 只生成 `output/测试报告.md` 并分章节 | 生成 `功能测试报告.md` 和 `性能测试报告.md` 两个文件 |
| G7 | 生成前展示解析摘要并让用户确认交付物范围；用户已明确指定时跳过重复询问 | 用户说"生成 PRD"→确认页面范围后直接生成 PRD | 用户说"生成 PRD"仍弹出 18 项菜单重问一遍 |
| G8 | 生成前必须读取对应 `references/` 规范；列结构不改（用户要 md 替代 xlsx 时仍沿用列定义） | 生成测试用例前读 `references/测试用例.md`，按 8 列 inline 输出 md | 凭记忆写 5 列测试用例 |
| G9 | 异常按 §4 降级交付，不得静默失败或直接报错退出 | 解析脚本报错 → 单独捕获 stderr 展示 + 直接读 HTML 提取并标注"降级输出" | 脚本报错后只回一句"解析失败"就结束 |
| G10 | 步骤 1.8 的 requirement-analysis 仅在交付物归档到 `output/` 后询问；用户选 A 才调用，未安装/失败时保留现有交付物 | 生成 `output/PRD.md` 后问 A/B；选 B 直接结束 | 还没生成 PRD 就先问是否调用需求澄清 |

## 1. 工作流程

### 1.1 识别原型类型

输入支持：完整导出目录、单个 HTML 文件、蓝湖 Schema JSON。脚本自动识别工具，你也应核对：

| 工具 | 导出形式 | 识别特征 | 解析深度 |
| --- | --- | --- | --- |
| Axure RP | HTML 离线包 | `data/document.js`、`resources/scripts/axure/` | 页面树+控件+交互 |
| 墨刀 Mockplus | HTML 离线演示包 | index.html 含 mockplus 字样、mockplus.js | 页面文本+控件类型 |
| MasterGo | 离线标注导出 | JS 文件含 `PAGED_FRAMES`/`FILE_DATA` | 画板名称列表 |
| 蓝湖 Lanhu | Schema JSON 或 HTML | `.schema.json`、`lanhutext`/`lanhuimage` 类型 | 图层树+文本+控件类型 |
| 未知工具 | HTML 文件 | 无上述特征 | 通用 HTML 文本提取 |

### 1.2 解析原型结构

在技能目录下执行：

```bash
python3 scripts/parse_axure.py <原型目录路径>              # 可读摘要（自动识别工具）
python3 scripts/parse_axure.py <原型目录路径> --json-summary  # JSON 摘要（推荐）
python3 scripts/parse_axure.py <原型目录路径> --json       # 完整 JSON（文本/控件/交互）
python3 scripts/parse_axure.py <页面.html>                # 单个 HTML
```

脚本返回 `tool`、页面树及每页 `texts`/控件/交互/`notes` 与 §1.3 字段；用 `json.loads` 解析后按页面遍历生成交付物。识别顺序、各工具解析深度对比与 Axure 数据键详见 [解析引擎说明.md](references/解析引擎说明.md)（调试降级或扩展工具时读）。各工具提取范围：

- Axure：`data/document.js` 页面树、`data.js` 控件类型与交互事件（onClick 跳转/弹出等）、每页 HTML 可见文本
- 墨刀：扫描所有 HTML 文本与控件注释、`index.html` 页面链接构建扁平清单；不提取交互
- MasterGo：定位含 `PAGED_FRAMES` 的 JS → 画板名/ID；无数据文件退化为通用 HTML
- 蓝湖：查找 `.schema.json` 解析图层树、递归提取 `lanhutext` 文本与 `lanhuimage`/`lanhubutton` 等图层类型；无 schema 退化为通用 HTML
- 单 HTML / 未知目录：DOM `<span>` 文本 + `<!-- Unnamed (控件类型) -->` 注释；未知工具标注"工具类型未识别，输出为降级版本"

### 1.3 解析字段与识别规则（所有交付物基于这些字段）

| 字段 | 说明 |
| --- | --- |
| `page_category` | 页面分类标签（见下） |
| `is_screenshot_composite` / `screenshot_evidence` | 是否截图拼接及判定证据 |
| `strict_fields` | 严格基于页面内容提取的字段（禁止臆想） |
| `ambiguous_fields` | 模糊字段，需先与用户确认（G3） |
| `filter_area` | 筛选区域：`has_filter`/`filter_fields`/`filter_actions`/`verified`（经 styles.css 坐标核实） |
| `cleaned_texts` | `texts` 剔除全局菜单噪声后的子集，生成交付物优先用它；`texts` 全量留作回溯 |

- **`page_category` 标签**：`admin_console`（管理后台/控制台关键词或表格+下拉+按钮）、`config_page`、`mobile_page`、`flow_diagram`（流程图/拓扑或图片为主无输入框）、`login_page`、`list_page`（有表格无下拉筛选）、`detail_page`（标题+键值对）、`form_page`（输入框无表格）、`modal_dialog`、`dashboard`、`image_composite`、`unknown`；PRD 标注规范见 [PRD-template.md](references/PRD-template.md)。
- **截图拼接判定**（任一满足）：① ≥2 张宽 ≥600px 的 `<img>`；② ≥2 个不同 url 的 `background-image`；③ 文本 ≤5 条且 `<img>` ≥3 张；④ 单张宽 ≥800px 的图且文本 ≤5 条。拼接页在 PRD 必须按 [PRD-template.md](references/PRD-template.md) 加标识。
- **严格字段**：字段标签须出现在 `texts` 中，以"："或":"结尾，或匹配常见后缀（名称/编号/状态/时间/日期/类型/分类/部门/创建时间/更新时间/手机/邮箱/地区/标签/级别）。类型推断见 G2；`strict_fields` 条目：`{"name":"","label":"客户名称：","type":"输入框(input)","required":"待确认","default_value":"待确认","note":"字段标签来源于页面文本，类型/必填/默认值需对照原型确认","source":"page_text"}`。
- **筛选区域 `filter_area`**：文本含筛选关键词（筛选/过滤/查询条件/搜索条件/查询/检索/filter/search/query）或筛选按钮（查询/搜索/重置/清空/search/filter/reset/clear）且存在下拉/输入/日期控件时识别；`filter_fields` 含 `label`/`control_type`/`required`/`default_value`/`note`，`filter_actions` 提取按钮文字；坐标三重证据与降级见 [解析引擎说明.md](references/解析引擎说明.md)。

### 1.4 选择页面范围（G1、G7）

```bash
python3 scripts/parse_axure.py <原型目录> --list-pages        # 展示带序号清单（文本/控件/交互数量）
python3 scripts/parse_axure.py <原型目录> --list-pages-group  # 页面 >15 页或按模块分组展示
```

展示清单与解析摘要后**暂停等待用户回复**，选择语法：`all` 全部；`1,3,5` 按序号多选；`2-6` 闭区间；`概述,业务.html` 按页面名（带不带 `.html` 均可）；`1,3-5,概述` 混合。

拿到选择后用 `--pages <spec>` 重新解析：

```bash
python3 scripts/parse_axure.py <原型目录> --pages "1,3-7" --json > prototype.json
```

过滤后 `pages` 只保留选中页面，`total_pages`/`selected_page_count`/`selected_indices` 同步更新，`page_tree` 保留完整层级；后续步骤都基于这份 JSON。

边界：用户未指定页面时不得默认 `all`（G1）；回复 `all`/全部则跳过过滤；无法识别的项脚本向 stderr 打印警告并忽略，全部失败时 exit code 2 退出，此时重新解释语法请用户再选；单个 HTML 无页面可选直接进入 1.5；MasterGo/蓝湖画板即页面；用户选完可在生成前重新给选择字符串并重跑。

### 1.5 询问要生成的交付物（G7）

基于过滤后的 JSON 展示页面树与摘要，暂停等用户确认交付物范围（可多选）：

| # | 交付物 | 格式 | 要点 |
| --- | --- | --- | --- |
| 1 | PRD（产品需求文档） | md | 7 章节：文档信息/产品概述/页面结构/功能需求/非功能需求/页面流程图/附录 |
| 2 | 功能清单 | xlsx | 8 列：功能编号/模块/功能名称/功能描述/优先级/所属页面/关联功能/备注，按页面分组 |
| 3 | 测试用例 | xlsx | 8 列：用例编号/模块/功能点/用例标题/前置条件/测试步骤/预期结果/优先级，按模块分组 |
| 4 | 数据字典 | md | 9 列字段表：字段名/中文名/类型/长度/必填/默认值/说明/所属页面/备注 |
| 5 | 页面跳转关系图 | md | Mermaid 流程图 + 跳转详表 + 孤立页面清单 |
| 6 | 用户故事 | md | 角色定义 + 故事地图 + 详表 + 验收标准汇总 |
| 7 | 开发计划 | md | 模块拆分表 + 4 里程碑 + 风险项 |
| 8 | 系统概要说明书 | md | 项目背景/建设目标/总体架构/模块划分/接口概要/非功能需求/实体概要 |
| 9 | 详细说明书 | md | 按模块展开功能构成/处理流程/交互规则/异常处理/接口详细说明 |
| 10 | 数据库设计说明书 | md | 设计原则/逻辑模型/ER 图/物理表/字段/索引/数据安全 |
| 11 | 试运行报告 | md | 试运行准备/执行/结果/问题整改/上线建议/结论 |
| 12 | 维护手册 | md | 维护组织/日常巡检/故障处理/变更发布/安全合规/应急预案 |
| 13 | 操作手册 | md | 系统访问/角色权限/功能操作/常见场景/常见问题 |
| 14 | 应用软件清单 | md | 基础软件/业务应用模块/接口依赖/版本许可/部署关系 |
| 15 | 系统参数配置说明 | md | 配置方式/参数清单/敏感参数/变更流程/环境差异 |
| 16 | 培训计划 | md | 培训目标/对象/需求分析/课程大纲/组织日程/考核评估 |
| 17 | 服务计划 | md | 服务范围/组织职责/服务内容/SLA/服务流程/应急与改进 |
| 18 | 功能与性能测试报告 | md | 功能测试与性能测试写在同一份 `测试报告.md`（执行结果/缺陷/性能指标/瓶颈/上线建议） |
| 19 | 自定义组合 | 用户指定 | 按用户要求 |

跳过询问直接生成（仍需展示解析摘要确认范围）：用户已明确指定交付物（"生成 PRD"）；已指定输出格式（xlsx/Markdown/Word）则不问格式；只说"分析这个原型"未指定 → 必须询问；说"生成所有交付物"→ 生成全部 18 类；同时要功能+性能报告 → 只出一份 `测试报告.md`（G6）；解析页面数与用户描述严重不符（说 3 页实际 20 页）→ 暂停告知差异确认后再继续。

### 1.6 生成交付物（G2–G8）

**分工**：`references/` 规范给模型读（列定义/结构/便签规则/优先级，决定"生成什么样子"）；`scripts/` 给机器执行（可独立跑，产出可打开的 xlsx/md，决定"怎么生成"）。不要把代码塞进 reference。

| 交付物 | reference 规范 | 生成脚本 / 参数 |
| --- | --- | --- |
| PRD | `references/PRD-template.md` | 模型 inline（无独立脚本） |
| 功能清单 | `references/功能清单.md` | `scripts/generate_feature_list.py` |
| 测试用例 | `references/测试用例.md` | `scripts/generate_test_cases.py` |
| 数据字典 | `references/数据字典.md` | `scripts/generate_data_dict.py` |
| 开发计划 | `references/开发计划.md` | `scripts/generate_dev_plan.py` |
| 页面跳转关系图 | `references/页面跳转关系图.md` | `scripts/generate_page_flow.py` |
| 用户故事 | `references/用户故事.md` | `scripts/generate_user_stories.py` |
| 系统概要说明书 | `references/系统概要说明书.md` | `generate_spec_docs.py --doc-type system-overview` |
| 详细说明书 | `references/详细说明书.md` | `generate_spec_docs.py --doc-type detailed-design` |
| 数据库设计说明书 | `references/数据库设计说明书.md` | `generate_spec_docs.py --doc-type database-design` |
| 试运行报告 | `references/试运行报告.md` | `generate_spec_docs.py --doc-type trial-run-report` |
| 维护手册 | `references/维护手册.md` | `generate_spec_docs.py --doc-type maintenance-manual` |
| 操作手册 | `references/操作手册.md` | `generate_spec_docs.py --doc-type operation-manual` |
| 应用软件清单 | `references/应用软件清单.md` | `generate_spec_docs.py --doc-type application-inventory` |
| 系统参数配置说明 | `references/系统参数配置说明.md` | `generate_spec_docs.py --doc-type system-parameters` |
| 培训计划 | `references/培训计划.md` | `generate_spec_docs.py --doc-type training-plan` |
| 服务计划 | `references/服务计划.md` | `generate_spec_docs.py --doc-type service-plan` |
| 功能与性能测试报告 | `references/测试报告.md` | `generate_spec_docs.py --doc-type test-report` |

生成脚本统一参数 `<解析JSON> [输出路径]`（默认输出到 CWD）：

```bash
python3 scripts/parse_axure.py <原型目录> --pages "1,3-7" --json > prototype.json
python3 scripts/generate_feature_list.py prototype.json output/功能清单.xlsx
python3 scripts/generate_spec_docs.py prototype.json output/详细说明书.md --doc-type detailed-design --project-name "实例管理系统" --version v1.1.0
```

十一类说明书/手册/计划/报告共用 `scripts/generate_spec_docs.py`，`--doc-type` 取值见上表；生成前必须读对应 reference（G8）。推断逻辑在各脚本的 `infer_*` 函数中，要调整就改脚本。

**优先由 PRD 生成培训计划/服务计划/测试报告**（仅这三类支持 PRD 输入，可叠加原型 JSON；其余仍需解析 JSON）：

```bash
python3 scripts/generate_spec_docs.py output/PRD.md output/培训计划.md --doc-type training-plan
python3 scripts/generate_spec_docs.py prototype.json output/测试报告.md --doc-type test-report --prd output/PRD.md
```

PRD 只提供"应培训/应服务/应测试什么"，真实时间、人员、执行结果、指标与结论必须来自实际记录，未提供时标"待确认/待执行"（G5）。

**生成要点**：PRD 由模型 inline 生成（结构灵活），其余 17 类优先跑脚本；PRD 功能需求在"功能描述"后按 `references/PRD-template.md` 增加「截图」（用户另行提供的现状截图）与「相关页面」（本项目原型截图，导出到 `output/screenshots/` 并以相对路径引用）小节，无素材则省略——**写 PRD 前必须询问**（G4）：① 原型自带页面图片直接复制/导出；纯 HTML 无 `<img>` 时问"是否将各页渲染为全页截图嵌入"（可用 Playwright/Chrome headless），同意后渲染、拒绝则省略「相关页面」；② 问用户是否有现状界面截图并复制到 `output/screenshots/`，无则省略「截图」。测试用例编号全局递增不按模块重置；数据库设计不生成无业务字段的空表，无法建表的页面列入附录"未纳入表设计"；十一类文档生成后复核"待确认"项；用户要求的输出格式与默认不同（如测试用例要 md）时按对应 reference 列结构 inline 生成；功能测试报告与性能测试报告合并规则见 G6。

### 1.7 输出文件管理

- 所有输出放在原型目录下 `output/`（用户指定位置则保存到指定位置）。
- 单文件命名：`PRD.md`、`功能清单.xlsx`、`测试用例.xlsx`、`数据字典.md`、`页面跳转关系图.md`、`用户故事.md`、`开发计划.md`、`系统概要说明书.md`、`详细说明书.md`、`数据库设计说明书.md`、`试运行报告.md`、`维护手册.md`、`操作手册.md`、`应用软件清单.md`、`系统参数配置说明.md`、`培训计划.md`、`服务计划.md`、`测试报告.md`。
- xlsx 各自独立，主表 + 副表「说明」共 2 张 sheet，不把不同交付物合并进同一 xlsx；md 各自独立单文件，唯一例外是功能测试+性能测试合并的 `测试报告.md`（G6）。

### 1.8 可选：调用 requirement-analysis 做需求澄清（G10）

**触发**：1.7 归档完成后。已生成 `output/PRD.md` / `output/功能清单.xlsx` / `output/用户故事.md` 任一即可询问；仅生成页面跳转关系图/数据字典/开发计划时仍可问，但说明"需求澄清对 PRD/功能清单类交付物收益更大"。

主动询问用户：A. 调用 `requirement-analysis`（对已生成 PRD/功能清单做需求澄清、冲突检测、INVEST 评估）；B. 跳过结束。用户选 A 后用 `use_skill` 调用 `requirement-analysis`，传入：

- 数据来源文件：`output/PRD.md`（主输入）、`output/功能清单.xlsx`、`output/用户故事.md`（若已生成）、`output/_prototype.json`（解析 JSON，供读取原始页面数据）
- 原型信息：原型目录路径、工具类型、页面数、页面树
- 本次生成范围：用户在步骤 1.4 选中的页面集合

接管后执行其 8 阶段（文档扫描→解析→功能提取→智能整合→需求澄清→用户确认→生成 PRD→可选推送），产出 `output/PRD.md`（覆盖初版）、`output/需求澄清报告.md`、`output/质量评估报告.md`（后两者若该 skill 支持）。

**边界**：选 B 直接结束；skill 未安装 → 检测 `~/.atomcode/skills/requirement-analysis/` 是否存在，不存在则告知"requirement-analysis skill 未安装，跳过需求澄清，可手动安装后重试"并结束；调用失败 → 告知错误并说明"当前交付物保留在 output/ 目录"，流程结束；用户已明确说"调用 requirement-analysis/进行需求澄清"→跳过询问直接调用，明确说"不需要"→跳过整个 1.8；PRD 未生成但功能清单已生成仍可调用（以功能清单为主输入反推 PRD）；仅生成页面跳转关系图时建议先选生成 PRD。

## 2. 便签/备注说明的纳入

解析脚本已提取 Axure 便签（`id` 后缀 `_ann` 的 div）和"备注"开头的矩形/文本，归入每页 `notes`。所有交付物都应纳入 `notes`，具体方式见各 reference 的"便签/备注说明的纳入"章节：PRD → 功能需求"备注说明"与附录便签汇总；功能清单 → 独立功能条目或备注列；测试用例 → 业务规则用例或前置条件；数据字典 → "说明"/"备注"列；页面跳转关系图 → 跳转条件与备注列；用户故事 → 独立故事/验收标准/角色识别依据；开发计划 → 工时估算与风险评估；培训计划/服务计划/测试报告 → 培训重点、服务范围/SLA、测试范围/性能场景/缺陷描述或待确认项。每份交付物末尾"数据来源说明"标注已纳入便签/矩形内备注。

## 3. 注意事项

- 默认中文，用户要求英文则切换；解析前用 `os.path.exists` 检查 `data/document.js` 判断完整目录或单文件。
- 内容不足以明确功能时基于页面结构和控件类型做合理推断并标注"（推测）"；原型未体现的内容标"待补充"（不得编造，G2/G5）。
- xlsx 用 `openpyxl` 生成；用户要 Word 版 PRD 用 `python-docx`。

## 4. 边界条件与异常处理

原则：即使原型不完整也交付一份降级版文档，不静默失败（G9）。

| 情况 | 处理 |
| --- | --- |
| 路径不存在 | 报告用户 + glob 父目录搜候选让用户选，不自行假设路径 |
| parse_axure.py 报错 | 单独跑一次捕获 stderr 展示 + 直接读 HTML 提取 `<span>` 文本和控件注释（标注"降级输出，未含交互/树结构"）；降级也失败则终止告知 |
| `files/<页面名>/data.js` 缺失 | 仅 HTML 解析，标注"本页无 data.js，交互事件未提取" |
| 页面 HTML 无 `<span>` 文本 | 标注"本页无可见文本，可能为纯图片/流程图页面"，功能描述写"（待补充）" |
| `document.js` 解析后页面数为 0 或树构建失败 | 降级扁平扫描 glob `*.html`（排除 index/start），标注"层级关系待补充" |
| `output/` 不可写 | 尝试用户指定路径 → CWD → /tmp/，告知实际保存路径 |
