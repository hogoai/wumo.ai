# Engineering Skill Framework / 工程技能框架
2026-12-08 | Proposal / 规划

A skill is a versioned engineering workflow, not merely a prompt or tool call. / 技能是版本化工程工作流，不只是提示词或工具调用。
Model reasons; Agent organizes; Skill defines workflow; Tool executes; Data supplies facts; Rule constrains; Validation checks. / 模型推理、智能体组织、技能定义流程、工具执行、数据提供事实、规则约束、验证核查。

| Skill class / 类型 | Responsibility / 职责 |
|---|---|
| Research 检索 | Discover and validate sources / 发现与核验来源 |
| Modeling 建模 | Geometry, mathematical and physical representation / 几何、数学及物理模型 |
| Simulation 仿真 | Registered solver execution / 注册求解器执行 |
| Design 设计 | Candidate generation under constraints / 约束下生成方案 |
| Optimization 优化 | Objective and constraint driven comparison / 目标及约束驱动比较 |
| Export 导出 | Reports, drawings and structured artifacts / 报告、图纸及结构化产物 |

## Contract / 契约
```json
{
 "skill_id":"energy.wind.wake_analysis",
 "version":"0.1.0",
 "status":"proposed",
 "required_inputs":["wind_speed","wind_direction","turbine_layout","thrust_coefficient_curve","turbine_power_curve"],
 "candidate_tools":["FLORIS","PyWake"],
 "validation_required":true,
 "human_review_required":true,
 "outputs":["wake_velocity_deficit","wake_loss","power_estimate"]
}
```
Production contracts additionally specify typed units, input/output schemas, tool versions, data-source IDs, preconditions, permissions, resource limits, error states, applicable physical assumptions and benchmark IDs. / 正式契约还需类型化单位、输入输出模式、工具版本、数据源 ID、前置条件、权限、资源限制、错误状态、物理假设及基准 ID。

## Execution / 执行
Registry → validate request → resolve approved tools/data → execute deterministic steps → validate output → report. / 注册→校验请求→解析获准工具与数据→确定性执行→结果核验→报告。
Begin with mechanics.cantilever.tip_load as a deterministic skill; later compose wind research, modeling, simulation, optimization and export. / 先实现确定性悬臂梁技能，再组合风电检索、建模、仿真、优化及导出。
Acceptance: typed contracts, version pinning, invalid-input rejection, benchmark tests, provenance, no unauthorized tool calls. / 验收：类型契约、版本固定、拒绝无效输入、基准测试、溯源及禁止越权调用。
