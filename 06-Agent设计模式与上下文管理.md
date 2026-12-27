# CS329Z Lecture 6：Agent 设计模式与上下文管理

> 本讲梳理三类核心设计模式：五种可组合的 Workflow 模式、六种推理与行动/规划执行分离模式（ReAct、Reflexion、CRITIC、CodeAct、ReWOO、LLMCompiler），以及长任务的五种上下文管理模式，并以极简编码底座 Pi 为例剖析这些模式在工程中的协同与取舍。

---

## 1. 控制流选择与五类 Workflow 模式

### 模式是可组合的半成品

Martin Fowler 在《企业应用架构模式》中写道：“设计模式都是半成品——你永远必须根据自己的具体环境亲手完成并调适它们。”在设计复合 AI 系统时，首要决策是：**控制流（Control Flow）应该放在哪里？**

| 维度 | 工作流（Workflows） | 自主智能体（Agents） |
| :--- | :--- | :--- |
| **控制流主导者** | **程序代码**（Code） | **大语言模型**（LLM） |
| **动态适应方式** | 按预先编写的分支、路由与固定循环执行 | 根据每步环境观测（Observations）自主决定下一步动作 |
| **适用场景** | 结构清晰、步骤可重复、需要高可预测性的任务 | 路径无法穷举、需要多轮探索与灵活应变的开放任务 |
| **典型实例** | 客服工单分类 $\to$ 检索对应政策 $\to$ 生成回复草稿 | 使用终端与搜索工具自主排查并修复未知线上 Bug |

实际系统中，Workflow 与 Agent 并非非此即彼，而是可以互相嵌套组合。Anthropic（Schluntz & Zhang, 2024）将最常用的复合工作流归纳为五种基础模式。

### Prompt Chaining（提示链）

**提示链**将复杂任务拆为按固定顺序执行的子步骤（$\text{LLM}_1 \to \text{Gate} \to \text{LLM}_2 \to \text{LLM}_3$），每步聚焦单一小任务，并在步骤间插入确定性的**程序校验门**（Programmatic Gate）。

- **典型场景**：生成技术文档大纲 $\to$ 校验是否覆盖必选章节 $\to$ 按大纲逐节撰写正文 $\to$ 翻译为目标语言。
- **工程权衡**：以增加串行延迟换取单步准确率与可检查性；若缺少有效中间校验门，前步错误会直接传导至下游。

### Routing（路由）

**路由模式**先由分类器或轻量模型判断输入类型，再分发到专门定制的下游分支（不同提示词、工具集或不同尺寸的模型）。

- **典型场景**：将客服咨询分流到“退款售后”“技术排查”“常见 FAQ”分支；或把简单问题交给廉价快速的小模型，把复杂数学/编程问题交给高阶推理模型。
- **工程权衡**：实现关注点分离（Separation of Concerns）并降低整体成本，避免单个提示词同时维护几十条规则时互相干扰。

### Parallelization（并行化）

**并行化模式**将工作分发到多个并发调用同时执行，再由聚合器（Aggregator）汇总结果，包含两种形态：

1. **分片并行**（Sectioning）：将任务拆为彼此独立的子维度并发处理。例如一路生成用户回复、另一路并发做安全护栏（Guardrails）审查；或并发从多个维度评估同一份代码。
2. **投票聚合**（Voting）：对同一输入并发运行多次采样或不同提示策略，通过多数投票或综合评判得出结论（如多次安全扫描或代码漏洞检查）。

### Orchestrator-Workers（编排器—工作者）

**编排器—工作者模式**由中央编排大模型（Orchestrator）依据当前输入**动态拆解子任务**，委派给多个专长工作者模型（Workers）并行或串行执行，最后汇总产出。

- **与分片并行（Sectioning）的区别**：Sectioning 的拆分方式在代码里事先写死；Orchestrator-Workers 的子任务数量和内容无法预先确定，需由编排器根据输入动态规划（例如开发跨文件功能时，先查看仓库结构再决定派几个 Worker 修改哪些文件）。

### Evaluator-Optimizer（评估器—优化器）

**评估器—优化器模式**由生成器（Generator）与评估器（Evaluator）构成闭环：生成器产出方案，评估器按明确标准给出具体改进意见（Feedback），生成器据此迭代修改，直至通过评估或达到轮数上限。

- **生效前提**：（1）任务具备清晰、可表述的评价标准；（2）评估器能准确识别缺陷，且生成器能依据反馈真正改进。

---

## 2. 组合模式与推理行动

### 复合系统案例：STORM 与 Archon

复杂系统通常由上述五种基础模式组合而成：

