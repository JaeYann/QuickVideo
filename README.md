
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

<details>
<summary>更多界面截图</summary>
**项目时间**　2026 年 9 月至 2026 年 12 月  

## 我的核心贡献

我在 Quick Video 中重点解决了两个问题。**长视频分析做到一半失败，怎样保住已经完成的工作？用户连续追问时，怎样更快地给出能回到原视频核对的答案？**

| 项目亮点 | 我做的改进 | 带来的效果 |
| --- | --- | --- |
| **可恢复的 Agent 工作流** | 我编排 Planner、Executor、Critic 三个角色，通过 MCP 协调工具调用，并按阶段保存 Checkpoint | 缺证据时定向补检，执行异常时从可用检查点恢复，减少重复转写和推理 |
| **多轮追问提速与降本** | 我把稳定的视频背景和系统规则前置，让连续请求尽可能命中 Prefix Cache | 60 分钟视频连续追问 5 轮，平均 TTFT **从 2.4 s 降至 0.9 s**，降幅 **62.5%**，Token 成本**降低约 40%** |
| **可追溯的多模态 RAG** | 我用自定义线程池并行执行 ASR 和 OCR，按时间轴对齐，再用 Embedding 与 BM25 双路召回、RRF 融合和 Rerank 精排 | 用户可以从回答跳回相关片段，同时核对讲解和屏幕文字 |
| **大文件上传与异步解析** | 我实现分片上传和断点续传，用 RocketMQ 调度解析任务，通过 SSE 推送进度和流式回答 | **200 并发下，任务提交接口 P99 在 45 ms 以内**，用户能在后台解析期间查看进度 |

> 项目贡献与测试数据来自我的简历。下文的 Java 片段为讲解设计思路而编写，省略了框架配置和部分接口实现。

## 我想解决的问题

看一小时的技术课时，我希望能直接问“老师在哪里解释了这段代码为什么会超时？”，再跳回那一分钟，核对屏幕上的代码和老师的讲解。这也是我做 Quick Video 时给自己定的目标。**回答要能找到出处，追问要能复用前面做过的工作。**

用户上传视频并填写分析目标，系统将语音和画面文字整理为带时间戳的证据，再生成结构化分析。用户可以根据时间戳回到原视频核对结论，也可以围绕同一视频继续追问。工作台支持通用、学习、审查和创作四类分析模式。

| 模块 | 技术与用途 |
| --- | --- |
| Web 工作台 | Vue 3、Vite、SSE，用于上传、分析交互和任务进度展示 |
| API 与任务调度 | Java 21、Spring Boot、MyBatis-Plus、RocketMQ，用于业务接口、任务投递和异步消费 |
| 存储与协调 | MySQL 持久化业务数据和 Checkpoint，MinIO 存储媒体，Redis/Redisson 协调任务，Qdrant 提供可选的向量召回 |
| 媒体与 Agent | FFmpeg、ASR、Tesseract OCR、LangChain4j，用于媒体抽取、证据整理和模型推理 |

## 从上传到分析结果

1. **上传视频。** 客户端分片上传，服务端收齐后合并。连接中断时，客户端只补传缺失的分片。
2. **提交分析目标。** 用户填写目标后，系统通过 RocketMQ 将任务交给后台处理，工作台通过 SSE 展示进度。
3. **提取视频内容。** 后台先检查能否复用已保存的解析结果。需要重新解析时，系统并行识别语音和画面文字，再按时间轴对齐。
4. **检索并校验证据。** Agent 根据分析目标检索相关片段，生成报告并核对引用。证据不足时，在剩余轮次内定向补查。
5. **查看结果与追问。** 系统保存报告并更新任务状态。用户可以点击时间戳回看原片，或继续围绕同一视频提问。

## 开发中遇到的困难与我的改进

### 1. Agent 编排与 Checkpoint · 缺少证据和执行失败分别怎么处理？

