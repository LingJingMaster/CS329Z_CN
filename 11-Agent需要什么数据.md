# CS329Z Lecture 11：Agent 需要什么数据

> 本讲拆解 Agent 系统的三类核心数据形态（Traces、Demonstrations、Feedback），阐明优化集与评测集的防泄漏切分原则，介绍 AI 工程数据飞轮、受控合成数据生成以及人机交互隐式信号的采集与合规边界。

---

## 1. 数据的三种形态

### Traces（运行轨迹）

Agent 系统中最原始的数据形态是**运行轨迹**（Traces / Trajectories / Rollouts）。一条完整的 Trace 结构化记录了一次任务运行（Trial）的事实全貌，通常包含：

1. **初始上下文与配置快照**：用户请求、系统提示版本、模型名称与采样参数（如 Temperature）、启用工具的 Schema 版本及环境初始状态标识；
2. **时间步事件序列**（Event Sequence）：每步的内部推理（Thought）、结构化工具调用（Tool Call）、执行耗时与返回结果（Observation / Error），以及期间发生的上下文压缩（Compaction）或用户插话；
3. **终止状态与资源账单**：终止原因（正常完成、超轮数、超预算、连续格式错误或用户取消）、最终产物（Artifacts）及各步 Token 消耗与延迟明细。

> **工程认知**：Trace 首先是客观的诊断与审计证据（Diagnostic Evidence），回答“系统实际做了什么”。哪怕一条 Trace 碰巧答对，中间步骤也可能充满冗余试探或格式错误，因此**原始成功轨迹不自动等于高质量示范**；反过来，失败轨迹恰恰是定位短板、构造纠错训练样本的重要素材。

### Demonstrations（行为示范）

第二种形态是**行为示范**（Demonstrations），表达“期望 Agent 在给定状态下采取的规范行为”，可分为两类：

- **阶段级示范**：如 DSPy 模块中经评测指标筛出的少样本示例（给定邮件正文 $\to$ 输出标准推理链与结构化日程字段）；
- **完整轨迹示范**（Expert Trajectories）：展示如何分解问题、选工具、按报错调整查询并最终求解的端到端多步序列。

示范数据主要有三条来源：（1）领域人类专家编写或操作（成本高但最贴近真实意图）；（2）强教师模型生成并经客观验证器过滤（即拒绝采样自举 Rejection Sampling）；（3）对线上真实轨迹清洗、剪去无效重试步骤并修正沉淀而来。使用前均需记录生成来源与过滤条件。

### Feedback（评价反馈）

第三种形态是**评价反馈**（Feedback），对整条轨迹或具体步骤的好坏给出价值判断。按粒度从粗到细分为四个层次：

| 反馈类型 | 数据形式 | 信息量与定位能力 | 典型应用场景 |
| :--- | :--- | :--- | :--- |
| **1. 二元成败信号**<br>（Binary Outcome） | 最终通过 / 失败（$0 / 1$，如单元测试是否通过） | 最客观可靠，但属于**稀疏末端信号**，难以指出长轨迹中哪一步出错 | RLVR、端到端基准评测 |
| **2. 标量评分与多维量表**<br>（Scalar / Rubric Scores） | 按多维度打分（事实性、合规性、简洁度等） | 能区分格式错误、事实错误或违反安全策略 | LLM-as-Judge 评估、MIPROv2 优化 |
| **3. 成对偏好比较**<br>（Pairwise Preference） | 同一任务下两条轨迹 $(y_{\text{win}}, y_{\text{lose}})$ 的优劣排序 | 比绝对打分更容易达成标注一致 | RLHF / DPO 对齐、A/B 策略对比 |
| **4. 自然语言批评与过程纠偏**<br>（Step-level Critique） | 指出具体步骤问题（如“第 3 步调用 `read_doc` 时选了已作废的旧文档 ID”） | **信息密度最高**，直接完成局部信用分配（Credit Assignment） | Reflexion、TextGrad、GEPA 反思演化 |

---

## 2. 数据用途与迭代飞轮

### Optimization Data 与 Evaluation Data 的严格隔离

收集数据后，首要工程原则是：**用于优化系统的数据（Optimization Data）与用于最终评测的数据（Evaluation Data）必须严格物理隔离**：

- **优化数据**（Train / Dev）：供提示优化器（MIPROv2、GEPA）选示范、供工程师分析错因改提示词，或用于微调模型权重；
- **评测数据**（Held-out Test）：客观检验系统在**从未见过的任务**上的泛化能力。