- **STORM**（Shao et al., 2024，斯坦福自动化维基百科长文生成系统）：融合多种工作流模式——先借助 **Orchestrator-Workers / Parallelization** 检索主题并生成多视角专家角色（Personas）；再让各视角与检索源展开多轮问答访谈（类似 **Evaluator-Optimizer** 的追问循环）；最后通过 **Prompt Chaining** 将访谈记录整理为大纲、分节草稿并合成为带引用的综述长文。

  ![STORM 复合系统架构：综合运用 Prompt 链、并行化、编排器—工作者与近似评估器—优化器模式](images/lecture-06/p24.webp)

- **Archon**（Saad-Falcon et al., 2024）：将生成、采样、重排（Reranker）、融合（Fuser）、验证（Critic）等推理时组件抽象为模块化图层，通过架构搜索在给定算力预算下寻找最优复合推理结构。

### ReAct

当固定工作流无法覆盖任务、需要模型自主与环境交互时，便进入 **Agent 推理与行动模式**（Reasoning & Acting Patterns）。其中最具代表性的是 **ReAct**（Yao et al., 2023）：模型在采取外部行动（Act）前先显式输出内部思考（Reason / Thought），再依据环境观测（Observe）更新认知并决策下一步。

原始论文的一个关键发现是：将 ReAct 与思维链结合、尤其是**用 ReAct 格式的成功轨迹微调模型**后，效果大幅提升。如今，在后训练（Post-training）阶段使用工具调用轨迹微调已成为主流大模型的标准工序。

### Reflexion

当 ReAct 在单次尝试（Trial）中失败时，**Reflexion**（Shinn et al., 2023）引入跨尝试的语言强化学习循环：

1. **Actor**（行动者）在环境中执行轨迹；
2. **Evaluator**（评估器）对结果打分（如单元测试是否通过、任务是否完成）；
3. **Self-Reflection**（自我反思模型）将失败轨迹与外部评估信号提炼为具体经验教训（例如“上次失败是因为未检查数组为空就直接访问索引 0，下次应先判断长度”），写入短期情景记忆指导下一轮尝试。

消融实验表明，跨轮次准确率提升的关键在于**模型提炼出的反思总结（Reflection）**，而不仅是把上次失败的原始长轨迹原样塞回上下文。

![Reflexion 语言强化学习架构与算法：Actor、Evaluator、Self-Reflection 与情景记忆闭环](images/lecture-06/p38.webp)

### 自我批评的局限与 CRITIC

若缺少外部环境反馈，单纯让大模型反问自己“你确定吗？请检查并修正答案”是否有效？

Huang et al.（2024）的研究指出了**无外部证据的内省自我修正**（Intrinsic Self-Correction）的局限：在没有外部工具或真实验证器提供新信息时，让模型盲目自我批评反而常导致性能下降——模型容易动摇，把原本正确的答案改为错误答案。

为此，**CRITIC**（Gou et al., 2024）提出**工具交互式批评**（Tool-Interactive Critiquing）：验证器（Verifier / Critic）不再凭空挑刺，而是先调用外部工具（代码解释器运行代码、搜索引擎核查事实、计算器验算公式），拿到客观反馈后再指导模型修正。这确立了一条明确的工程准则：**自我反思必须建立在外部环境或确定性工具的真实反馈之上**。

![CRITIC 工具交互式批评架构及多轮外部工具验证带来的准确率提升曲线](images/lecture-06/p42.webp)

### CodeAct

传统工具调用每次输出一个 JSON 对象、触发一个函数。设想如下任务：

> “请比较智能手机型号 `CodeAct 1` 在美国、日本、德国和印度四个国家的税后折合美元售价，找出最划算的国家。”

使用 **JSON Actions** 时，模型需逐轮调用 `get_price`、等待返回、再调 `get_tax`、再调 `convert_currency`，4 个国家乘 3 个步骤要往返十余回合，既慢又费 Token。

**CodeAct**（Wang et al., 2024）的核心想法是用**可执行代码（Python）作为动作空间**：模型直接编写包含 `for country in ["USA", "Japan", "Germany", "India"]:` 循环、变量赋值与 `min()` 比较的脚本，在沙箱中一次性运行，**1 个回合内**即可算出精确结果 `Japan 904.0`。实验表明，代码动作空间不仅大幅减少交互轮数与 Token 开销，也凭借控制流表达力提升了复杂任务的成功率。

![CodeAct 实证对比：以可执行代码作为动作空间在多模型上的更高成功率与更少交互轮数](images/lecture-06/p46.webp)

---

## 3. 规划与执行分离

### ReWOO

标准 ReAct 每调用一次工具，都要把不断变长的历史记录重新带入下一步推理。对于前期即可预见工具步骤的任务，**ReWOO**（Reasoning WithOut Observation, Xu et al., 2023）将规划与执行拆为三阶段：

