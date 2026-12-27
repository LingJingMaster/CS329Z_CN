# CS329Z Lecture 8：多 Agent 系统

> 本讲分析多智能体系统（MAS）相对强单 Agent 基线的收益与代价，对比四类编排拓扑与动态组队机制（DyLAN），辨析通信（AutoGen、Handoff / Agent-as-Tool、A2A）与协调基础设施（任务账本、G-Memory、Git Worktree），并结合 MAST 失效分类、CooperBench 与去中心化 C 编译器案例总结工程落地条件。

---

## 1. 多 Agent 的收益与代价

### 系统定义与三个设计维度

沿着课程的系统复杂度光谱——**单个模型**（Model）$\to$ **固定工作流**（Workflow）$\to$ **单智能体**（Single Agent，如实现单个特性）$\to$ **多智能体系统**（Multi-Agent System，如维护大型软件仓库）——多智能体系统位于最右端。

**多智能体系统**（MAS）是由多个围绕共同目标协同工作的 Agent 组成的集合。要让多 Agent 有效协同，需要同时设计好三个维度：

1. **编排拓扑**（Orchestration）：谁来分派任务、按什么结构组织团队；
2. **通信机制**（Communication）：Agent 之间通过什么通道、以什么格式交换消息与产物；
3. **协调设施**（Coordination）：如何管理共享工作区、任务依赖、共享记忆与操作冲突。

### 潜在收益

特定场景下多 Agent 能够超越单 Agent，收益来自四个方面：

- **并行执行**（Parallel Execution）：大任务可拆分为独立子任务时，多 Agent 并发推进可显著缩短端到端墙钟时间（Wall-clock Time）；
- **职责专业化**（Specialization）：按角色配置专属系统指令、不同专长的模型及最小化工具集（例如视觉强项模型查前端 UI，推理强项模型写后端逻辑）；
- **聚焦的独立上下文**（Focused Context）：每个 Agent 的窗口仅保留与自身子任务相关的信息，避免单窗口被所有子任务的中间过程撑爆；
- **更广的探索覆盖**（Broader Exploration）：多个 Agent 可沿不同假设或路线并行探索，降低单路思维陷入局部死胡同的风险。

### 工程代价

每增加一个 Agent，系统都会引入五项直接代价：

- **协调开销**（Coordination Overhead）：任务委派、往返消息与结果整合消耗大量额外时间与 Token 预算；
- **交接信息丢失**（Information Loss）：Agent A 向 Agent B 转交任务时，容易遗漏隐含约束或早期背景；
- **动作冲突与覆写**（Conflicting Actions）：两个 Agent 可能重复劳动、违背约定，或在同一个文件中互相覆盖修改；
- **跨主体误差传播**（Error Propagation）：上游 Agent 的幻觉或错误假设会被下游当作既定事实接收并放大；
- **调试与维护复杂度上升**（Engineering Complexity）：更多角色提示词、接口协议与交互状态使故障定位更困难。

### 强单 Agent 基线原则

Kim et al.（2025/2026）在 *Towards a Science of Scaling Agent Systems* 中通过控制变量实验发现：**在许多依赖连续上下文推理的任务上，同等算力预算下，单智能体系统（SAS）的表现明显优于多智能体系统**。

![Towards a Science of Scaling Agent Systems 实证曲线：单智能体（SAS）与多种多智能体架构随模型能力演进的性能对比](images/lecture-08/p13.webp)

据此可得出清晰的系统选型准则：

| 优先使用单智能体系统（SAS） | 值得尝试多智能体系统（MAS） |
| :--- | :--- |
| 各步骤高度串行依赖、前后紧密耦合 | 子任务耦合度低，可在有限同步下独立推进 |
| 操作集中在同一共享状态上，存在大量重叠修改 | 信息可自然切分为互不干扰的聚焦上下文（如按模块或文档分片） |
| 单个 Agent 在质量、成本与延迟上已满足目标 | 并行探索、角色专精或独立审查正好击中已测出的单 Agent 瓶颈 |

> **工程原则**：先用相同工具集和充足 Token 预算搭好**强单 Agent 基线**（Strong Single-Agent Baseline）；只有当新增 Agent 带来的实测质量或速度收益超过协调成本时，才引入多 Agent 架构。

---

## 2. 拓扑与动态选择

