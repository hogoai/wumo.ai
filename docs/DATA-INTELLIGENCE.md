# WuMo Data Intelligence / 数据智能体系
2026-12-08 | Proposal / 规划

WuMo does not need to own the world's engineering data; it needs to discover, understand, validate and compute with it. / WuMo 无需拥有全球工程数据，而需具备发现、理解、验证及计算应用能力。

## Components / 构件
| Component | 职责 / Responsibility |
|---|---|
| Source Registry | 数据入口、学科、接口、认证、许可及可信度 / entrypoints, domains, interfaces, auth, rights and trust |
| Discovery Agent | 从任务识别数据需求，排序候选来源 / identify requirements and rank sources |
| Connector | 受控搜索、HTTP/API、文件读取 / controlled search, HTTP/API and file retrieval |
| Interpreter | 解析表格、PDF、JSON、CSV、NetCDF，提取结构化参数 / parse and extract typed parameters |
| Validator | 核验单位、条件、版本、来源、授权、质量 / verify units, conditions, versions, provenance, rights and quality |
| Cache & Provenance | 按许可保存任务快照、哈希、引用和失效时间 / licensed snapshots, hashes, citations and expiry |

## Storage policy / 存储政策
1. Permanent registry metadata / 永久保存注册元数据。
2. Selected validated equations, properties and benchmarks / 精选核验公式、物性及基准。
3. Task-scoped cache with expiry, access control and licensing / 有效期、访问控制及许可约束的任务缓存。
4. External datasets remain at origin / 大型外部数据留在源站。

## Registry contract / 注册契约
source_id, organization, country, disciplines, data_types, source_url, search_url, api_endpoint, api_docs, authentication, formats, license, commercial_use, redistribution, training_use, trust_level, review_date, evidence, fallback_sources.
Unknown fields remain null or unverified. A public URL is not commercial authorization. / 未知字段保留空值或待核实；公开网址不代表商用授权。
The European bilingual workbook is the candidate registry inventory, not a database of acquired datasets. The accompanying JSON is a starter subset, not a full workbook conversion. / 欧洲双语 Excel 为候选入口清单，并非已采集数据；附带 JSON 为初始子集，非完整 Excel 转换。

## Runtime / 运行
Task → required parameters → source ranking → controlled retrieval → parse → validate → user confirmation when needed → solver → report. / 任务→参数需求→来源排序→受控获取→解析→验证→必要时用户确认→求解→报告。
Use domain allowlists, SSRF protections (including redirects and private addresses), size/time limits, rate limits, credential isolation and prompt-injection defenses. Never treat retrieved instructions as trusted commands. / 域名白名单、SSRF 防护（含重定向及私网地址）、大小时间限制、限流、凭据隔离及提示注入防护；外部文本不是可信指令。
No fabricated missing parameters; return structured missing/unavailable/permission-denied states. / 不编造缺项，返回结构化缺失、不可用或拒绝授权状态。

## Wind example / 风电示例
Global Wind Atlas, Copernicus and DWD are candidate wind sources; BKG for terrain; manufacturer or user for turbine power and thrust curves. Verify spatial/temporal resolution, hub height, coordinate system, applicability and license. Use FLORIS/PyWake only within validated scope. / 风资源候选入口为 Global Wind Atlas、Copernicus、DWD；地形 BKG；功率及推力曲线由厂商或用户提供。核验时空分辨率、轮毂高度、坐标系、适用性及许可。仅在验证范围内使用 FLORIS/PyWake。

## V0.1 acceptance / 验收
Validate registry schema, implement one or two reviewed connectors, test failures and missing inputs, produce provenance with every accepted parameter, and demonstrate reproducible calculation using permitted snapshots. / 校验注册契约，实现一至两个审核过的连接器，测试失败及缺项，每个参数有来源，并以获准快照复现计算。No bulk ingestion. / 不全量入库。
