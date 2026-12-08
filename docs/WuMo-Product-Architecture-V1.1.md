# WuMo.ai Product Strategy & Technical Architecture V1.1
# WuMo.ai 产品规划与技术架构 V1.1

2026-12-08 | Proposed development baseline / 待审核研发基线

This revision builds on [V1.0](WuMo-Product-Architecture-V1.0.md), the European data-source discussion and the Berlin AI PCB Design discussion. It preserves the existing landing page and is not an implementation claim. / 本版基于 V1.0、欧洲数据源讨论及柏林 AI PCB Design 讨论，保留现有首页，不代表功能已经实现。

## Mission / 使命
Understand. Simulate. Optimize. — Intelligence for the Physical World.
理解、模拟、优化物理世界。长期探索受控演化（Evolve），不立即更改品牌标语。
WuMo starts as an AI-native physical computing platform and evolves toward AI-native engineering workflows. AI organizes engineering work; professional solvers calculate; verified data supplies facts; rules constrain; evidence validates. / 从 AI 原生物理计算平台逐步发展为 AI 原生工程工作流平台。AI 组织任务，专业求解器计算，核验数据提供事实，规则约束，证据验证。

## Portfolio / 产品体系
| Physical disciplines / 物理学科 | Industry solutions / 行业方案 |
|---|---|
| Mechanics 力学; Fluids 流体; Electromagnetics 电磁; Materials 材料; Thermodynamics 热力学; Multiphysics 多物理场 | Energy 能源; Mobility 交通; Industrial 工业; Spatial 空间 |

Multiphysics is cross-disciplinary coupling. Industry solutions reuse shared skills and engines. PCB is an architectural inspiration, not a new product commitment. / 多物理场是跨学科耦合；行业方案复用技能与引擎。PCB 是架构启示，不新增产品承诺。

## Architecture / 架构
```mermaid
flowchart TD
 U[Interaction and Workspace] --> A[AI Intelligence and Orchestration]
 A --> S[Engineering Skills]
 S --> D[Data Intelligence]
 S --> T[Engineering Tools]
 D --> T
 T --> P[Physics Engines]
 T --> W[World Models and external tools]
 P --> V[Validation and Evolution]
 W --> V
 V --> R[Reports and human review]
 V --> S
 C[Platform Core] --- A
 C --- D
 C --- T
 C --- V
```
| Layer / 层 | Responsibility / 职责 |
|---|---|
| Interaction 交互 | Natural language, workspace, modeling and project views / 自然语言、工作空间、建模与项目视图 |
| Intelligence 智能 | LLM reasoning, task planning, orchestration, later agents / 模型推理、任务规划、调度及后续智能体 |
| Skills 技能 | Typed reusable engineering workflows / 类型化可复用工程工作流 |
| Data Intelligence 数据智能 | Registry, discovery, connectors, parsing, permission and quality checks / 注册、发现、连接、解析、许可与质量核验 |
| Tools 工具 | Physics solvers, world models, CAD/CAE/EDA adapters / 物理求解器、世界模型及专业软件适配 |
| Validation & Evolution 验证演化 | Benchmarks, constraints, optimization, feedback, reviewed skill versions / 基准、约束、优化、反馈及审核后的技能版本 |

Platform Core is cross-cutting: API gateway, authentication, workspace, project store, engine registry/router, job manager, reports, audit logs, security and resource quotas. / 平台底座贯穿各层：API、认证、工作空间、项目存储、引擎注册与路由、任务管理、报告、审计、安全与资源配额。

## Workflow / 工作流
Describe → Understand → Discover → Configure → Simulate → Validate → Optimize → Report → Feedback. / 描述→理解→发现数据→确认配置→模拟→验证→优化→报告→反馈。
Missing critical inputs block execution. Record original units and normalize to SI. Separate AI explanations from solver results; world-model predictions are not validated numerical results. / 关键参数缺失阻止执行；保留原始单位并转换 SI；AI 解释与求解结果分离；世界模型预测不是已验证数值结果。

## Data and skills / 数据与技能
See [Data Intelligence](DATA-INTELLIGENCE.md), [Engineering Skills](ENGINEERING-SKILLS.md), [Evolution](EVOLUTION-ENGINE.md), [Berlin notes](BERLIN-PCB-2026-12-08.md) and [Roadmap](DEVELOPMENT-ROADMAP.md).
External data stays at source by default; retain registry metadata, licensed task snapshots, selected validated properties and benchmarks. / 外部数据默认留在源站，仅保存注册元数据、获准的任务快照、精选核验物性及基准。
Skills define inputs, outputs, tools, constraints, validation and versions; tools perform concrete operations. / 技能定义输入输出、工具、约束、验证及版本；工具执行具体操作。

## Technical and commercial MVP / 技术与商业 MVP
Technical MVP: V1.0 rectangular cantilever, Euler–Bernoulli, L=2 m, b=.05 m, h=.1 m, E=210 GPa, F=500 N; I=4.1666667e-6 m4, deflection=1.5238095 mm, stress=12 MPa. Relative tolerance 1e-6; test invalid inputs, zero load, units, sign and scaling. Excludes self-weight, shear, buckling, plasticity and connection flexibility. / 保留 V1.0 悬臂梁基准及适用范围，不宣称结构认证。
Proposed commercial MVP: Wind Farm Designer V1, scoped preliminary layout, wake and AEP comparison; FLORIS/PyWake candidates, verified wind and turbine curves, explicit uncertainty. / 建议首个商业 MVP 为风电场初步布局、尾流及年发电量比较；候选 FLORIS/PyWake，核验风资源与风机曲线并说明不确定性。商业优先级仍需需求验证。

## Implementation / 实施
Modular monolith: Python, FastAPI, Pydantic, pytest; NumPy/SciPy/Pint as needed; HTTPX for controlled connectors; SQLite prototype, PostgreSQL when needed. Preserve V1.0 API health, engines, runs, run report. Add typed source and skill contracts before autonomous orchestration. / 模块化单体，保留 V1.0 API，先建立数据源及技能契约再做自主调度。
Run records include engine and skill versions, input snapshot, source provenance, units, assumptions, validation, warnings and artifacts. / 运行记录包括引擎及技能版本、输入快照、来源、单位、假设、验证、警告及产物。
No arbitrary code execution, secrets in repository, unrestricted network access or automatic promotion of generated skills. Apply isolation, GDPR review, quotas, licensing and human review. / 禁止任意代码执行、密钥入库、无限制联网及生成技能自动上线；落实隔离、GDPR 审查、配额、许可及人工审核。

## Status / 状态
Main tree inspected 2026-12-08: static index.html, README, CNAME, logo assets and V1.0 document. No backend implementation visible in that tree. Live deployment and browser runtime not tested. / 已检查 main 文件树，仅见静态首页、README、CNAME、标志资源及 V1.0 文档；未见后端实现，未测试线上部署及浏览器。
Next: minimal FastAPI health endpoint, typed cantilever contract and tests; no landing-page changes. / 下一步：最小 FastAPI 健康检查、悬臂梁契约与测试，不改首页。
