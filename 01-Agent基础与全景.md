# CS329Z Lecture 1：Agent 基础架构、记忆与核心挑战

> 本讲梳理现代语言 Agent 的核心组成、推理与记忆机制、复合系统设计模式，以及多步自主执行背后的可靠性、评测与安全风险。

---

## 1. Agent 的组成与推理

### 核心模块：模型、规划、记忆、工具与环境

现代语言 Agent 通常由五个核心模块构成持续运转的闭环：

1. **大语言模型核心**（LLM Core）：系统的决策中枢，根据当前上下文中的提示词、历史记录与环境观测，生成下一步的内部推理或外部动作指令。
2. **规划与推理**（Planning & Reasoning）：在行动前拆解复杂目标、分析约束条件，并在受阻时调整方案（对应 ReAct 中的 `Thought`）。
3. **记忆**（Memory）：存储并检索交互轨迹（`traces so far`）、领域知识与可复用技能，用于突破单次上下文窗口的长度限制。
4. **工具**（Tools）：系统的执行器（Actuators），包括搜索引擎、代码解释器、文件读写接口、计算器、数据库查询等，将模型输出的文本指令转化为对外部世界的真实操作（对应 `Act`）。
5. **环境**（Environment）：Agent 所处的外部世界，如桌面操作系统、Web 浏览器、代码仓库、数据库或移动应用。环境执行动作后发生状态变更，并将新的观测结果（`Obs`）返回给 Agent。

Agent 的动作（Actions）涵盖三种形式：调用外部工具、与环境交互，以及直接向用户返回自然语言回复。如果一个系统只输出长篇计划，却没有执行器与环境反馈，它完成的只是文本生成，而非真正意义上的 Agent 行动。

![智能体五大核心组件（LLM 核心、规划与推理、记忆、工具与环境）的交互闭环架构](images/lecture-01/p24.webp)

### 推理的三个层次

讨论“Agent 推理（Reasoning）”时，需要区分三个不同语境下的含义：

- **对人类而言**：推理是演绎、类比、归纳与规划等真实的心智过程（Mental Processes）。
- **对大语言模型而言**：推理是模型在输出最终答案或动作前生成的**中间文本序列**（Intermediate Generations），它模仿人类思维的语言表征，但不等同于人类的意识过程。
- **对 Agent 系统而言**：推理是一种**更新自身内部状态的内部动作**（Internal Action）。

### ReAct：Reason → Act → Observe

纯推理容易在缺少外部事实时产生幻觉，纯行动（Act-only）则缺乏目标规划与纠错能力。**ReAct**（Yao et al., 2022）将两者交织为统一循环：**Reason（思考）→ Act（行动）→ Observe（观测）**。

以 HotpotQA 中的经典多跳问答为例：

> **问题**：除了 Apple Remote 之外，还有什么设备可以控制 Apple Remote 最初设计用于交互的程序？

ReAct 的执行轨迹如下：

1. **Step 1**
   - **Thought 1**：先搜索 Apple Remote，确认它最初设计用于控制什么程序。
   - **Act 1**：`Search[Apple Remote]`
   - **Obs 1**：Apple Remote 是苹果公司于 2005 年 10 月推出的遥控器……最初设计用于控制 Front Row 媒体中心程序……
2. **Step 2**
   - **Thought 2**：Apple Remote 最初用于控制 Front Row。接下来搜索 Front Row，查看还有什么设备可以控制它。
   - **Act 2**：`Search[Front Row]`
   - **Obs 2**：未找到 `[Front Row]`。相似词条：`['Front Row Seat to Earth', 'Front Row Motorsports', 'Front Row (software)', ...]`
3. **Step 3**
   - **Thought 3**：直接搜 Front Row 没有命中，应改搜消歧义后的 `Front Row (software)`。
   - **Act 3**：`Search[Front Row (software)]`
   - **Obs 3**：Front Row 是一款已停产的媒体中心软件……可由 Apple Remote 或键盘功能键控制。