Agent 场景切分数据时极易发生隐蔽的**关联泄漏**（Correlated Leakage）：若把按时间收集的轨迹直接随机 8:2 切分，同一用户同一会话的前两轮可能落入训练集、后一轮落入测试集；或者同一代码仓库、同一合成模板的变体同时出现在两边。因此必须按**独立任务族（Task Family）、独立会话（Session）、独立环境实例或时间窗口整组切分**（Group Split）。

### 数据飞轮（Data Flywheel）

生产级 Agent 不是靠上线前一次性攒够数据建成的，而是依托持续运转的 **AI 工程数据飞轮**（Shankar, 2024）迭代演进，包含五个环节：

1. **上线运行与全量采集**（Deploy & Log）：记录每次线上运行的完整 Trace、环境版本与用户后续动作；
2. **自动监控与失败采样**（Monitor & Sample Failures）：用确定性规则（工具报错、超长循环、用户拒绝审批）与轻量评估器从日常日志中筛出高价值异常轨迹；
3. **错误归因与数据转化**（Critique & Curate）：分析根因后将高频故障转化为两类资产——一份写入**回归评估集**防复发，一份修正为**示范或反例反馈**送入优化训练集；
4. **系统迭代优化**（Optimize System / Prompts / Weights）：更新提示词、工具描述、检索索引或微调权重；
5. **独立门禁验收**（Gate on Held-out Evals）：在留出评测集确认已解决目标问题且无存量退化后发布上线。

> **飞轮防偏原则**：需警惕**评估器偏差自我强化**（Validator Bias Amplification）。若自动筛选“好轨迹”的裁判模型偏爱冗长回答，几轮迭代后系统就会被推向过度啰嗦。飞轮必须定期引入人工抽检校准。

### 受控合成数据生成（Synthetic Data Generation）

冷启动或覆盖罕见长尾边界（提示注入、极端格式错误、复杂多跳推理）时，**合成数据**（Tan et al., 2024）是主要补充手段。为避免生成同质化低质样本，需遵循三步闭环：**种子多样性注入（Seed & Persona Diversity）$\to$ 受控执行（Grounded Execution）$\to$ 严格验证去重（Verification & Deduplication）**：

- 不让模型凭空编造“问题 + 答案”，而是基于真实文档库或数据库表，**从具体段落反向合成单跳或多跳问题**（天然自带标准答案与正确引用 ID）；
- 注入多样用户画像（急躁高管、表述模糊的新员工、试图越权的攻击者）及环境扰动（工具偶发超时、搜索返回近似干扰项）；
- 用确定性代码或独立验证器检验轨迹是否跑通，并对问题文本与操作序列做语义去重。

### 人机交互隐式数据（Human-Agent Interaction）

人机协作过程本身蕴含比显式“点赞/点踩”更丰富的隐式信号：

- **澄清追问**（Clarifications）：用户连续追问两遍解释意图，暴露出 Agent 缺少主动识别歧义并调用 `ask_user` 的能力；
- **审批拒绝与中途打断**（Rejections & Steering）：用户在确认模式下拒绝 `run_terminal` 命令或中途纠正方向，直接标出安全与理解偏差边界；
- **采纳后的手动编辑**（Post-generation Edits）：Agent 生成邮件草稿或代码补丁后，用户在发送/提交前手改了几行——对比原始产出与最终版本的 **Diff**，即零额外标注成本的精准监督示范。

采集和利用人机交互数据时，必须在架构层落实敏感信息脱敏（PII Redaction）并支持用户删除权，确保飞轮安全合规。

---

## 原课程阅读清单与导读

- [Shankar. "Data Flywheels for LLM Applications." (2024).](https://www.sh-reya.com/blog/ai-engineering-flywheel/)
  导读：理解生产级 AI 应用如何围绕真实线上轨迹搭建“采集—错误分析—评测集沉淀—系统优化—门禁发布”的数据飞轮，以及如何防范评估器偏差在迭代中被自我放大。

### 延伸阅读（Additional Readings）

- [Tan et al. "Large Language Models for Data Annotation and Synthesis: A Survey." EMNLP (2024).](https://aclanthology.org/2024.emnlp-main.54/)
  导读：全面梳理利用大模型开展数据标注、合成与质量过滤的技术谱系，掌握种子多样性注入、执行验证闭环与去重策略以规避合成数据同质化与模型坍塌。
