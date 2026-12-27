# CS329Z Lecture 7：Agent 记忆架构

> 本讲基于 CoALA 认知分类框架解析 Agent 记忆的类型与设计轴，系统介绍四种主流记忆架构模式（经验复用、分层上下文、反思整合与后台冲突维护），并探讨记忆评测准则以及遗忘、投毒、隐私与过度个性化等开放挑战。

---

## 1. 为什么需要记忆与 CoALA

### 遗忘的三个层面

缺乏长期记忆的 Agent 在多轮或跨会话交互中，遗忘会从三个层面削弱可靠性与体验：

1. **丢失操作流程**（Loss of Procedure）：每次开启新会话，用户都要重新教一遍完成特定任务的步骤；
2. **丢失事实与偏好**（Loss of Knowledge）：上次交代过的个人偏好、项目代号更正或业务规则，在下一次对话中全部丢失；
3. **丢失任务进度与约束**（Loss of Progress）：在长会话或多阶段任务中，Agent 逐渐遗忘早期约束（例如用户明确要求“先检查收件箱并给出归档建议，未经我同意不要执行删除”，但上下文拉长后 Agent 忘掉禁令直接删光邮件）。

反过来，合理的记忆架构为 Agent 带来三项核心能力：**个性化**（Personalization，记住用户偏好）、**从经验中学习**（Learning from Experience，把一次任务学到的技能迁移至后续任务）以及**跨会话状态性**（Statefulness，支持随时接着处理上周未完成的任务）。

### Working Memory（工作记忆）

普林斯顿大学提出的**语言智能体认知架构**（CoALA: Cognitive Architectures for Language Agents, Sumers et al., 2024）给出了 Agent 记忆的标准分类框架。其中的中枢是**工作记忆**（Working Memory）——对应大语言模型当前的**上下文窗口**（Context Window），保存此时此刻直接可见并参与推理的信息（用户输入、系统目标、最新环境观测与内部思考链）。一切外部长期记忆都必须先被检索并载入工作记忆，才能影响下一步决策。

### Episodic、Semantic 与 Procedural Memory

围绕工作记忆，长期记忆（Long-term Memory）按内容性质分为三类：

- **情景记忆**（Episodic Memory）：存储过往经历与行为轨迹序列（Trajectories）。在对话助手中即历史会话原始日志，用于回答“上次我们怎么处理那个故障的？”。
- **语义记忆**（Semantic Memory）：存储关于世界与用户的事实知识（Facts）、概念、规则及个人偏好（例如“用户对花生过敏”“项目 P12 的负责人已变更为 Sarah”），也是通常所说“聊天机器人记忆功能”最常指代的类型。
- **程序性记忆**（Procedural Memory）：存储指导 Agent 行动的规则与技能（Skills），即关于“如何完成某类任务（HOW to complete tasks）”的操作规程、提示模板或可执行代码库。

![CoALA 语言智能体认知架构：工作记忆与情景、语义、程序性三类长期记忆及决策循环](images/lecture-07/p16.webp)

### Parametric Memory 与 Context Memory

工程上，语义知识与程序性技能既可固化在模型内部，也可存放在外部，因此需要区分**参数记忆**（Parametric Memory）与**上下文记忆**（Context Memory）：

| 维度 | 参数记忆（Parametric Memory） | 上下文记忆（Context Memory） |
| :--- | :--- | :--- |
| **物理存储位置** | 固化在语言模型的**权重参数**（Weights）中 | 存在外部磁盘或数据库中，按需检索注入**上下文窗口** |
| **语义记忆对应物** | 预训练与微调习得的常识与领域知识 | 实时检索注入的用户事实与知识库片段 |
| **程序性记忆对应物** | 模型内化的指令遵循与推理能力 | 检索加载的技能说明文件（Skill Files）或代码库 |
| **情景记忆对应物** | 不适用（权重无法精确无损回放单次对话） | 检索召回的历史对话与过往运行轨迹 |
| **更新方式与成本** | 需执行 SFT / RL 微调，周期长、成本高且难以精确删除单条事实 | 由上下文管理器实时读写更新，毫秒级生效、可精确增删改 |

---

## 2. 记忆管理的设计轴

### What、When、How

设计 Agent 记忆系统时，需要依次明确三个设计轴：

1. **存什么**（What）：原样保留对话流水账、提取结构化事实、归纳通用经验，还是封装可执行工作流？
2. **何时触发**（When）：由 Agent 在推理循环中把记忆读写当作**主动调用工具**（On-demand Agent Tools），由宿主程序在对话结束等节点**事件驱动触发**（Event-driven），还是由**后台异步进程**（Background Workers）空闲时定期整理？
3. **如何存储与检索**（How）：底层采用何种存储结构落盘，并用什么算法取回？