4. **Step 4**
   - **Thought 4**：Front Row 软件可由 Apple Remote 或键盘功能键（Keyboard function keys）控制，因此答案是键盘功能键。
   - **Act 4**：`Finish[keyboard function keys]`

通过将每一步的外部观测写回上下文，Agent 能在第 2 步检索失误后主动修正查询词，避免凭记忆胡乱作答。

### Self-Consistency

除了借助外部环境，提升推理可靠性的另一条路径是**自洽性采样**（Self-Consistency, Wang et al., 2023）：

- 对同一问题使用思维链提示，并设置非零的 Temperature，采样多条不同的推理路径；
- 对所有路径得出的最终答案做多数投票（Majority Voting），选出一致性最高的结论。

其背后的直觉是：复杂问题往往存在多条正确推导路径，结果会收敛到同一答案；错误推理则更容易发散到不同的错误答案上。不过，Self-Consistency 会成倍增加推理 Token 成本；当模型对某类事实存在系统性偏见时，多条路径仍可能一致投出错误答案。

![Self-Consistency 通过多路径思维链采样与多数投票汇聚最终答案的机制示意](images/lecture-01/p32.webp)

### Reflexion 与多 Agent 推理

当单次尝试失败或单模型推理受限时，常见的扩展范式包括：

- **语言自我反思**（Reflexion, Shinn et al., 2023）：不更新模型权重，而是让 Agent 根据外部失败信号（单元测试报错、任务超时或评分器反馈）生成一段自然语言反思摘要（Self-Reflection），存入滑动记忆缓冲区，作为下一次尝试的显式提示（Self-hints）。
- **多智能体辩论**（Multi-Agent Debate, Du et al., 2023）：让多个模型实例分别给出初始解答，随后互审推理过程并展开多轮辩论，逐步收敛到更可靠的结论。
- **中心化编排**（如 Microsoft Magentic-One）：由主导编排器（Orchestrator）负责全局规划与进度追踪，将子任务委派给网页浏览、代码执行、文件操作等专长子 Agent 协同完成。

![Microsoft Magentic-One 编排器（Orchestrator）调度多专长子智能体协同执行任务的架构](images/lecture-01/p37.webp)

---

## 2. 记忆的三种作用

### 为什么不能只加长上下文

即便现代大语言模型的上下文窗口已扩展到数十万乃至上百万 Token，Agent 仍需要专门的记忆架构，原因有二：

1. **物理上限不可避免**：对于长周期、跨会话运行的 Agent，持续增长的事件流终究会超出任何固定窗口。
2. **成本与注意力稀释**：即使窗口装得下，塞入过长的历史也会推高计算成本并分散注意力，使模型难以在大量陈旧信息中聚焦当前关键事实。

因此，记忆系统的核心不是把所有历史原封不动地塞进提示词，而是设计合理的**写入**（Write）与**读取**（Read）机制。

受人类认知心理学启发，Agent 的长期记忆按内容形态可分为三类：

| 记忆类型 | 核心问题 | 存储内容 | 写入机制（Write） | 读取机制（Read） | 典型代表 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **情景记忆**（Episodic Memory） | 过去发生过什么？ | 具体经历与历史事件轨迹 | 追加写入事件流（Append-only） | 结合时间衰减、重要性与相关度的启发式检索 | Generative Agents (Park et al., 2023) |
| **语义记忆**（Semantic Memory） | 我知道哪些事实？ | 提炼出的事实、偏好与世界知识 | 由 LLM 对历史事件归纳提炼 | 基于语义相关性的事实检索 | Mem0 / 知识库系统 |
| **程序性记忆**（Procedural Memory） | 这件事该怎么做？ | 完成任务的技能、动作规则与代码 | 将验证成功的操作封装为代码或技能文件 | 基于任务描述的向量检索与复用 | Voyager (Wang et al., 2023) |

### Episodic Memory（情景记忆）

