# Engineering Feedback & Evolution / 工程反馈与演化
2026-12-08 | Long-term proposal / 长期规划

Conceptual model EI=f(L,K,D,T,P,V,F): language model, engineering knowledge, data, tools, physical principles, validation and feedback. Not an empirically validated intelligence metric. / 概念模型：语言模型、工程知识、数据、工具、物理原理、验证与反馈；不是经过实证的智能度量。

## Design evolution / 方案演化
Generate → Simulate → Validate → Evaluate → Optimize → Feedback. / 生成→模拟→验证→评价→优化→反馈。
x(t+1)=Phi(x(t),F(t)). Minimize weighted normalized error, cost and risk minus performance, subject to physical equality and inequality constraints. Weights and normalization are explicit; safety constraints are hard constraints, not tradeable penalties. / 在物理等式及不等式约束下，最小化归一化误差、成本、风险并提高性能；权重与归一化明确，安全约束不可用性能抵消。
Record baseline, candidate, objective, solver version, constraints, convergence and stop criteria. / 记录基准、候选、目标、求解器版本、约束、收敛与停止条件。

## Skill evolution / 技能演化
S(t+1)=Psi(S(t),K(t),F(t),V(t)). Feedback proposes changes; it does not directly change production code or physical rules. / 反馈提出变更建议，不直接修改生产代码或物理规则。
Observer collects permitted evidence; evaluator compares benchmarks; optimizer proposes revisions; human reviewer approves versioned release after regression tests. / 观察器收集获准证据，评价器比较基准，优化器提出修订，人工审核并经回归测试后发布。
Separate numerical verification, physical validation and professional review. Never equate passing tests with certification. / 区分数值核验、物理验证及专业审核，不将测试通过等同认证。
No autonomous self-modification, unauthorized training on customer data, or automatic promotion. / 禁止自主修改生产系统、未经授权使用客户数据训练及自动上线。