我把这个问题拆成两类。假设用户要求“列出代码问题、原因和改法”，报告漏了“改法”这一栏，已有证据里可能已经有答案。如果报告声称老师使用了记忆化搜索，引用片段却只有递归代码，继续让模型改写同一段文字就很难补上证据。

**我的做法是让校验结果决定下一步。** Planner 把目标拆成可检查的要求，Executor 基于候选片段生成报告，Critic 逐项检查要求和引用。单纯的表达或格式问题可以复用现有上下文重写。遇到缺失要求、缺少依据的结论或需要补充的时间戳时，再定向检索。循环最多两轮，给模型一次修正机会，也给等待时间和调用成本设定边界。

**我为什么把工具调度和进度保存分开？** 在我的设计里，MCP 负责让执行阶段按需调用工具，Checkpoint 负责记录哪些步骤已经完成。以补查某个时间段为例，执行阶段需要拿到对应片段，恢复阶段则需要知道这次检索服务于哪个目标、上轮校验还缺什么。只有工具调用记录，很难判断任务应该从哪里继续。

**另一个难点是异常恢复。** 如果视频已经转写完，模型调用却在后面超时，从头执行就会再次消耗媒体处理和识别资源。我把 Checkpoint 分成两种复用范围。

| 已完成的工作 | 复用前要判断什么 | 这样划分的原因 |
| --- | --- | --- |
| 视频上下文、知识分块 | 是否为同一媒体，已有数据是否有效 | 同一视频从“总结课程”改成“生成自测题”，音视频内容仍可复用 |
| 计划、校验状态、最终报告 | 媒体、分析目标、模式是否匹配，阶段数据是否有效 | 两个任务即使引用相同的片段，也可能要求完全不同的输出 |

我用 MySQL 持久化阶段成果，恢复时读取可用的检查点。这里最值得保留的设计是把“哪些工作可以跳过”落实到具体数据上。只记录一个百分比，重启后仍然无法判断转写结果在哪里、上一轮缺了哪条证据。

#### 实现示例 · 从最近一次校验结果继续

我把每一轮的报告、校验反馈和轮次一起保存。这样即使服务在校验后重启，下一次执行仍然知道应该补查什么，也不会重新获得两轮调用预算。

```java
Review analyze(TaskKey key) {
    Plan plan = checkpoints.loadPlan(key).orElseGet(() -> {
        Plan created = planner.plan(key.goal());
        checkpoints.savePlan(key, created);
        return created;
    });

    Review last = checkpoints.latestReview(key).orElse(null);
    int completed = last == null ? 0 : last.round();
    for (int round = completed + 1; round <= 2; round++) {
        if (last != null && last.passed()) {
            break;
        }
        if (last != null && last.needsEvidence()) {
            var extra = mcp.searchVideo(key.mediaId(), last.missingTopics());
            evidence.mergeBySegmentId(key, extra);
        }
        var draft = executor.write(plan, evidence.load(key), last);
        last = critic.review(round, plan, draft);
        checkpoints.saveReview(key, last);
    }
    return last;
}
```

这里假设首轮候选证据已经准备好，且同一任务由一个消费者执行。第二轮仍未通过时，返回值保留未通过标记和缺失项，展示层据此提示哪些结论需要核对。

### 2. Prefix Cache · 怎样减少连续追问的等待时间和费用？

多轮问答里，系统规则和同一视频的固定背景会反复出现，而当前问题、当轮证据会变化。对按相同前缀复用计算的模型服务，如果把每轮都变的问题放在开头，即使后面有很长一段相同内容，也难以复用这部分计算。

**我调整了提示词的排列顺序。** 把稳定的规则和视频背景放在前面，把每轮变化的内容留在后面。对每轮重新召回的证据，我仍然优先保证它和当前问题相关。这样可以兼顾缓存复用和回答质量。

```text
第 1 轮  [固定规则][视频背景] → [本轮证据][问题：为什么会超时？]
第 2 轮  [固定规则][视频背景] → [对话历史][本轮证据][问题：怎么改？]
```

#### 实现示例 · 保持请求前缀稳定

