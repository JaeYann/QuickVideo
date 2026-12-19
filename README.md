
<h1 align="center">QuickVideo</h1>

<p align="center">
  <strong>面向长视频内容理解的 Video Agent</strong><br>
  上传视频，提出分析目标，获得带时间戳证据的结构化结论，并围绕同一视频继续追问。
</p>

<p align="center">
  <a href="https://github.com/Xiaoc7r/DOVideo-AI/stargazers"><img src="https://img.shields.io/github/stars/Xiaoc7r/DOVideo-AI?style=flat-square" alt="GitHub Stars"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-22c55e?style=flat-square" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/Java-21-E76F00?style=flat-square" alt="Java 21">
  <img src="https://img.shields.io/badge/Spring%20Boot-3.5.9-6DB33F?style=flat-square" alt="Spring Boot 3.5.9">
  <img src="https://img.shields.io/badge/Vue-3-42B883?style=flat-square" alt="Vue 3">
  <img src="https://img.shields.io/badge/LangChain4j-Agent-20232A?style=flat-square" alt="LangChain4j">
</p>


---

## 项目预览

<p align="center">
  <img src="https://github.com/user-attachments/assets/8bfeed0e-28df-4527-86bf-e549f5516dcc" width="100%" alt="DOVideo-AI 工作台中的 Agent 分析结果">
</p>

视频工作台集中管理解析任务。选中视频后可手动选择分析模式，也可交给 Agent 自动判断。分析结果会展示结构化结论、时间戳证据、执行计划、阶段轨迹和质量评估，并支持结合历史上下文继续追问。

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="docs/images/video-library.png"><img src="docs/images/video-library.png" width="100%" alt="DOVideo-AI 视频工作台"></a><br>
      <b>视频工作台</b><br>
      <sub>上传视频、管理解析任务</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="docs/images/agent-compose.png"><img src="docs/images/agent-compose.png" width="100%" alt="DOVideo-AI Agent 目标输入"></a><br>
      <b>Agent 目标输入</b><br>
      <sub>选择分析模式，输入任务目标</sub>
    </td>
  </tr>
</table>


  