### 存储不只是 Vector DB

底层存储介质并非只有向量数据库，工程上主要有三种选择：

- **文件系统**（Filesystem）：把记忆或笔记保存为本地文本或 Markdown 文件（自带目录层级），让 Agent 直接用 `ls`、`grep`、`read`、`edit` 等工具管理（如 LangChain Agent Builder、OpenClaw）。优点是完全透明、人类可直接查看编辑，且无需维护额外数据库。
- **数据库**（Database）：语义模糊匹配用**向量数据库**；按时间戳、用户 ID、类别标签做结构化过滤时，轻量级 **SQLite 关系表**更直接可靠；精确查找专有名词、编号或代码符号时，**BM25 倒排索引**更合适。
- **知识图谱**（Knowledge Graphs，如时序知识图谱系统 Zep）：将记忆抽为带有效时间区间的“实体—关系—实体”图结构，适合多跳实体关联与随时间演变的事实查询。

---

## 3. 模式一：复用成功经验（Learning Procedures from Experience）

### Voyager 的可执行技能库

在开放世界游戏 Minecraft 中，**Voyager**（Wang et al., 2023）维护了一个持续扩充的**可执行代码技能库**（Skill Library）：

1. 面对新子目标（如“制作石剑”）时，编写 JavaScript 控制代码并在环境中执行；
2. 结合环境反馈与自我验证模块确认代码是否达成目标；
3. 验证通过后，为代码生成自然语言功能描述向量并存入技能库；
4. 后续面对更复杂目标时，直接从技能库检索已有基础函数进行组合。

实验表明，借助技能库，Voyager 在 102 次提示迭代内便打造出钻石工具，而去掉技能库的基线始终无法完成这一长程目标。

![Voyager 自主探索架构：自动课程、迭代提示自我验证与可执行代码技能库](images/lecture-07/p31.webp)

### Agent Workflow Memory（AWM）

当环境动作不是独立函数，而是网页操作（Web Navigation）这类多步交互轨迹时，**AWM**（Wang et al., 2024）提供了自动归纳工作流的思路：每当 Agent 完成一批具体网页任务（如“在商城搜索黑色跑鞋并按价格排序购买”），AWM 调用模型抽离具体商品名等常量，将轨迹归纳为带变量参数的**可复用抽象工作流子程序**（Workflows），注入后续任务的系统提示，减少同类流程的重复试错。

![Agent Workflow Memory（AWM）机制：从成功轨迹在线归纳可复用工作流并存入记忆](images/lecture-07/p35.webp)

### Skill Files 与渐进加载

Cao et al.（2026）等研究指出，从轨迹自动归纳出的僵化程序性记忆在动态环境或网页改版时往往不够鲁棒。因此，现代通用工程助手（如 Claude Code）最常用的程序性记忆形态是**结构化技能文件**（Skill Files）：每个技能是一个包含 `SKILL.md`（头部 YAML 声明名称与触发描述，正文写操作步骤与注意事项）及配套脚本/模板的目录。平时只在上下文中暴露名称与简短描述，遇到匹配任务时按需渐进加载，也便于人类工程师与 Agent 共同维护。

---

## 4. 模式二：管理分层上下文（Tiered Memory Hierarchy）

### MemGPT 的操作系统类比

**MemGPT**（Packer et al., 2023）借鉴操作系统的**虚拟内存与分页管理**（Virtual Memory & Paging）：内存（RAM）容量小但访问快，磁盘容量大但无法直接参与 CPU 运算，操作系统通过页表在两者之间按需换入（Page-in）与换出（Page-out）。

MemGPT 将有限的上下文窗口视为「主存（Main Context / Working Memory）」，将外部数据库视为「磁盘（External Context）」，并为模型提供专门的记忆管理工具，由模型自身像操作系统内核一样调度记忆。

### Working Context、Recall 与 Archival

MemGPT 将记忆划分为三个层级，配以明确的读写与搜索接口：

1. **工作上下文**（Working Context，位于提示词内部）：包含系统指令、一块可读写的**工作记忆块**（Working Context Memory，存放用户核心画像与当前任务状态），以及先进先出（FIFO）的近期消息队列。Agent 可调用 `working_context.write` 或 `working_context.replace` 直接改写这块“黑板”，无需检索即可随时可见。
2. **召回存储**（Recall Storage，外部对话历史库）：FIFO 队列溢出被挤出窗口的原始消息会自动落入 Recall Storage。Agent 不能篡改历史，但可调用 `recall_storage.search` 按关键词或日期范围回查。
3. **归档存储**（Archival Storage，外部长期向量知识库）：存放结构化事实、长文档与提炼后的长期记忆。Agent 可调用 `archival_memory.insert` 写入新知识，或用 `archival_memory.search` 做稠密向量检索将内容拉回工作上下文。