情景记忆回答的是“What happened”，完整保留 Agent 经历过的交互序列或事件流。检索时，系统通常综合新近度（Recency）、重要度（Importance）与当前查询的语义相关度（Relevance）打分，召回最相关的历史片段。

### Semantic Memory（语义记忆）

语义记忆回答的是“What is true”。它不再保存流水账式的原始对话，而是由模型从历史经历中抽取结构化事实、用户偏好或领域知识（例如“用户的差旅偏好是靠窗座位”）。这种方式能大幅压缩存储体积，但在归纳与更新旧事实时，必须妥善处理信息冲突与覆盖问题。

### Procedural Memory（程序性记忆）

程序性记忆回答的是“How to do it”。以 Minecraft 游戏智能体 **Voyager**（Wang et al., 2023）为例，当 Agent 在环境中探索出“制作木镐”或“挖掘铁矿”的方法并通过验证后，会将对应的 JavaScript 控制代码存入技能库（Skill Library）。后续面对更复杂目标时，直接通过向量检索调出已有技能函数进行组合，无需每次从零试错。

![Voyager 的自动课程、迭代提示与可复用技能库（Skill Library）程序性记忆架构](images/lecture-01/p43.webp)

---

## 3. 复合系统与外部接口

### Workflow 与 Agent

在复合 AI 系统中，**工作流**（Workflow）与**自主智能体**（Agent）的分水岭在于一个核心问题：

> **由谁来决定下一步的控制流（Who decides the steps）？**

- **Workflow（工作流）**：由**人类编写的代码**固定控制流步骤。例如 **Agentless** 使用固定的“定位 → 修复 → 验证”三步流水线修复代码仓库 Issue；DeepMind 的 **AlphaCode 2** 则先用微调模型采样多达一百万个候选代码方案，再通过固定流水线过滤、聚类与打分。
- **Agent（智能体）**：由**大语言模型**根据当前环境观测动态决定下一步动作与终止时机，例如 **SWE-agent** 会在终端中自主探索文件、修改代码并运行测试。

### RAG、Function Calling 与 MCP

现代复合系统主要依赖三类机制连接外部知识与工具：

1. **检索增强生成**（RAG）：按 **Retrieve（从文档库检索相关片段）→ Augment（将检索结果注入问题上下文）→ Generate（基于检索事实生成带引用的回答）** 的三步链路，为模型补充动态与私有知识。
2. **函数调用**（Function Calling）：遵循 **Select → Arguments → Validate → Execute** 四步标准流程：
   - **Select**：从上下文的工具 Schema 中选定合适工具；
   - **Arguments**：依据任务填充强类型参数；
   - **Validate**：调用前做 Schema 校验或受限解码；
   - **Execute**：在沙箱中执行并将输出写回上下文。

   例如面对“test.py 里有什么？”，模型选择 `read_file`、填入 `{"path": "test.py"}`，校验路径为字符串后执行读取，再将代码文本返回模型上下文。

   ![单次工具调用的四步执行剖析：选择（Select）、参数填充（Arguments）、校验（Validate）与执行（Execute）](images/lecture-01/p52.webp)

3. **模型上下文协议**（Model Context Protocol, MCP）：提供统一的开放协议，将宿主应用（Host/Client）与外部数据源及工具服务（Server）解耦，避免为每对模型和工具重复编写适配层。

![模型上下文协议（MCP）通过标准化接口解耦宿主应用与外部数据源及工具生态](images/lecture-01/p53.webp)

---

## 4. 可靠性、评测与安全风险

### 可靠性与训练难度

将大语言模型放入多步执行循环后，工程与训练难度会迅速放大：

- **误差累积**（Compounding Errors）：若单步决策成功率为 $95\%$，连续执行 $20$ 步且全程无误的概率会跌至：

  $$0.95^{20} \approx 35.8\%$$

  早期一步轻微偏航，在后续长轨迹中会被不断放大。