模型调用计费与限流模块独立拆分在 [Quick Token](https://github.com/JaeYann/QuickToken)。

---

## 技术栈

| 层次 | 选型 |
| :--- | :--- |
| 前端 | Vue 3、Vite、SSE、Marked |
| 后端 | Java 21、Spring Boot 3.5.9、Undertow、MyBatis-Plus 3.5.9、Flyway |
| 消息与缓存 | RocketMQ 5.3.4、Redis 7.4、Redisson 3.52.0 |
| 存储与检索 | MySQL 8、MinIO 8.6.0、Qdrant |
| 媒体与 AI | FFmpeg、Tesseract（`chi_sim` + `eng`）、LangChain4j 1.16.3 |
| 工程规范 | Spotless（Google Java Format）、Prettier、ArchUnit 1.5.1 |

---

## 系统流程

```mermaid
sequenceDiagram
    autonumber
    actor User as 用户
    participant Web as Vue 3 工作台
    participant API as Spring Boot API
    participant MinIO as MinIO
    participant MQ as RocketMQ
    participant Worker as VideoAnalysisConsumer
    participant Ctx as VideoContextService
    participant Ret as VideoEvidenceRetrievalService
    participant Agent as AgentLoopService
    participant Store as MySQL / Redis / Qdrant

    User->>Web: 选择视频（5MB 分片）
    Web->>API: 分片上传（读锁并发 + SHA-256）
    API->>MinIO: 写入分片，合并时加写锁并校验总指纹
    User->>API: 提交分析目标与模式
    API->>Store: Lua 限流并创建任务记录
    API->>MQ: 投递 AnalysisTaskMsg
    API-->>Web: 返回 202 Accepted

    MQ->>Worker: 异步消费
    Worker->>Store: 检查幂等锁、内容哈希复用与 Checkpoint
    par 语音分支
        Worker->>Ctx: 60s 分段 + ASR
    and 画面分支
        Worker->>Ctx: 场景抽帧 + 30s 保底 + dHash 去重 + OCR
    end
    Ctx->>Store: 按 60s 时间窗合并并记录 Coverage

    Worker->>Ret: 5 分钟分块并写入 Qdrant 索引
    Ret-->>Agent: Embedding + BM25 → RRF → Rerank
    loop 最多 2 轮（Critic 未通过时）
        Agent->>Agent: Planner → Executor → Critic
        Agent->>Ret: 证据不足时定向补检
    end
    User->>API: 多轮追问（静态前缀前置）
    API->>Agent: MCP 工具调用（检索 / 读取片段 / 核验引文）
    Agent->>Store: 保存结果与 Checkpoint
    Worker-->>Web: SSE 推送阶段状态与结果
```

---

## 关键设计与实现说明

### 1. 受控 Agent 循环与阶段级 Checkpoint

涉及文件：`AgentLoopService.java`、`AgentCheckpointService.java`、`ModeRouter.java`

长视频任务中，若不限制 Agent 反思轮次与总预算，容易因模型反复重试导致延迟失控和 Token 成本上升。`AgentLoopService` 设置了四项终止约束：`max-rounds=2`、总时长 `120s`、`50000` 估算 Token 以及可选成本上限，在每个阶段完成后检查剩余预算。

Checkpoint 按阶段拆分持久化（Planner 计划、Executor 草稿、Critic 校验状态）：

- **从草稿恢复校验**：Executor 输出先落盘再进入 Critic。若 RocketMQ 消费在 Critic 阶段超时重投，重启后通过 `criticCheckpointResumes` 直接从校验阶段恢复，避免重复生成整份产物。
- **避免复用降级状态**：若某次运行因 OCR 失败产出了仅含语音的降级上下文，后续补跑出完整上下文后 `coverage.version()` 会发生变化，旧版 Critic 状态会被主动丢弃，防止残缺结论被当作终态返回。
- **基于原始片段校验引用**：检索阶段提供给 Executor 的片段经过长度裁剪，可能截断限定条件。`enforceEvidenceBounds` 会回到未裁剪的原始 `VideoSegment` 核验引文与时间戳，同时修正模型返回 `passed=true` 但仍包含 `missingRequirements` / `unsupportedClaims` 的矛盾结果。

两轮校验后仍未通过时，任务状态标记为 `ANALYSIS_COMPLETED_WITH_WARNINGS`，将结果及风险提示一并返回前端。

### 2. 多模态并行提取、去重与并发回收

涉及文件：`VideoContextService.java`、`ThreadPoolConfig.java`、`MediaProcessRunner.java`、`MediaWorkspaceBudget.java`

课程、演讲类视频中大量关键信息出现在代码或 PPT 画面上，因此语音（ASR）与画面（OCR）拆分为两条独立分支并行执行：

- **抽帧策略**：结合场景变化检测（`gt(scene,0.35)`）与 `30s` 定时保底采样。前者捕获幻灯片切换，后者防止长时间静态板书漏帧。同时依据视频时长与临时目录可用空间通过 `MediaWorkspaceBudget` 动态分配 `frameLimit`，并将最小抽帧间隔均摊至全片。
- **FFmpeg 兼容**：采用 `-fps_mode vfr` 替代已移除的 `-vsync`，兼容新版 FFmpeg。
- **关键帧去重**：OCR 前计算 `9×8` 灰度差分哈希（`differenceHash`），与上一张识别出非空文本的画面汉明距离 `≤ 5` 时跳过，减少重复识别开销。
- **分支取消与文件清理**：
  1. 队列中被取消的 `Future` 不会执行 `callable` 的 `finally`，直接等待 `CountDownLatch` 会发生永久阻塞。`BranchTask` 继承 `FutureTask` 并使用 `AtomicBoolean`，保证 `run()` 与 `cancel()` 中有且只有一次执行 `countDown()`。
  2. 超时取消时若分支线程仍在读取临时文件，立即删除目录会引发 IO 冲突。当前策略先等待最多 10 秒；若仍未退出，则交由虚拟线程在后台等待 `branchesFinished.await()`，确认退出后再清理临时目录、MinIO 证据帧并归还容量租约。
- **线程与进程隔离**：`ThreadPoolConfig` 划分了 5 个有界线程池（启用 `allowCoreThreadTimeOut` 与 `AbortPolicy`），通过 `TaskDecorator` 透传 `RunContext` 与 `TraceScope`。原生 FFmpeg/OCR 进程统一由 `MediaProcessRunner` 调度（默认最大并发 2 进程、单进程 1 线程，等待超过 30 秒返回 503）。
- **单路容错与增量复用**：语音和画面通过 `Coverage` 独立记录状态。单路失败时保留另一路结果继续分析；重试时已完整的分支直接复用，仅补跑缺失部分。

### 3. 混合检索：Embedding + BM25 + RRF + Rerank

涉及文件：`HybridRetrievalRanker.java`、`EvidenceReranker.java`、`VideoEvidenceRetrievalService.java`、`VideoChunkingService.java`、`QdrantVectorStore.java`

早期方案仅采用向量分与关键词命中率的线性加权，在专有名词、函数名和画面文本匹配上表现不稳定，且两路分数量纲难以手动调权。现调整为多路召回加融合精排链路：

1. **Embedding 语义召回**：优先查询 Qdrant，服务不可用时回退至内存余弦相似度。
2. **Okapi BM25 词法召回**（`k1=1.5`、`b=0.75`）：采用轻量中英文混合分词（英文/数字保留标识符，中文按 2-gram 切分），分别对综合文本（摘要、关键词、ASR、OCR）和纯 OCR 文本排序。得分为 `0` 的文档会被提前过滤，避免无关片段进入融合阶段。
3. **RRF 排名融合**（`k=60`）：按 `1 / (60 + rank)` 融合多路去重后的候选排名，消除跨通道打分尺度差异。
4. **Rerank 精排**（`EvidenceReranker`）：对 RRF 候选 Top 6 二次排序并取 Top 3。开启 `ai.rerank.enabled=true` 时调用兼容 `/v1/rerank` 的远程服务（默认 `BAAI/bge-reranker-v2-m3`）；未启用或调用失败时降级为本地打分（综合粗排分、查询词覆盖率与连续短语命中加分）。

此外，`VideoChunkingService` 在构建 5 分钟窗口时由“每窗遍历全部片段”改为“排序后单游标扫描”，分区扫描复杂度从 `O(窗口数 × 片段数)` 降至 `O(片段数)`。

### 4. Prefix Cache 静态上下文前置与 MCP 工具调度

涉及文件：`PrefixCachePromptBuilder.java`、`McpToolRegistry.java`、`VideoMcpToolServer.java`、`AiService.java`、`DeepSeekUtils.java`

- **静态上下文前置**：多轮追问场景下，将跨轮不变的 System 规则、原始分析目标及视频基础摘要统一规范化换行并置于前缀；将历史对话、当轮检索证据和当前追问置于后缀，避免动态证据插入前缀导致服务端 Prefix Cache 失效。构建过程计算前缀 `SHA-256` 指纹并记录 `prefixCacheLocalReuseHits` / `prefixCacheLocalReuseMisses`，用于追踪客户端前缀稳定性（服务端实际缓存命中计费以 API 返回的 cached tokens 为准）。
- **MCP 工具适配**：将原本硬编码在 `AiService` 中的单工具检索回调抽离为 `McpToolRegistry` 与 `VideoMcpToolServer`，按 MCP 的 `tools/list` / `tools/call` 协议注册并导出为 LangChain4j `ToolSpecification`：
  - `search_video_evidence`：调用多模态混合检索；
  - `get_video_segment`：按毫秒区间读取原始 ASR、OCR 与证据帧路径；
  - `verify_evidence_quote`：调用 `EvidenceVerificationService` 核验引文与时间戳。

  注册表统一校验工具白名单与 JSON Schema 必填字段；`DeepSeekUtils.chatWithTools` 按工具名路由执行并限制最大轮次与总调用次数。

### 5. 分片上传读写锁、双层原子限流与 MQ 幂等

涉及文件：`ChunkUploadService.java`、`AnalysisDispatchService.java`、`VideoAnalysisConsumer.java`

- **分片上传锁策略**：单分片 `5MB`，上限 `410` 片（`2GB`）。并发上传分片之间互不冲突，持有 Redisson 读锁；合并文件（`complete`）持有写锁互斥，逐片校验 `SHA-256`，合并后再次校验总长度与指纹。锁内外二次检查 `completedUpload`，避免因响应丢失引发的晚到分片重建临时对象。
- **双计数器原子限流**：单用户 `5 次/分`、全局 `30 次/分`。Key 采用 `limit:{ai}:user:{id}` 与 `limit:{ai}:global`，通过共同的 Hash Tag `{ai}` 保证集群模式下位于同一分片。Lua 脚本先校验两个计数均未超限再同时递增，避免用户超限时误扣全局配额。限流器不可用时返回 503，防止外部 API 被异常放量调用。
- **消费幂等与重试对齐**：任务键由媒体 ID、目标摘要与分析模式组成，避免同视频不同模式冲突；同内容哈希的任务通过 `contentLock` 共享复用已有结果。`@RocketMQMessageListener(maxReconsumeTimes = 2)` 与应用层 `MAX_DELIVERY_ATTEMPTS = 3` 保持对齐（2 次重投即最多 3 次投递），避免异常发生在 Redis 计数前时退化为 MQ 默认的 16 次重投。

---

## 已有验证记录

以下数据出自 `docs/performance-review-2026-11-22.md`：

| 验证项 | 结果 |
| :--- | :--- |
| 分块局部微基准（合成 60 小时） | 3,600 个乱序 1 分钟片段、720 个窗口，预热 4 轮、交替执行 9 轮取中位：`24.419ms → 11.916ms`（不含模型/网络/DB） |
| 同媒体分块并发 | 双线程并发请求下，摘要构建、持久化与索引均仅执行 1 次 |
| 前端列表渲染隔离（`MediaCard.vue`） | 挂载 1,000 张卡片，父组件无关更新 10 次后渲染次数保持 1,000 |
| 自动化测试 | 本地 129 项通过：后端 48（含 4 条 ArchUnit 规则）、前端 27、扩展 54 |
| 单实例资源预算 | `ANALYSIS_WORKER_CONCURRENCY=2`、`MEDIA_MAX_PROCESSES=2`、`MEDIA_PROCESS_THREADS=1` |

---

## 目录结构

```text
DOVideo-AI
├── client/          # Vue 3 工作台（访问 ?demo 可免后端预览）
├── server/          # Spring Boot API 与 Video Agent
├── extension/       # Chrome 侧栏扩展
├── docs/            # 设计文档与审查记录
├── scripts/         # 本地启动脚本
├── rocketmq/        # Broker 配置
├── docker-compose.yml
└── .env.example
```

## 本地启动

依赖：JDK 21、Node.js 22.12+、Docker Compose v2、`ffmpeg`/`ffprobe`、`tesseract`（包含 `chi_sim` 与 `eng`）。

```bash
cp .env.example .env                 # 配置本地密码与 API Key
./scripts/dev-up.sh                  # 启动 MySQL / Redis / MinIO / Qdrant / RocketMQ

set -a && source .env && set +a
cd server && ./mvnw spring-boot:run  # 默认 http://localhost:9090，健康检查 /health

cd ../client && npm ci && npm run dev # 默认 http://localhost:5173
```

Windows 下将 `.env` 变量注入当前环境变量后，分别在 `server/` 与 `client/` 启动即可。

---

## 已知局限与后续方向

- `EvidenceReranker` 的候选数与 RRF 平滑常数 `k` 目前为固定经验值，后续可按课程、访谈等视频类型分别调优。
- 前缀缓存目前仅覆盖多轮追问路径，Planner 与 Executor 阶段也可进一步将稳定上下文前置。
- MySQL、Redis、MinIO 与 RocketMQ 之间依赖本地事务、分布式锁、幂等键与重试实现最终一致，尚不保证跨存储全局恰好一次；删除任务与在途消费之间的边界竞态仍需持续收敛。
- `McpToolRegistry` / `VideoMcpToolServer` 当前为进程内协议适配，后续可扩展 stdio 或 HTTP SSE 传输层供外部 MCP 客户端接入。


