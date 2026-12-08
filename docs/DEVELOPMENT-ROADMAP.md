# Development Roadmap / 研发路线图
2026-12-08 | Proposed sequence / 建议顺序

| Phase | Deliverable / 交付 | Acceptance / 验收 |
|---|---|---|
| 1 | Architecture V1.1 / 架构 | Reviewed bilingual docs / 双语文档审核 |
| 2 | Platform Core / 平台底座 | FastAPI health, typed contracts, tests / 健康检查、契约测试 |
| 3 | Mechanics technical MVP / 力学技术原型 | V1.0 cantilever benchmark and errors / 悬臂梁基准及异常测试 |
| 4 | Data Intelligence V0.1 / 数据智能 | Registry and 1–2 approved connectors, provenance / 注册表、连接器及溯源 |
| 5 | Engineering Skills / 工程技能 | Typed registry, deterministic skill execution / 类型注册与确定性执行 |
| 6 | Wind Farm Designer V1 / 风电商业原型 | Validated scoped wake/AEP comparisons and user feedback / 限定范围尾流及发电量验证、用户反馈 |
| 7 | Engineering Agent / 工程智能体 | Confirmed plans, bounded tool execution, failure handling / 确认计划、受限调用及异常处理 |
| 8 | Validation & Optimization / 验证优化 | Constraint checks and reproducible optimization / 约束检查及可复现优化 |
| 9 | World Models / 世界模型 | Adapter, provenance, prediction labels / 适配、来源及预测标记 |
| 10 | Evolution / 演化 | Reviewed versioned improvements and regression gates / 审核版本改进及回归门槛 |
| 11 | Multiphysics & expansion / 多物理场及扩展 | Coupled benchmark and industry demand / 耦合基准及行业需求 |

Basic validation and security are mandatory from Phase 2, not deferred to Phase 8. / 基础验证及安全自第二阶段开始，不推迟至第八阶段。
Next task only: inspect local environment, implement minimal FastAPI health and typed cantilever input contract with tests. No homepage change, no external solver or autonomous agent yet. / 下一项仅检查本地环境、实现最小健康检查及悬臂梁输入契约与测试；不改首页，不引入外部求解器或自主智能体。
ChatGPT, Claude and Codex should read the reviewed baseline, preserve unrelated changes, use branches and PRs, report tests and distinguish planned from implemented. / 各 AI 助手读取审核基线，保留无关修改，使用分支与 PR，报告测试并区分规划和实现。