```java
List<Message> buildMessages(String videoSummary, List<Message> history,
                            String evidence, String question) {
    List<Message> messages = new ArrayList<>();
    messages.add(new Message("system", "依据视频证据回答，标注时间范围。"));
    messages.add(new Message("user", "视频背景\n" + videoSummary));
    messages.addAll(history);
    messages.add(new Message("user", "本轮证据\n" + evidence
            + "\n当前问题\n" + question));
    return messages;
}
```

同一视频的摘要生成后按版本保存，后续请求读取同一份文本。请求编号和当前时间放进调用日志，避免每轮都改变开头的内容。缓存是否命中，还要结合模型服务返回的缓存用量确认。

在一段 60 分钟视频的 5 轮连续追问测试中，平均首个 Token 等待时间（TTFT）从 **2.4 秒降到 0.9 秒**，减少 1.5 秒，降幅为 **62.5%**。Token 成本降低约 **40%**。这组结果来自一次特定场景的对比。复测时我会固定视频、问题顺序和模型，单独记录首轮与后续轮次的耗时、缓存命中的输入 Token 数和实际费用，判断收益主要出现在哪几轮。

### 3. 多模态 RAG · 老师只说“看这里”，怎么找到屏幕上的代码？

这是我在设计检索时最在意的一类问题。以讲解递归的课程为例，老师可能只说“这里重复算了很多次”，函数名和递归表达式都在屏幕上。只检索转写文本容易漏掉函数名，只看截图又缺少老师对原因的解释。

**我用时间轴把两种信息关联起来。** 我通过 FFmpeg 抽取音频和关键帧，把语音识别和画面文字识别交给独立的有界线程池并行处理。两条分支的完成顺序可能不同，所以合并时依据视频里的时间区间，把转写、OCR 文本和帧引用放进同一个 `VideoSegment`。这样即使某张截图先识别完，也能找到对应的讲解。

下面是我用来说明设计的示例，时间和内容均为假设。

| 视频时间 | 语音转写 | 屏幕文字 | 能回答的问题 |
| --- | --- | --- | --- |
| 12:00–13:00 | 这里重复算了很多次 | `fib(n-1) + fib(n-2)` | 哪段代码存在重复计算？ |
| 13:00–14:00 | 算过的结果可以直接拿出来 | `memo[n]` | 老师后来用了什么办法？ |

**我把“找相关章节”和“找到证据”拆成两步。** 先用语义相似度找出讨论重复计算的候选分块，再回到分块中的原始片段，结合语音和画面文字定位。对上面的例子，我希望用户问“哪里讲了缓存”时能命中第二段，问“为什么需要缓存”时还能找到第一段。

**为什么同时使用 Embedding 和 BM25？** 用户问“怎么避免重复计算”时，老师可能说的是“把算过的结果存下来”，我用 Embedding 找到语义接近的讲解。用户直接问 `memo[n]` 时，我又希望保留对函数名、变量名等词项的检索能力，因此引入 BM25。两路分数的尺度不同，我用 RRF 根据候选在各自列表中的名次做融合，再用 Rerank 对少量候选精排，控制额外耗时。

#### 实现示例 · 按片段编号融合两路排名

假设语义检索依次返回 A、B，关键词检索依次返回 C、B。片段 B 在两路都排第二，融合时获得两次贡献。下面取平滑常数 60，B 得分为 `2/62`，高于只出现一次的 A 和 C 各自的 `1/61`。之后再用问题和原始片段做精排。

```java
List<Long> fuse(List<Long> semantic, List<Long> lexical, int limit) {
    Map<Long, Double> scores = new HashMap<>();
    for (List<Long> ranking : List.of(semantic, lexical)) {
        int rank = 0;
        for (Long segmentId : new LinkedHashSet<>(ranking)) {
            rank++;
            scores.merge(segmentId, 1.0 / (60 + rank), Double::sum);
        }
    }
    return scores.keySet().stream()
            .sorted(Comparator.<Long>comparingDouble(scores::get)
                    .reversed().thenComparingLong(Long::longValue))
            .limit(limit)
            .toList();
}
```