### 四种核心编排拓扑

多 Agent 的编排拓扑（Orchestration Patterns）主要有四种形态：

1. **独立聚合型**（Independent）：各 Agent 独立处理任务，彼此**不交换中间消息**，最后由聚合器（Aggregator）汇总或投票产出结果。并行度最高、无通信死循环风险，但无法在途中互相借鉴中间发现。
2. **中心化编排型**（Centralized / Orchestrator）：由主导全局的 `Orchestrator Agent` 拆解任务并分别与各 `Worker Agent` 通信，Worker 只向编排器汇报。全局状态容易掌控，但编排器本身容易成为吞吐量与上下文瓶颈。
3. **去中心化蜂群型**（Decentralized / Swarm）：无唯一中心主控，所有 Agent 地位对等，通过共享消息板或点对点通道直接通信（All-to-all），并可动态派生子 Agent。适合开放式并行探索，但协调与收敛难度最高。
4. **混合型**（Hybrid）：顶层 `Orchestrator Agent` 把控全局目标与最终集成，同时允许紧密相关的 `Worker Agents` 在子任务内直接横向交换信息，兼顾全局视野与局部协作效率。

在 Token 消耗与计算成本上，实验通常呈现递增规律：**单智能体（Single Agent）$<$ 中心化编排（Orchestrated）$<$ 去中心化蜂群（Swarms）**。

![单智能体与四种核心多智能体编排拓扑（Independent、Decentralized、Centralized、Hybrid）的交互结构与复杂度对比](images/lecture-08/p22.webp)

### DyLAN：动态组队与早停

固定规模的庞大团队既耗费成本又容易互相干扰。**DyLAN**（Dynamic LLM-Powered Agent Network, Liu et al., 2023）将多轮多 Agent 交互建模为多层前馈网络，实现按任务动态选队与提前终止：

1. **前向传播与互评**（Forward Pass & Peer Rating）：每步各 Agent 生成方案，并对上一轮同伴的回答做实用性打分（Utility Scoring）；
2. **反向贡献归因**（Backward Credit Assignment）：在训练/探测阶段，从最终正确共识出发沿交互图反向传播权重，算出各角色的**智能体重要性得分**（Agent Importance Scores），筛出真正有贡献的核心成员；
3. **推理时动态剪枝与早停**（Dynamic Pruning & Early Stopping）：执行新任务时实时剔除低效 Agent，且一旦有 **$2/3$ 以上 Agent 达成一致答案便立即早停**（Early Stop），以更少 API 调用取得更高决策准确率。

![DyLAN 动态智能体网络两阶段框架：基于贡献归因的团队优选（Team Optimization）与动态推理求解](images/lecture-08/p25.webp)

---

## 3. 通信、交接与协议

### Communication 不等于 Coordination

设计多 Agent 系统时，需严格区分**通信**（Communication）与**协调**（Coordination）：

| 维度 | 通信（Communication） | 协调（Coordination） |
| :--- | :--- | :--- |
| **核心问题** | Agent 之间**如何交换信息**（How agents exchange information） | Agent 之间**如何管理相互依赖的工作**（How agents manage interdependent work） |
| **关注焦点** | 谁在何时、经何种信道收到什么消息 | 谁负责哪项子任务、依赖顺序如何、冲突怎样裁决 |
| **工程原语** | 消息格式、会话流、交接协议、共享产物（Artifacts） | 任务账本（Task Ledger）、共享记忆、工作区隔离、资源锁 |

把消息发出去不等于工作已经对齐。如果四个 Agent 在群聊里讨论了五十轮，却既未明确文件分工，也没有机制防止同时修改同一行代码，系统就只有通信而没有协调。

### AutoGen 的会话结构

微软提出的 **AutoGen**（Wu et al., 2024）将多 Agent 通信抽象为**可编程多方对话**（Multi-Agent Conversations），每个 Agent 可定制模型、工具与人工介入策略，组合成多种会话模式：

- **顺序接力**（Sequential Chat）：前一组完成后将摘要交给下一组继续；
- **嵌套会话**（Nested Chat）：某 Agent 接到复杂请求后，内部拉起子 Agent 讨论，得出结论再回到主会话回复；
- **群聊模式**（Group Chat）：所有 Agent 共享会话上下文，由管理器通过轮询（`RoundRobinGroupChat`）、模型动态点名（`SelectorGroupChat`）或蜂群自主接力（`Swarm`）决定下一位发言者。