![MemGPT 分层上下文架构：工作上下文、FIFO 队列、Recall 对话存储与 Archival 向量归档存储](images/lecture-07/p44.webp)

### MemoryOS

沿着分层思路，**MemoryOS**（Kang et al., 2025）进一步细分为四个层级：**短期记忆**（Short-Term Memory，当前对话工作区）$\to$ **中期记忆**（Medium-Term Memory，近期会话主题段）$\to$ **长期记忆**与**画像记忆**（Long-Term & Persona Memory，跨周期沉淀的核心事实与用户特征），以明确的晋升、合并与淘汰机制管理不同时间跨度的信息。

![MemoryOS 分层记忆架构：短期（STM）、中期（MTM）与长期画像记忆（LPM）的存储、更新与检索](images/lecture-07/p49.webp)

---

## 5. 模式三与四：反思整合与后台记忆维护

### 反思性记忆整合：Reflexion 与 Generative Agents

**第三种模式是反思性记忆整合**（Reflective Memory Consolidation）——在原始经历写入长期记忆前，先由模型反思、提炼与抽象。除前文提到的 **Reflexion**（将单次失败轨迹提炼为自然语言教训供下次尝试）外，代表作还有斯坦福虚拟小镇智能体 **Generative Agents**（Park et al., 2023）。

在 Generative Agents 中，如果只把每天数百条琐碎观察（如“Klaus 早上 8 点在看书”“Klaus 9 点在写论文”“Klaus 在图书馆查资料”）平铺在记忆流（Memory Stream）中，Agent 很难形成高层认知与长期规划。系统因此设计了周期性**反思机制**（Reflection）：

1. 定期审视近期记忆流，由模型先提出 3 个最值得归纳的核心问题（如“根据最近观察，Klaus 最热衷于什么？”）；
2. 以这些问题为查询，按**新近度**（Recency）、**重要度**（Importance）与**相关度**（Relevance）加权检索相关原始观察；
3. 从片段中归纳出高层抽象结论（如“Klaus 全身心投入在他的研究项目上”），作为高级节点写回记忆流，并保留指向底层原始证据的指针（反思之上还可继续生成更高阶的反思树）。

![Generative Agents 认知架构：环境感知、记忆流、加权检索与周期性反思整合闭环](images/lecture-07/p54.webp)

### 睡眠期计算（Sleep-time Compute）

**第四种模式是记忆的主动维护、清理与冲突更新**（Memory Maintenance）。如果所有记忆整理都放在用户等待回复的在线阶段（Test-time）同步执行，既会拉高延迟，也难以做全局深度梳理。

**睡眠期计算**（Sleep-time Compute, Lin et al., 2025 / Letta）借鉴人脑在睡眠中整理记忆的机制：在没有用户交互的后台空闲期（Offline / Sleep-time），启动后台计算进程深度阅读白天积累的原始对话与文档、做关联推理、预计算潜在问题并重组索引。下次在线查询时，只需很少的实时计算即可直接调用整理完备的记忆。

![Sleep-time Compute（睡眠期计算）示意图：将重计算记忆整合由在线推理前移至后台空闲期](images/lecture-07/p58.webp)

### A-Mem 与记忆管理 Agent

相比固定规则，**A-Mem**（Agentic Memory, Xu et al., 2025）参考卡片盒笔记法（Zettelkasten），构建专门的**记忆管理智能体**（Memory Management Agent）：写入新记忆时，不仅生成关键词标签与上下文摘要，还会检索已有记忆网络，动态建立新旧记忆卡片之间的双向链接，并刷新相关旧卡片的上下文表征。

### Mem0 的冲突消解操作

跨会话场景中用户信息会不断变化：上个月说“我是素食主义者”，这个月可能说“我开始吃海鲜了”；昨天项目叫 Alpha，今天改名 Beta。如果系统只会盲目追加（Append-only），检索时会把矛盾的新旧事实一起塞进上下文，导致回答自相矛盾。

**Mem0**（Chhikara et al., 2025）为此设计了冲突检测与更新流水线：从新对话抽出候选事实后，先从向量与图存储中检索最相似的已有条目，再由模型决策执行**四种原子操作**之一：

