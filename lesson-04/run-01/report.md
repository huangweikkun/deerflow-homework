# 企业知识库 RAG 选型研究报告

结构检查通过；仍待人工核验语义。离线教学：固定公开快照 + 明确标注的合成内部材料；确定性流程和人工证据矩阵，无 LLM 调用。

## 研究范围
比较企业知识库 RAG 方案 A、B、C，面向内部研发知识检索，按效果、部署、权限、成本、维护分析。仅用课程固定资料，交付技术报告、管理层摘要与证据清单。

## 管理层摘要
- [claim_01] pgvector 0.8.0 默认执行精确最近邻搜索（perfect recall），也可以添加 HNSW、IVFFlat 等近似索引，以召回换速度；这只是索引行为说明，不能当作 RAG 业务效果排名。（supported）；条件：仅适用于 pgvector 0.8.0 README 索引章节：不建索引时按精确搜索返回，建立近似索引后查询结果会变化；文档未给业务数据、查询集或指标口径。
- [claim_02] “pgvector 不支持迭代索引扫描”的旧观点只在 0.7.4 部分片段范围内成立，不能外推到所有版本；0.8.0 已提供迭代索引扫描，并以 hnsw.max_scan_tuples、ivfflat.max_probes 限制扫描量。（conflict）；条件：旧观点来自 src_06 对 pgvector 0.7.4 README 部分片段的阅读，并做了跨版本泛化；对照材料是 0.8.0 官方 README。属于版本与阅读范围差异，不是同一版本官方资料互相矛盾；合成材料不能当作权威反证。
- [claim_03] 在现有课程资料下，无法判断 Chroma 0.5.20（A）、Qdrant 1.12.1（B）、pgvector 0.8.0（C）哪种方案总成本最低。（insufficient）；条件：资料范围固定为四份公开 README 快照加两份合成材料（src_05 需求说明、src_06 旧版备忘）；未提供统一硬件、数据量、并发、模型费用与运维工时，也没有任何实测或报价数据。