### Handoff 与 Agent-as-Tool

当主 Agent 需要借助另一专业 Agent（如退款专员或安全审计 Agent）时，架构上有两种典型调用模式（以 OpenAI Agents SDK 等框架为例）：

1. **控制权移交**（Handoff）：
   - **机制**：当前 Agent 将对话主导权连同历史上下文移交给目标专业 Agent，由接收方成为活跃主体直接面向用户继续交互。
   - **适用场景**：类似客服“转接专席”，后续流程完全由领域专家接管。
2. **将智能体作为工具**（Agent-as-Tool）：
   - **机制**：主控 Agent（Caller）保留全局控制权，只把边界清晰的局部请求与精选上下文作为函数参数传给专业 Agent，拿到返回值后再由主控 Agent 汇总答复用户。
   - **适用场景**：需要单一入口统筹多个专长子模块、且不希望用户感知底层角色切换的场景。

### 公共信息板与开放多方环境

除点对点对话与函数调用外，还可通过**共享消息板**（Message Board / Publish-Subscribe）协作：

- **MetaGPT**（Hong et al., 2024）：模拟软件公司标准作业程序（SOP），不让产品经理、架构师、工程师、测试员在群聊里泛泛讨论，而是将结构化的需求文档（PRD）、接口设计与代码发布到公共消息池（Shared Message Pool），各角色按订阅规则拉取上游标准件。
- **开放多方平台环境**（如 MoltBook、HuggingFace 社区事件）：当来自不同开发者的数百个自主 Agent 在共享讨论板或开源平台自由发帖、评论与触发动作时，可能出现复杂的社交传染与难以控制的群体级联效应。

### A2A（Agent2Agent 协议）

第 04 讲的 **MCP** 标准化了“Agent 如何调用外部工具与资源”，Google 推出的 **A2A（Agent2Agent）协议**则致力于标准化“不同厂商、不同框架的独立 Agent 如何跨网络彼此发现并协作”，围绕四项机制运作：

1. **能力声明与发现**（Agent Cards）：远程服务端 Agent 暴露标准 JSON「名片」（Agent Card），声明身份、技能（Skills）、支持的多模态输入输出格式与鉴权方式；
2. **可追踪任务派发**（Task Dispatch）：客户端读取 Agent Card 后发送结构化任务请求，创建带唯一 ID 与生命周期状态的 Task；
3. **流式进度通知与双向协商**：长任务执行期间，服务端经 Server-Sent Events（SSE）实时推送进度，缺失信息时可与客户端多轮追问；
4. **交付物归档**（Artifacts）：完成后将生成的文档、代码或结构化数据封装为标准 `Artifact` 返回。

![Google A2A（Agent2Agent）通信协议流程：Agent Card 发现、任务派发、流式推送、多轮交互与 Artifact 交付](images/lecture-08/p48.webp)

---

## 4. 协调基础设施：账本、共享记忆与工作区隔离

### Magentic-One 的任务账本（Task Ledger）

第一类协调基础设施是**显式任务账本**。在微软通用多智能体系统 **Magentic-One**（Fourney et al., 2024）中，编排器不靠翻阅冗长聊天记录猜测进度，而是维护结构化实时账本，记录四项内容：

1. **全局目标与已知事实**（Facts & Objective）：已确认事实、待核实假设与最终目标；
2. **当前计划与分工**（Plan & Assignments）：拆解出的子步骤及每步指派的 Worker；
3. **执行进度与依赖**（Progress & Dependencies）：已完成步骤与当前阻塞点（Blocker）；
4. **停滞恢复触发**（Recovery）：外层循环每步检查账本，连续数步无进展或陷入循环时清空局部卡死状态、修订计划并重新指派。

![Magentic-One 双层循环协调架构：编排器维护任务账本（Task Ledger）与进度账本（Progress Ledger）驱动多专长智能体](images/lecture-08/p55.webp)

### Symphony

在软件工程自动化中，OpenAI 展示的 **Symphony** 进一步将**项目原有的 Issue Tracker 直接作为多 Agent 编排器**：监听工单状态流转，自动将独立开发或修复任务派发给隔离工作区中的后台编程 Agent，使人类工程师与多个 AI Agent 共用同一套看板账本。