- **`ADD`**：全新信息、与现有记忆无交集，新增记录；
- **`UPDATE`**：补充或更正某条既有记忆，更新内容并保留演化记录；
- **`DELETE`**：用户明确否定或推翻旧事实，移除或标记失效；
- **`NOOP`**（No Operation）：信息已存在或无需保存，不做写入。

![Mem0 记忆提取与图冲突消解流水线：通过 ADD、UPDATE、DELETE、NOOP 维护长期记忆一致性](images/lecture-07/p64.webp)

---

## 6. 记忆系统的评测准则

设计记忆架构容易，证明其有效却很困难。一个合格的 Agent 记忆评测基准（Memory Benchmark）应同时满足四项设计准则（Desiderata）：

1. **真实性**（Realistic）：信息源（Haystack）及后续查询与任务都应贴近真实 Agent 使用场景；
2. **长上下文跨度**（Long-Context）：若总历史只有两三千 Token，全塞进上下文窗口就能解决，测不出外部记忆系统的价值；
3. **挑战性**（Challenging）：题目过于简单会导致所有方法都接近满分，无法区分不同架构的失效边界；
4. **可验证性**（Verifiable）：任务成败需有客观、可自动判定的标准答案（Ground Truth）或约束检查。

---

## 7. 遗忘、投毒与用户控制

工程落地中，Agent 记忆仍面临三类开放挑战：

### 未来相关性与遗忘（Choosing What to Remember and Forget）

- 信息产生当下，系统**无法预知它在几个月后是否重要**（例如用户随口开玩笑说“我恨不得搬到火星去”，究竟该当作人生规划写入长期记忆还是忽略？Ma et al., 2026）。
- 什么都不删，检索噪声、上下文开销与维护成本会持续攀升；激进按时间淘汰，又可能误删低频但关键的安全约束或未兑现承诺。

### 记忆投毒（Memory Poisoning）

Chen et al.（2024）指出，无记忆系统中一次间接提示注入（如恶意邮件）最多影响当前单次会话；而在带长期记忆的 Agent 中，攻击者可通过外部网页、文档或邮件诱导 Agent 将恶意规则或后门操作**写入长期语义记忆或技能库**。一旦落盘，它就会成为跨越未来所有会话的“持久化后门”，每逢相关关键词被检索出来就会劫持模型行为。

因此，记忆写入必须严格记录**来源信任级别**（Provenance），绝不允许不可信的外部工具输出将自身升级为系统级永久规则。

![AgentPoison 记忆投毒威胁模型：通过优化触发器将恶意示范植入长期记忆库以劫持后续推理](images/lecture-07/p98.webp)

### 隐私边界与过度个性化（Privacy & Over-personalization）

- **跨情境隐私泄露**（Shao et al., 2025 / PrivacyLens）：用户在私聊中透露的健康状况、薪资或住址被存入长期记忆；几天后让 Agent 给外部客户回商务邮件时，Agent 检索出这些私人信息并写入外发邮件。
- **过度使用记忆**（Over-personalization, Hu et al., 2026）：模型容易出现“只要上下文里检索出了某条记忆，就硬要在回答里用上”的倾向——例如用户上周提过喜欢猫咪，今天问一道数据库 SQL 优化题，模型却在代码注释里塞满猫咪比喻。解决思路既包括更精准的相关性过滤，也包括训练模型**主动忽略进入上下文但与当前任务无关的记忆**，同时为用户提供查看、编辑与一键清除记忆的透明控制权。

---

## 原课程阅读清单与导读

- [Sumers et al. "Cognitive Architectures for Language Agents." TMLR (2024).](https://arxiv.org/abs/2309.02427)
  导读：通过 CoALA 认知架构框架，系统区分工作记忆（Working）与三类长期记忆（情景 Episodic、语义 Semantic、程序性 Procedural），建立设计语言 Agent 记忆与决策循环的统一术语体系。
- [Packer et al. "MemGPT: Towards LLMs as Operating Systems." arXiv (2023).](https://arxiv.org/abs/2310.08560)
  导读：借鉴操作系统虚拟内存分层思想，理解 Agent 如何通过自主调用内存读写函数在主上下文（Main Context）与外部归档存储（External Context）之间动态换入换出，突破固定窗口限制。
- [Park et al. "Generative Agents: Interactive Simulacra of Human Behavior." UIST (2023).](https://arxiv.org/abs/2304.03442)
  导读：剖析“记忆流（Memory Stream）+ 时效/重要性/相关性综合检索 + 周期性反思整合（Reflection）”的经典架构，理解原始观测如何被提炼为高层抽象洞见并驱动长期连贯规划。