## 选型比较矩阵
课程预置的资料整理，用于演示未知项与证据定位；不是产品测评或模型自动评分。
| 维度 | A Chroma | B Qdrant | C pgvector |
|---|---|---|---|
| 效果 | 没有统一业务效果数据<br>需同一语料、检索和生成指标  | 没有统一业务效果数据<br>不能根据部署示例推断效果  | 文档区分默认精确搜索与近似索引<br>0.8.0 文档说明，不是 RAG 实测排名 [src_03](report.html#source-src_03) |
| 部署 | README 展示 Python 内存原型入口<br>0.5.20 示例，生产部署仍待核查 [src_01](report.html#source-src_01) | README 展示本地 Docker 启动入口<br>1.12.1 示例，生产参数仍待核查 [src_02](report.html#source-src_02) | 当前选取片段没有核验完整安装流程<br>需阅读安装章节并实测环境  |
| 权限 | 项目组隔离是否满足尚未验证<br>合成材料仅定义业务需求 [src_05](report.html#source-src_05) | 项目组隔离是否满足尚未验证<br>需求不是产品能力证据 [src_05](report.html#source-src_05) | 项目组隔离是否满足尚未验证<br>需独立验证配置与访问边界 [src_05](report.html#source-src_05) |
| 成本 | 总成本未知<br>缺硬件、负载、模型与运维口径 [src_05](report.html#source-src_05) | 总成本未知<br>没有统一报价与用量数据 [src_05](report.html#source-src_05) | 总成本未知<br>不能从开源或现有数据库推断最低成本 [src_05](report.html#source-src_05) |
| 维护 | 固定教学版本 0.5.20<br>无升级成本或生产运维评估 [src_01](report.html#source-src_01) | 固定教学版本 1.12.1<br>无升级成本或生产运维评估 [src_02](report.html#source-src_02) | 核对 0.7.4 与 0.8.0 的版本范围<br>不能把旧版片段的缺项泛化到所有版本 [src_03](report.html#source-src_03) [src_04](report.html#source-src_04) |

## 逐条核验

### claim_01 pgvector 0.8.0 默认执行精确最近邻搜索（perfect recall），也可以添加 HNSW、IVFFlat 等近似索引，以召回换速度；这只是索引行为说明，不能当作 RAG 业务效果排名。
状态：supported。条件：仅适用于 pgvector 0.8.0 README 索引章节：不建索引时按精确搜索返回，建立近似索引后查询结果会变化；文档未给业务数据、查询集或指标口径。
依据与限制：src_03 原文直接区分两种行为：默认精确搜索、加索引后以召回换速度，并列出支持的索引类型。“perfect recall”只描述无索引时的精确匹配，不是业务召回率；文档没有延迟、成本或效果对比数据，因此不能当作 RAG 业务效果排名。
- [src_03](report.html#source-src_03) · src_03:L203-L214 · support

> ## Indexing

By default, pgvector performs exact nearest neighbor search, which provides perfect recall.

You can add an index to use approximate nearest neighbor search, which trades some recall for speed. Unlike typical indexes, you will see different results for queries after adding an approximate index.

Supported index types are:

- [HNSW](#hnsw)
- [IVFFlat](#ivfflat)

## HNSW

### claim_02 “pgvector 不支持迭代索引扫描”的旧观点只在 0.7.4 部分片段范围内成立，不能外推到所有版本；0.8.0 已提供迭代索引扫描，并以 hnsw.max_scan_tuples、ivfflat.max_probes 限制扫描量。
状态：conflict。条件：旧观点来自 src_06 对 pgvector 0.7.4 README 部分片段的阅读，并做了跨版本泛化；对照材料是 0.8.0 官方 README。属于版本与阅读范围差异，不是同一版本官方资料互相矛盾；合成材料不能当作权威反证。
依据与限制：src_06 自述只读部分旧版片段、未读后续版本与源码，且从单一片段推广到“所有版本”；src_03 的 0.8.0 原文说明过滤在索引扫描之后应用，可启用 iterative index scans 直到结果足够或达到扫描上限。因此旧观点只能限定在未含该能力的版本或未启用该配置的场景；文档仍未提供实测延迟与召回数据。
- [src_06](report.html#source-src_06) · src_06:L3-L6 · context

> 当时的范围：仅看过 pgvector 0.7.4 README 的部分片段，未阅读后续版本、发布记录或源码。
待核验旧观点：“pgvector 不支持 iterative index scans，因此所有版本遇到过滤不足都只能手动调参。”
核验任务：该观点带有跨版本泛化；请与 pgvector 0.8.0 原文对照。不能把本合成观点当成权威反证。
记录限制：没有统一基准、实测延迟、召回率或成本记录。没有读取到某项说明，不等于证明产品没有该功能。
- [src_03](report.html#source-src_03) · src_03:L480-L485 · support

> *Added in 0.8.0*

With approximate indexes, queries with filtering can return less results since filtering is applied *after* the index is scanned. Starting with 0.8.0, you can enable iterative index scans, which will automatically scan more of the index until enough results are found (or it reaches `hnsw.max_scan_tuples` or `ivfflat.max_probes`).

Iterative scans can use strict or relaxed ordering.


### claim_03 在现有课程资料下，无法判断 Chroma 0.5.20（A）、Qdrant 1.12.1（B）、pgvector 0.8.0（C）哪种方案总成本最低。
状态：insufficient。条件：资料范围固定为四份公开 README 快照加两份合成材料（src_05 需求说明、src_06 旧版备忘）；未提供统一硬件、数据量、并发、模型费用与运维工时，也没有任何实测或报价数据。
依据与限制：src_05 明确列出总成本缺口，并声明未做性能测试；缺少统一工作负载、报价口径与运维工时，总成本既无法计算也无法比较，只能说明还缺哪些输入。不能按开源协议或部署方式推断成本高低。
- [src_05](report.html#source-src_05) · src_05:L3-L7 · context

> 业务场景：内部研发知识检索。候选 A=Chroma 0.5.20，B=Qdrant 1.12.1，C=pgvector 0.8.0；这些仅是固定教学版本。
部署条件：优先使用受控本地环境。权限需求：区分项目组，禁止跨项目读取；具体产品是否满足仍需独立验证。
质量要求：报告应覆盖效果、部署、权限、成本、维护五个维度；保留版本、条件和证据不足。
成本缺口：未提供统一硬件、数据量、并发、模型费用或运维工时，因此不能据此计算或比较总成本。
资料范围：四份公开 README 快照，加本需求说明和旧版评估备忘。未做任何产品性能测试。

## 方法与限制
固定资料、可定位片段、人工核验。没有统一基准或报价，不能比较总体效果或总成本。
教学合成内部材料仅表达虚构业务约束；不能作为真实企业或产品实测事实。
运行：course-a9431e9d88df47cb86bb63fa64a082dc；Trace 记录执行，不单独证明结论正确。

## 来源
- src_01：chroma-core/chroma 0.5.20 README；版本 0.5.20；获取 2026-11-22T03:29:56.273657+00:00；合成材料 False。本地原文：snapshots/src_01.md
- src_02：qdrant/qdrant v1.12.1 README；版本 v1.12.1；获取 2026-11-22T03:29:57.797842+00:00；合成材料 False。本地原文：snapshots/src_02.md
- src_03：pgvector/pgvector v0.8.0 README；版本 v0.8.0；获取 2026-11-22T03:29:56.062874+00:00；合成材料 False。本地原文：snapshots/src_03.md
- src_04：pgvector/pgvector v0.7.4 README；版本 v0.7.4；获取 2026-11-22T03:29:56.212110+00:00；合成材料 False。本地原文：snapshots/src_04.md
- src_05：教学合成研发知识库需求；版本 teaching-v1；获取 2026-11-22T03:34:45.438805+00:00；合成材料 True。本地原文：snapshots/src_05.md
- src_06：教学合成旧版评估备忘；版本 teaching-v1；获取 2026-11-22T03:34:45.438805+00:00；合成材料 True。本地原文：snapshots/src_06.md