1. **Planner**（规划器）：不执行工具，直接输出带占位变量的完整计划图（如 `Plan 1: 搜索某电影导演 -> #E1`；`Plan 2: 搜索 #E1 的出生年份 -> #E2`）；
2. **Worker**（执行器）：按依赖顺序调用工具，将返回值填入 `#E1`、`#E2`，期间不调用大模型；
3. **Solver**（求解器）：将原问题与填好的证据变量一次性交给模型生成最终答案。

通过避免在每个中间步骤重复 Prefill 长历史，ReWOO 显著降低了 Token 开销（如在 HotpotQA 上以更少 Token 取得了更高准确率）。

![ReWOO 与 Direct、CoT、ReAct 的准确率及 Token 消耗对比](images/lecture-06/p49.webp)

### LLMCompiler

ReWOO 的静态计划在工具结果出乎意料、需要调整后续步骤时会受阻。**LLMCompiler**（Kim et al., 2024）借鉴编译器指令调度设计了三组件架构：

1. **LLM Planner**：将请求分解为带显式依赖关系的有向无环图（DAG）任务流；
2. **Task Fetching Unit**：实时监控依赖图，前置依赖一就绪就将对应工具调用**并发调度**（Parallel Execution）给 Executor；
3. **Dynamic Replanning**（动态重规划）：当中间结果需要进一步探索时，将状态反馈回 Planner 动态更新后续执行图。

![LLMCompiler 架构：Function Calling Planner、Task Fetching Unit 与 Executor 依赖并行调度](images/lecture-06/p50.webp)

### 现代并行调用与选型

现代前沿模型已原生支持**并行工具调用**（Parallel Tool Calling，单次回复同时发出多个独立工具请求），简单的无依赖并发已不必额外部署编译器框架。但在子任务依赖复杂、或需对子 Agent（Sub-agents）做有向图编排时，ReWOO 与 LLMCompiler 的「显式规划 + 依赖感知并发调度」依然能有效降低端到端延迟。

---

## 4. 长任务的上下文管理模式

### Focus 与 Continuity

在长达数十步的复杂任务中，上下文管理直接决定系统能否稳定运行，需同时满足两条看似矛盾的原则：

1. **保持聚焦**（Focus the Context）：窗口内只保留当前子任务真正需要的信息，避免过时日志引发上下文膨胀（Context Bloat）与注意力分散；
2. **维持连续性**（Preserve Continuity）：裁剪上下文时绝不丢弃用户初始目标、硬性约束、已确认事实与当前进度，同时尽量保持前缀稳定以复用 **KV Cache**。

工程实践由此提炼出五种可组合使用的上下文管理模式。

### 模式一：持久化事件日志与视图重建（Event Log）

以 **OpenHands** 为代表。系统的唯一事实来源（Source of Truth）是严格追加、不可篡改的底层事件日志（Immutable Append-only Event Log），完整记录每次用户输入、模型输出与原始工具返回；每轮送给模型的 `messages` 列表并非日志本身，而是由上下文管理器（Context Manager）按当前策略**从事件日志动态投影重建**的视图。这既保证了审计与回放的完整，又允许灵活裁剪模型输入，并便于挂载外部监控钩子（Hooks）。

![OpenHands 持久化事件流（Event Stream）与沙箱运行时的解耦架构](images/lecture-06/p62.webp)

### 模式二：记忆卸载（Memory Offloading）

以 **MemGPT** 为代表。当某段重要信息（如中间查到的长参考资料或阶段性结论）暂时不用但后续可能还需要时，让 Agent 主动调用工具将其写入外部记忆或本地文件，随后将其从上下文窗口移除，待需要时再按需检索回读。

### 模式三：上下文压缩（Compaction）

当历史对话与动作序列累积过长时，调用模型将早期多轮“思考—行动—观测”浓缩为几百 Token 的高密度结构化摘要（Summary），替换原本数万 Token 的历史。对于复杂任务，压缩步骤本身可设计为专门核对「目标、约束、已完成项、待办项与关键证据路径」的子流程。

### 模式四：观测屏蔽（Observation Masking）

在编程或数据分析 Agent 中，撑爆窗口的往往不是模型思考或调用指令，而是工具返回的**巨型观测输出**（如 `cat` 或测试运行打印出的数千行日志）。

JetBrains Research（2025）等研究表明，相比用 LLM 对全部历史做自然语言摘要，零模型开销的**观测屏蔽**往往更简单有效：保留历史中全部的思考（Thoughts）和工具调用指令（Actions），但将 $N$ 步之前的旧工具观测截断或替换为简短占位符（如 `[Observation from step 3 omitted (12,400 chars); key findings were used in step 4]`）。模型既记得自己做过什么，又不会被陈旧输出淹没。