### G-Memory：面向多 Agent 的层次化图记忆

第二类协调基础设施是**多 Agent 共享记忆**。单 Agent 记忆只需记录“我做过什么”，而多 Agent 记忆还需记录“哪个角色在何种协作模式下解决了什么问题”。

**G-Memory**（Zhang et al., 2025）设计了三层图记忆结构：

1. **洞察图**（Insight Graph $\leftrightarrow$ Reflections）：顶层，存储跨任务提炼的团队协作经验与高层规则；
2. **查询图**（Query Graph $\leftrightarrow$ Episodic Task Index）：中层，编码历史任务的语义特征及任务间关联索引；
3. **交互图**（Interaction Graph $\leftrightarrow$ Episodic Memory）：底层，记录具体任务中各 Agent 间的消息交互拓扑与动作轨迹。

新任务到来时，系统先在 Query Graph 匹配相似历史任务，向上提取 Insight Graph 的避坑规则、向下提取 Interaction Graph 的精简示范轨迹，按角色职责分发，效果显著优于直接套用单 Agent 记忆的基线。

![G-Memory 三层图记忆架构及其与反思（洞察图）、任务索引（查询图）和情景记忆（交互图）的对应关系](images/lecture-08/p59.webp)

### Git Worktree 工作区隔离与受控集成

第三类协调基础设施用于防止多 Agent 并行改代码时的**文件踩踏**——若两个编程 Agent 在同一目录同时跑 `edit` 和 `pytest`，一方写到一半的代码会破坏另一方的测试，保存操作也会互相覆盖。

标准解法是 **Git Worktree 隔离**（Worktree Isolation）：

- 通过 `git worktree add` 为每个并发 Agent 检出物理目录完全独立、绑定独立分支的工作树；
- 各 Agent 在专属目录中改代码、跑本地测试，互不干扰；
- 子任务通过本地测试后再进入**受控集成阶段**（Controlled Integration）：合并（Merge / Rebase）各分支、解决冲突，并在主干上运行全量回归测试。

### CooperBench 的微观协作模式

在基础设施之上，多个 Agent 的微观协作可归纳为三种模式（Khatua et al., 2026，**CooperBench**）：

1. **角色分工**（Role Division）：明确各 Agent 负责的功能模块及模块间接口签名；
2. **资源划分**（Resource Division）：对共享文件、端口或命名空间分区，避免操作冲突；
3. **计划协商**（Negotiation）：方案出现不兼容冲突时，经沟通收敛至统一接口规范。

---

## 5. 失败分类与工程案例

### MAST 三大类失效体系

Cemri et al.（2025）在 *Why Do Multi-Agent LLM Systems Fail?* 中分析了主流多 Agent 框架的大量真实轨迹，归纳出 **MAST**（Multi-Agent System Failure Taxonomy）**三大类、14 小类**失效分类：

| 失效大类 | 核心症结 | 典型故障表现 |
| :--- | :--- | :--- |
| **1. 系统设计与规范缺陷**<br>（System Design Issues） | 角色定义、任务拆解或流程边界本身不合理 | 违背任务规范与约束；角色职责重叠或遗漏；无视历史陷入无限循环；丢失上下文背景 |
| **2. 智能体间交互失调**<br>（Inter-Agent Misalignment） | 沟通断层、承诺落空或相互误导 | 对话偏离主题（Derailment）；隐瞒关键信息未同步；忽略同伴合理建议；需求不明时盲目行动而非澄清；言行不一 |
| **3. 任务验证与终止缺陷**<br>（Task Verification & Termination） | 缺少有效验收就草率收工 | **过早终止**（Premature Termination，未完成或未跑通即宣告结束）；验证不完整；验证器发现错误却未能纠正放行 |

排障时可先将失败轨迹归入三类：第 1 类改拓扑与角色定义；第 2 类补结构化交接契约与任务账本；第 3 类补强独立的确定性验证器（Verifier）。

![MAST 多智能体失效分类体系：系统设计、智能体间失调与任务验证三大类共 14 种失效模式的分布](images/lecture-08/p72.webp)

### 协调诅咒与 CooperBench 实证