每路先按片段编号去重，避免同一片段因为包含多张相似截图而反复加分。最终保留片段编号，便于精排后取回起止时间、转写与画面文字。

**我还想验证精排的收益。** 我会用同一批带标准时间段的问题，对比加入精排前后的前五条证据命中率、检索 P95 耗时，再判断增加的开销是否值得。

### 4. 异步任务与 SSE · 怎样让用户尽快知道任务已受理？

大文件上传和视频分析都有等待时间，但中断后需要恢复的内容不同。上传到一半，用户关心还剩多少数据要传。提交分析后，用户关心任务有没有被接收、现在处理到哪一步。我把这两段流程分开设计。

**上传阶段**，我把文件拆成分片，服务端记录已经收到的分片。客户端重连后先查上传状态，只补传缺失的部分，集齐后再合并。这样一次网络中断造成的重传量就能控制在缺失分片的范围内。

**分析阶段**，我用 RocketMQ 把耗时的解析移到后台，前端通过 SSE 接收阶段变化。新任务受理返回 `202`，已有可复用结果时可返回 `200`。如果用户关闭页面再回来，前端可以按任务条件重新查询进度。

**我把两种等待分别处理。** 长任务期间，用户需要知道系统正在转写、检索还是生成报告，所以我按阶段推送进度。用户追问时，最关心的是多久能看到第一段回答，因此我用 SSE 增量返回生成内容。前面做的 Prefix Cache 优化缩短模型产生首个 Token 的等待，流式返回让用户能边生成边阅读。

#### 实现示例 · 续传时只补缺失分片

```java
List<Integer> missingParts(int partCount, Set<Integer> uploaded) {
    return IntStream.range(0, partCount)
            .filter(index -> !uploaded.contains(index))
            .boxed()
            .toList();
}
```

这里的分片从 0 开始编号。假设一个文件分为 5 片，服务端已确认第 0、1、3 片写入成功，重连后只需补传第 2、4 片。合并前服务端还要按上传会话确认分片齐全、大小正确。

#### 实现示例 · 分开推送任务阶段和回答内容

```java
void sendStage(SseEmitter stream, String stage) throws IOException {
    stream.send(SseEmitter.event().name("stage").data(stage));
}

void sendAnswerDelta(SseEmitter stream, String text) throws IOException {
    stream.send(SseEmitter.event().name("delta").data(text));
}
```

任务状态更新时调用 `sendStage`，模型每生成一段文本就调用 `sendAnswerDelta`。前端用阶段事件更新进度，用增量事件追加回答。连接中断后，任务仍由后台消费者执行，页面重连时可以先查询已保存的任务状态。

**我怎么衡量效果？** 在 200 并发压测中，提交接口的 P99 响应时间控制在 45 ms 以内。这个指标能回答“用户多久知道任务已受理”。如果后台消费速度跟不上，用户仍然要等很久。下一轮压测我会同时记录排队时长和从提交到报告生成的总耗时。

## 如果再做一轮，我会优先改什么？

我会先验证时间戳能否真正帮助用户找到答案。报告引用了一个存在的时间段，仍然可能把“提出问题”和“给出解法”混在一起。以递归示例为例，用户问“怎么改”却跳回原始递归代码，即使主题相关，这次定位也没有完成任务。

1. **先标注证据。** 为同一段视频准备三类问题，分别依赖语音、画面、跨片段信息。每题标出可接受的时间区间和必须覆盖的事实。
2. **再定位错误发生在哪一步。** 正确片段没进入候选集就检查抽取与召回，进入候选却排得太后就检查排序，证据已交给模型却引用错误就检查生成与校验。
3. **最后验证异常恢复。** 分别在转写完成后、校验完成后中断任务，再恢复同一任务并统计外部调用次数。然后换一个分析目标，确认视频材料可以复用，新报告按新目标生成。