![三种上下文管理策略对比：原始 Agent、观测屏蔽（Observation Masking）与 LLM 摘要压缩](images/lecture-06/p67.webp)

### 模式五：上下文隔离与渐进式披露（Context Isolation & Skills）

- **上下文隔离**（Context Isolation / Sub-agents）：主 Agent 遇到需翻阅大量文件或多次试错的局部子任务（如“在代码库中定位某函数定义”）时，派生拥有**独立全新上下文窗口的子智能体**（Sub-agent）执行；子智能体跑完十几步后只返回几行最终结论，中间数千 Token 的试错轨迹随子智能体销毁而消失，不会污染主上下文。
- **渐进式披露**（Progressive Disclosure / Agent Skills）：不在初始系统提示中塞入几十份工作流手册和参考脚本，只放入每项技能（Skill）的**简短名称与一行触发说明**；仅当 Agent 判断当前任务确实需要某项技能时，才按需读取对应的 `SKILL.md` 详细指令与附属资源。

![渐进式披露（Progressive Disclosure）：通过技能文件的 YAML 元数据、正文指南与脚本按需加载上下文](images/lecture-06/p70.webp)

---

## 5. 案例剖析：Pi Agent Harness

### 小核心与四个原子工具

开源极简编程底座 **Pi**（`pi.dev`）的设计哲学是：“Pi 是一个极简的 Agent 底座。让 Pi 适应你的工作流，而不是反过来。”

Pi 默认仅启用 4 个基础工具：**`read`（读文件）、`bash`（执行命令）、`edit`（修改文件）、`write`（写文件）**，系统提示词控制在 1,000 Tokens 以内。为什么不提供专门的 `grep`、`find` 或 `git` 工具？因为它们都是 `bash` 的子集，极简工具集直接避免了工具膨胀（Tool Bloat）。

### 树形会话、日志与扩展

在主循环与上下文管理上，Pi 组合了以下机制：

1. **ReAct JSON 循环 + 树形上下文**：交互以事件日志保存并组织为分支树（Tree），开发者可随时回退到早期节点尝试另一条思路；
2. **三层上下文管理**：结合（a）从事件日志转换构建 LLM 输入、（b）通过 **Skill Files**（技能文件）实现渐进式披露、（c）窗口将满时触发 **Compaction**（压缩）。

### 刻意省略的功能与安全边界

同样值得注意的是 Pi **刻意不内建**（Deliberately Omitted）的功能：没有内建子 Agent、没有计划模式（Plan Mode）、没有待办清单工具（To-do lists）、没有后台 Bash，甚至**没有内建权限确认弹窗**（No Permission Checks）——它直接继承启动进程的系统用户权限运行。

这种克制使其轻量透明、便于通过插件定制；但也意味着在不可信输入或自动化评测场景下，开发者必须自行在外层包裹容器或操作系统沙箱（如 Docker / `sandbox-exec`）来兜底安全边界。

---

## 原课程阅读清单与导读

- [Yao et al. "ReAct: Synergizing Reasoning and Acting in Language Models." ICLR (2023).](https://arxiv.org/abs/2210.03629)
  导读：理解将思维链推理（Thought）与外部动作执行（Action / Observation）交替耦合的经典循环范式，看它如何借助真实环境反馈抑制单靠内部推理产生的事实幻觉。
- [Schluntz & Zhang. "Building Effective AI Agents." Anthropic (2024).](https://www.anthropic.com/engineering/building-effective-agents)
  导读：厘清确定性工作流（Workflows）与自主智能体（Agents）的边界，系统掌握 Chaining、Routing、Parallelization、Orchestrator-Workers 与 Evaluator-Optimizer 五大可组合模式及“从简起步”原则。
- [LangChain. "Context Engineering." LangChain Blog (2025).](https://www.langchain.com/blog/context-engineering-for-agents)
  导读：梳理长周期 Agent 上下文治理的四大核心操作——写入（Write）、筛选（Select）、压缩（Compress）与隔离（Isolate），为解决上下文膨胀与注意力分散建立系统框架。

### 延伸阅读（Additional Readings）

- [Shinn et al. "Reflexion: Language Agents with Verbal Reinforcement Learning." NeurIPS (2023).](https://arxiv.org/abs/2303.11366)
  导读：学习不更新模型权重、而是基于执行失败信号生成自然语言自我反思并写入情景记忆缓冲的“语言强化学习”机制，理解多轮试错中如何通过语义反思加速收敛。
- [Wang et al. "Executable Code Actions Elicit Better LLM Agents." ICML (2024).](https://arxiv.org/abs/2402.01030)
  导读：对比 JSON 工具调用与 CodeAct 范式，理解让 Agent 直接生成可执行 Python 代码作为统一动作空间为何能天然支持循环、分支、变量状态复用与第三方库组合。