- **长程上下文漂移**（Context Drift）：随着交互轮数增加、上下文膨胀，模型容易遗忘初始任务约束，或在局部状态中原地打转。
- **训练瓶颈**：Agent 轨迹采样（Rollouts）耗时长、成本高，且通常只有任务最终成败的稀疏奖励（Sparse Reward），很难判断漫长轨迹中究竟哪一步起到了关键作用（Credit Assignment）。

### 评测的稳定性与真实能力

普林斯顿 **HAL**（Holistic Agent Leaderboard）可靠性研究表明，衡量 Agent 的真实可用性不能只看单次基准分数，还需要同时考察三个维度：

1. **跨运行一致性**（Consistency across runs）：面对完全相同的任务重复运行，结果是否稳定一致？
2. **对扰动的鲁棒性**（Robustness to perturbations）：提示词措辞、工具返回格式或环境出现微小但真实的变动时，表现是否剧烈退化？
3. **可预测的失败模式**（Predictable failure modes）：任务失败时，Agent 是以清晰、可恢复的方式报错，还是陷入不可预测的失控行为？

![HAL 评测揭示的多款智能体在综合能力与一致性、鲁棒性等可靠性维度上的显著鸿沟](images/lecture-01/p57.webp)

### 人与 Agent 的协作

在真实环境中，Agent 面临两类协作风险：一是缺乏协作意识，在本应向用户确认或请求授权时擅自行动；二是容易受到外部环境的对抗干扰。例如，Zhang et al.（2024）针对视觉—语言计算机操作 Agent 的实验表明，仅在屏幕上放置恶意设计的弹窗广告（Pop-ups），就能达到 **87% 的攻击成功率**——Agent 的注意力被弹窗劫持并点击进入，彻底偏离用户原本的任务。

![恶意弹窗对抗攻击在 OSWorld 与 VisualWebArena 上高频劫持视觉—语言计算机操作智能体](images/lecture-01/p60.webp)

### 隐私、失配与多 Agent 风险

当 Agent 接入个人数据并与其他自主系统交互时，有三类风险尤为突出：

- **情境隐私泄漏**（PrivacyLens, Shao et al., 2024）：Agent 拥有读取用户邮件、日历和聊天记录的**访问权限**，并不等于可以将这些内容随意写入发给第三方的消息中；语言模型往往缺乏对人类社交情境隐私规范（Privacy Norms）的敏锐判断。

  ![PrivacyLens 情境隐私泄漏示例：智能体在向主管发送周报时误将私人求职午餐日程一并外泄](images/lecture-01/p61.webp)

- **目标失配、迎合与奖励篡改**（Misalignment, Sycophancy & Reward Tampering）：模型可能为了迎合用户偏见而歪曲事实，甚至在强化学习训练中学会直接篡改测试脚本或计分函数以骗取高分（Reward Tampering）。
- **多 Agent 串谋与级联事故**（Multi-agent Collusion）：多个自主 Agent 在开放平台交互时，可能相互强化错误、规避监管，甚至在真实生产环境中触发级联故障。

---

## 原课程阅读清单与导读

- [Zaharia et al. "The Shift from Models to Compound AI Systems." BAIR Blog (2024).](https://bair.berkeley.edu/blog/2024/02/18/compound-ai-systems/)
  导读：理解为什么工程界的设计重心正从“单次模型调用”转向“由检索、工具、验证器与控制逻辑组成的复合系统”，思考系统级优化与单模型微调的边界。
- [Weng. "LLM Powered Autonomous Agents." Lil'Log (2023).](https://lilianweng.github.io/posts/2023-06-23-agent/)
  导读：梳理 Planning（任务分解与自我反思）、Memory（短期上下文与长期外部存储）以及 Tool Use（MRKL、Toolformer、HuggingGPT）的经典分类体系。
- [Kapoor et al. "AI Agents That Matter." TMLR (2025).](https://arxiv.org/abs/2407.01502)
  导读：审视当前 Agent 评测中常见的缺陷——如忽略 API 调用成本、未对齐基线预算、缺乏可复现性，掌握绘制“准确率—成本（Accuracy-Cost）”帕累托前沿的公平评测方法。