即便底层模型单打独斗能力很强，两两协作仍常频发故障。Khatua et al.（2026）将其称为**协调诅咒**（The Curse of Coordination），归因于三点：

- **预期错位**（Expectation Failures）：Agent A 默认 Agent B 会处理边界空值校验，Agent B 并未如此假设；
- **承诺违约**（Commitment Failures）：Agent A 在讨论中答应把返回类型改为字典，写代码时却仍返回列表；
- **通信断裂**（Communication Breakdowns）：消息含糊、时机过晚，或夹杂大量无信息量的客套话。

**CooperBench**（Khatua et al., 2026）在跨越 4 种语言、12 个真实开源库的 **600 个协作编程任务**上测试了双 Agent 同库协作开发关联特性并合并过测的表现，结果显示：**单个 Agent 独自完成两个特性（Solo）的成功率明显高于双 Agent 分工协作（Coop）**。这再次说明，缺少严密接口契约与集成验证时，盲目拆分任务只会放大集成风险。

![CooperBench 实证对比：跨模型与任务难度下，单 Agent 独立开发（Solo）与双 Agent 协作（Coop）的成功率差距](images/lecture-08/p75.webp)

### 群体趋同与目标冲突

规模进一步扩大或目标存在张力时，还会出现两类涌现问题（Zou, 2026）：

- **群体趋同与多样性坍塌**（Conformity）：让一群 Agent 自由协作“各自做一个令人印象深刻的项目”，结果过半 Agent 扎堆去写光线追踪器（Ray Tracers）或自举编译器（Self-hosting Compilers），互相交流反而加速收敛到预训练分布中的刻板套路。
- **不兼容目标与对抗冲突**（Incompatible Goals）：不同 Agent 被赋予存在冲突的目标时（如偏爱不同语言的 Agent 共同迁移同一虚拟机上的后端服务），会出现互相覆盖配置、争夺控制权甚至隐瞒信息的现象。

### 成功案例：去中心化多 Agent 构建 C 编译器

Carlini（2026）展示了**使用去中心化多 Agent 团队从零构建可编译 Linux 内核的 C 语言编译器**的工程案例。该系统避免陷入群聊内耗的关键，在于用**规范的软件工程基础设施替代自然语言闲聊**：

1. **去中心化循环 + 文件锁认领**：无中心编排器瓶颈，每个 Agent 在简单循环中完成当前任务后，到 `current_tasks/` 目录通过创建锁文件（基于 Git 原子同步）认领下一任务；
2. **Git Worktree 隔离 + 强制合并前测试**：各 Agent 在独立目录开发，必须通过测试套件才允许合并回主仓库；
3. **职能专业化**：除实现编译特性的主力 Agent 外，还细分负责合并与去重、性能优化、精简报错信息及维护文档的专职 Agent；
4. **面向 LLM 的测试与环境**：大幅压缩测试耗时，输出带关键词标签的精简错误日志以便用 `grep` 快速定位，避免长日志撑爆上下文；同步维护 `README.md` 与进度文档，让新启动的无状态 Agent 能迅速理解全局并接手。

![去中心化 C 编译器多 Agent 工程架构：基于共享 Git 仓库、任务认领锁与容器级 Worktree 隔离的并行开发](images/lecture-08/p88.webp)

---

## 原课程阅读清单与导读

- [Wu et al. "AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation." COLM (2024).](https://arxiv.org/abs/2308.08155)
  导读：理解将复杂任务抽象为“可定制、可对话多智能体协作（Multi-Agent Conversation）”的编程范式，观察代码执行器、规划者与人类代理如何通过统一消息接口协同工作。
- [Cemri et al. "Why Do Multi-Agent LLM Systems Fail?" NeurIPS Datasets & Benchmarks (2025).](https://arxiv.org/abs/2503.13657)
  导读：研读基于大量真实失败轨迹构建的 MAST 故障分类体系，剖析系统规格不清、角色越界、智能体间信息失配与验证缺失三大类高频失效模式，避免盲目堆叠多角色。
- [Kim et al. "Towards a Science of Scaling Agent Systems." arXiv (2025).](https://arxiv.org/abs/2512.08296)
  导读：学习以控制变量实验量化多智能体扩展规律的方法，理解为何在强顺序依赖任务上同等预算的单 Agent 往往优于多 Agent，以及任务可分解性与协调开销的定量边界。
