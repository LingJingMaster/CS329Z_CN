# CS329Z Lecture 9：Agent 系统优化

> 本讲系统梳理 Agent 优化的完整谱系：从少样本排序、STaR / DSPy 自举示范、OPRO / MIPROv2 / TextGrad / GEPA 等上下文提示优化，到 SFT、PPO、GRPO 与在线策略蒸馏等权重优化，再到 Darwin Gödel Machine、Meta-Harness 与 Autoresearch 等底座自优化，并给出提示优化与权重微调的路线选择原则。

---

## 1. 优化的前提

### 最后一公里适配与可测量指标

基础大模型越来越强，但面向具体业务依然存在**最后一公里适配**（Last-mile Adaptation）——企业应用有特定的领域文档格式、工具返回习惯、安全边界与延迟预算。复杂的业务要求很难只靠几条抽象提示规则说清，**一批代表性输入输出样本（Data）加严格的自动评分函数（Eval Metric）** 往往能更准确地定义“什么是好结果”。

### 先打好三根支柱

启动任何自动优化算法前，需确保三项基础设施就位：

1. **代表性数据**（Data）：严格划分训练集（Train）、开发验证集（Dev）与独立测试集（Test）；
2. **参数化系统**（System）：明确可供算法调整的自由度（模块指令、少样本示例槽位或底层模型权重）；
3. **可信评测指标**（Eval + Metric）：若指标存在漏洞或偏离真实业务目标，优化算法越强，系统越快朝错误方向过拟合（Reward Hacking）。

---

## 2. 示范选择与早期提示优化

### Few-shot 排序敏感性

最轻量的上下文优化是**少样本示例**（Few-shot Demonstrations）的选择与排列。Lu et al.（2022，*Fantastically Ordered Prompts and Where to Find Them*）发现，给定完全相同的 4 个少样本示例，仅调换它们在提示词中的顺序，分类准确率就能在接近随机猜测与接近上限之间剧烈波动。

在缺少带标签验证集时，Lu et al. 提出用无标注探测集（Probing Set）配合两个熵指标自动筛出较优排序：

- **高全局熵**（High Global Entropy）：整个探测集上的预测类别分布应相对均衡，避免不管输入什么都一边倒预测某一类（类别坍缩 Bias）；
- **低局部熵**（Low Local Entropy）：对探测集中的单条样本，模型预测概率分布应清晰自信，而非模棱两可。

### STaR 与 Rejection Sampling

在复杂推理与 Agent 任务中，只给最终输入输出对 $(x, y)$ 往往不够，包含**中间思维链**（Reasoning Traces）的示范效果更好，但人工编写成本高。

**STaR**（Self-Taught Reasoner, Zelikman et al., 2022）采用**拒绝采样**（Rejection Sampling）自举挖掘推理轨迹：让模型自己在训练集问题 $x$ 上生成「推理过程 $r$ + 答案 $\hat{y}$」，再用真实标签 $y$（或评测函数）校验 $\hat{y}$。答对的轨迹 $(x, r, y)$ 直接保留为高质量示范；答错的样本可给模型提示标准答案，让其反向补写合理推导（Rationalization），再用于后续微调或上下文学习。

![STaR（Self-Taught Reasoner）自举推理流程：结合拒绝采样与错误样本反向合理化（Rationalization）](images/lecture-09/p20.webp)

### DSPy Bootstrapping

**DSPy**（Khattab et al., 2023/2024）将自举思想推广到多阶段复合程序，且**无需微调权重**：

1. 用训练集样本运行未优化的多模块程序；
2. 当最终输出在全局 `metric` 上得高分时，自动记录该次运行中**每个中间模块的（输入，推理过程，输出）轨迹**，加入候选示范池；
3. 在开发集（Dev Set）上搜索不同模块的示范组合，选出总分最高的一组固化进程序。

实验表明，经指标筛选出的模型自举示范，效果常优于人工手写示范。

### OPRO

除少样本示范外，DeepMind 的 **OPRO**（Optimization by PROmpting, Yang et al., 2024）让大模型自动改写任务指令：通过元提示（Meta-Prompt）将历史尝试过的指令及训练集得分按升序展示给优化器模型，令其总结规律并提出新候选指令，评测后再回填历史继续迭代（经典高分指令 `Take a deep breath and work on this problem step-by-step` 即由此发现）。

---

## 3. MIPROv2、TextGrad 与 GEPA

### MIPROv2：三阶段联合优化

面对多模块串联或分支系统，仅靠 OPRO 看总分盲猜指令效率较低。**MIPROv2**（Multiprompt Instruction Proposal Optimizer, Opsahl-Ong et al., 2024）将自举示范、锚定指令提议与贝叶斯优化整合为三阶段：

1. **阶段一：自举多阶段示范**（Bootstrap Demonstrations）：在训练集多次运行程序，用 `metric` 筛出各模块成功轨迹，形成候选示范集（`Demo Set 1 ... N`）。
2. **阶段二：多元上下文锚定的指令提议**（Grounded Instruction Proposal）：为使提议模型（Proposal LM）写出贴合模块职责的指令，先汇集四类锚定信息（Grounding Context）：
   - **程序感知摘要**（Program-Aware）：阅读程序代码，归纳系统目标与当前子模块角色；
   - **数据感知摘要**（Data-Aware）：抽样观察训练集，归纳输入分布与噪声特征；
   - **自举成功轨迹**（Bootstrapped Traces）：展示阶段一跑通的真实样本；
   - **随机提示技巧**（Prompting Tips）：随机附带引导策略（如角色设定、强调约束或极简风格）。
   据此为每个模块生成 $N$ 条候选指令（`Instruction 1 ... N`）。
3. **阶段三：贝叶斯优化组合搜索**（Bayesian Optimization）：每个模块有 $N$ 条指令和 $M$ 组示范，全量穷举成本过高。MIPROv2 用基于 TPE（树结构帕森估计器）的**贝叶斯代理模型**维护各候选好坏的后验信念，每轮采样一组“指令 + 示范”在**小批量数据**（Minibatch）上快速评估并更新信念，每隔若干轮将头部组合放到全量验证集复核，最终输出最优配置。

![MIPROv2 三阶段联合优化框架：自举少样本示范、上下文锚定指令提议与贝叶斯组合搜索](images/lecture-09/p26.webp)

> **鸢尾花（Iris）分类示例与机制边界**：Data-Aware Grounding 能识别出花瓣长宽（`petal_length`、`petal_width`）比花萼特征更具区分度；但仅凭最终标签正确筛出的自举思维链，其内部 `rationale` 文本未必逐句严谨（可能在分类正确时写出不准确的数值对比）。若业务同时要求中间解释合规，必须将解释质量检查写入 `metric`。

### TextGrad

**TextGrad**（Yuksekgonul et al., 2024）借鉴反向传播提出**文本梯度**（Textual Gradients）：

- 多阶段程序输出最终结果后，评估模型不只返回标量分数，而是生成具体自然语言批评（如“最终报告漏掉了第三季度风险对比，因上游检索摘要过简”）；
- 框架将这段批评当作“文本梯度”沿计算图反向传播至上游模块，指导模型定向修改上游提示词。

![TextGrad 文本梯度反向传播架构与基于自然语言反馈的提示词定向优化示例](images/lecture-09/p64.webp)

### GEPA：反思变异与帕累托前沿

复杂 Agent 任务中，提示词 A 可能在样本集 1 上占优，提示词 B 在样本集 2 上占优；若每轮只留平均分最高的单一提示，擅长特定长尾难题的候选会被过早淘汰。

**GEPA**（Genetic Pareto Prompt Evolution, Agrawal et al., 2026）结合了**诊断性反思变异**（Reflective Mutation）与**帕累托前沿选择**（Pareto Frontier Selection）：

1. **基于失败轨迹的反思变异**：父代提示词在某批任务出错时，反思模型阅读完整工具调用与报错轨迹，针对性生成修复该类错误的子代提示；
2. **维护帕累托前沿**（Pareto Frontier）：保留所有在验证集 **至少某一个任务子集上取得最高分（未被其他候选全面支配）** 的提示集合；
3. **跨分支优势融合**：进化中将擅长不同边界情况的前沿提示合并，在多项基准上以少量反思迭代超越消耗海量采样的强化学习方法。

![GEPA 遗传帕累托提示演化闭环：帕累托前沿筛选、反思式提示变异与系统感知合并](images/lecture-09/p65.webp)

**PAPILLON 案例**（Siyan et al., 2025）：在这套隐私保护提示委派系统中，本地可信小模型先把含隐私的原始请求改写为脱敏通用查询发给外部大模型，再结合隐私信息合成最终回复。经 GEPA 演化后，原本两三句话的基线提示自动扩展为包含脱敏准则、结构化占位符替换与分步合成规范的详尽指令，在回答质量与隐私保护综合指标上大幅提升。

---

## 4. 权重优化：SFT、PPO 与 GRPO

### SFT 与暴露偏差

当提示优化触及模型能力上限，或希望将昂贵大模型的推理能力压缩进低延迟轻量模型时，需进入**模型权重优化**（Weight Optimization）。

第一步通常是**在 Agent 轨迹上做监督微调**（SFT on Agent Rollouts）：用强教师模型（Teacher LLM）在真实或合成环境中跑 ReAct、CodeAct 等轨迹，经验证器滤出成功样本（如 **FireAct**、**OpenThoughts-Agent**），再让学生模型（Student LLM）用交叉熵损失模仿学习。

但纯 SFT 存在**暴露偏差**（Exposure Bias / Off-policy Distribution Shift）：教师轨迹都是顺利的正确路径；学生模型上线自跑时一旦走错一步、进入教师轨迹从未覆盖的错误状态，便难以自救。要学会在自身真实错误分布中纠错，需引入**在线强化学习**（On-Policy RL）：让学生策略 $\pi_\theta$ 自己采样轨迹（Rollouts），依回报更新权重。

### PPO 的四个角色与裁剪目标

标准 **PPO**（Proximal Policy Optimization）训练通常在显存中维护四个模型角色：

1. **策略模型**（Policy / Actor, $\pi_\theta$，训练）：正在优化的 Agent 模型；
2. **参考模型**（Reference, $\pi_{\text{ref}}$，冻结）：SFT 初始副本，用于计算 KL 散度惩罚 $\text{KL}(\pi_\theta \parallel \pi_{\text{ref}})$，防止策略偏离过远导致语言退化；
3. **奖励模型**（Reward Model, $R_\phi$，冻结；或在 RLVR 中由代码/单元测试替代）：给完整轨迹打标量奖励；
4. **价值模型**（Critic / Value, $V_\psi$，训练）：与策略同量级的网络，预测每步期望累计回报，配合 GAE 计算**优势函数** $A_t$。

为防止单步更新过猛引起训练崩溃，PPO 定义新旧策略概率比 $r_t(\theta) = \frac{\pi_\theta(a_t \mid s_t)}{\pi_{\text{old}}(a_t \mid s_t)}$，通过**裁剪替代目标**限制更新幅度：

$$\mathcal{L}^{\text{CLIP}}(\theta) = \hat{\mathbb{E}}_t \left[ \min \left( r_t(\theta) \hat{A}_t,\ \text{clip}(r_t(\theta), 1 - \epsilon, 1 + \epsilon) \hat{A}_t \right) \right]$$

当 $\hat{A}_t > 0$（好动作）且 $r_t(\theta) > 1 + \epsilon$（如 $1.2$）时，目标函数被截平，阻止继续过度推高概率；当 $\hat{A}_t < 0$（坏动作）且 $r_t(\theta) < 1 - \epsilon$（如 $0.8$）时，停止继续过度压低概率。

![PPO 训练架构与计算流：策略模型、参考模型、奖励模型、价值模型及逐 Token GAE 优势估计](images/lecture-09/p84.webp)

### GRPO：组内相对奖励

PPO 需要额外训练并常驻一个与策略同等规模的 Critic 模型，占用近半显存与算力，且长链推理下逐 Token 价值函数很难训准。DeepSeek 提出的 **GRPO**（Group Relative Policy Optimization, Shao et al., 2024）直接去掉 Critic：

1. 对同一输入 $q$，用旧策略 $\pi_{\text{old}}$ 并行采样**一组 $G$ 条候选输出** $\{o_1, o_2, \dots, o_G\}$；
2. 用奖励模型或可验证评分器计算各条标量奖励 $\{R_1, R_2, \dots, R_G\}$；
3. 以**组内均值与标准差**归一化作为优势估计：

   $$\hat{A}_{i, t} = \frac{R_i - \text{mean}(R_1, \dots, R_G)}{\text{std}(R_1, \dots, R_G)}$$

得分高于组均值的轨迹 $\hat{A}_i > 0$ 获得正向强化，低于组均值的轨迹 $\hat{A}_i < 0$ 受到抑制。模型数量从 4 个减至 3 个（若采用 RLVR 代码验证，只需 Policy 与 Reference 2 个模型），目标函数为：

$$\mathcal{J}_{\text{GRPO}}(\theta) = \mathbb{E}_{q, \{o_i\}_{i=1}^G \sim \pi_{\text{old}}} \left[ \frac{1}{G} \sum_{i=1}^G \frac{1}{|o_i|} \sum_{t=1}^{|o_i|} \left\{ \min\left( r_{i,t}(\theta)\hat{A}_{i,t},\ \text{clip}(r_{i,t}(\theta), 1-\epsilon, 1+\epsilon)\hat{A}_{i,t} \right) - \beta \mathbb{D}_{\text{KL}}(\pi_\theta \parallel \pi_{\text{ref}}) \right\} \right]$$

> **实现边界**：若某题过易（$G$ 条全满分 $1$）或过难（全 $0$ 分），组内标准差 $\text{std}(R) = 0$，所有优势均为 $0$、无有效梯度。工程实现中除法需加平滑项 $\epsilon_{\text{std}}$ 防除零，并在数据筛选中剔除全对或全错的无区分度样本。

![GRPO 架构与目标函数逐项拆解：组内相对优势、策略概率比裁剪与参考模型 KL 惩罚](images/lecture-09/p93.webp)

---

## 5. 在线策略蒸馏（On-Policy Distillation）

**在线策略蒸馏**（Agarwal et al., 2024）结合了 RL 的在线状态覆盖与 SFT 的逐 Token 稠密指导：

1. **学生自主采样**（On-Policy Rollouts）：学生模型 $\pi_\theta$ 自己在环境中生成序列 $y \sim \pi_\theta(\cdot \mid x)$，覆盖真实会遇到的状态分布；
2. **教师逐 Token 反馈**（Dense Teacher Feedback）：将学生生成的前缀交给强教师模型 $\pi_{\text{teacher}}$，计算教师在每个位置 $t$ 的词表概率分布，通过最小化学生与教师间的反向或前向 KL 散度更新学生权重。

![SFT、强化学习（RL）与在线策略蒸馏（On-Policy Distillation）在轨迹采样与监督信号粒度上的直观对比](images/lecture-09/p98.webp)

三种权重优化范式的对比如下：

| 训练范式 | 轨迹采样者 | 监督信号粒度 | 核心优势 | 主要局限 |
| :--- | :--- | :--- | :--- | :--- |
| **监督微调（SFT）** | 教师或专家（Off-policy） | 教师轨迹上的稠密 Token 级交叉熵 | 训练简单稳定，快速习得基础格式 | 存在暴露偏差，走偏后难以自救 |
| **强化学习（PPO / GRPO）** | 学生自身（On-policy） | 轨迹末尾的**稀疏标量奖励**（每条仅 1 个数） | 在自身状态分布上探索，可超越教师上限 | 信用分配难，采样开销大 |
| **在线策略蒸馏** | 学生自身（On-policy） | 教师在学生轨迹每步给出的**稠密 Token 分布** | 兼顾自身状态覆盖与逐 Token 密集指导，样本效率高 | 需在线访问教师 logits，上限受教师制约 |

---

## 6. Harness 与程序自优化

### Darwin Gödel Machine（DGM）

**达尔文哥德尔机**（Zhang et al., 2025）探索能自我改写源码的开放式进化 Agent：

1. 系统本身是具备读写自身源码权限的编码 Agent；
2. 每轮提出改进工具或控制流的代码补丁，并在 SWE-bench 等基准上实测验证；
3. 区别于只在最新版上贪心续改，DGM 维护**进化种群档案库**（Archive of Agents），按候选得分与已繁衍后代数量（鼓励探索低探索分支）概率抽样父代变异，避免单次退化锁死全局路径。

![Darwin Gödel Machine（DGM）种群进化档案树及 SWE-bench 验证集迭代进展曲线](images/lecture-09/p108.webp)

### Meta-Harness

**Meta-Harness**（Lee et al., 2026）引入外层元智能体（Meta-Agent），读取文件系统中的全部历史 Harness 变体代码、评测日志与失败轨迹，对比定位上下文管理或工具反馈短板，自动编写并验证新一代 Harness。

### Autoresearch 风格循环

日常研发中可将其落地为受控的**自动化研究循环**（如 Karpathy 的 `autoresearch` 范式）：给定受限代码仓库（如仅允许修改训练脚本或检索模块）、固定单卡时间预算（如每次 5 分钟）与不可篡改的验证集指标。Agent 循环执行：**阅读历史实验记录 $\to$ 提出假设并改代码 $\to$ 运行实验测指标 $\to$ 提升则 `git commit` 保留，退化则 `git reset` 回退 $\to$ 下一轮**。

![Autoresearch 自动化代码实验循环：基于固定评测指标决定 git commit 保留或 git reset 回退](images/lecture-09/p113.webp)

> **安全与评测边界**：运行任何自修改或 Autoresearch 循环时，**评测脚本、验证集数据与计分环境必须放在只读隔离区**，严禁被测 Agent 修改评测代码或读取测试集答案。

---

## 7. 优化路线选择

### BetterTogether

Soylu et al.（2024）在 **BetterTogether** 中证明，提示优化与权重微调并非互斥：**交替执行「提示优化 $\to$ 权重微调 $\to$ 再次提示优化」常优于任一单一手段**。权重更新后模型行为改变，旧权重下的最优提示未必仍最适配新权重，二次提示优化可进一步释放新权重能力。

### 先提示、后权重的工程决策

工程实践建议遵循**先优化上下文与提示词，遇到瓶颈再优化权重**的路径：

- **优先提示/上下文优化**（MIPROv2、GEPA）：
  - 仅拥有商业闭源模型的黑盒 API，无法改动权重；
  - 业务处于早期探索期，需求、工具 Schema 与评价标准每周都在变；
  - 仅有几十到几百条标注样本，希望在几分钟到几小时内以极低成本验证收益。
- **投入权重优化**（SFT、GRPO 或在线蒸馏）：
  - 提示词优化已遇明显瓶颈，仍无法稳定掌握复杂领域工具逻辑或多步推理；
  - 需要把“长提示 + 昂贵大模型”的方案蒸馏进轻量开源小模型，以降低高并发延迟与 Token 成本；
  - 已积累数千条以上经验证的高质量轨迹，或具备可大规模自动采样的可验证强化学习环境（RLVR）。

---

## 原课程阅读清单与导读

- [Agrawal et al. "GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning." ICLR (2026).](https://arxiv.org/abs/2507.19457)
  导读：掌握将诊断性自然语言反思变异与帕累托前沿进化选择结合的 GEPA 算法，理解为何在样本受限场景下直接对轨迹做反思式提示演化能以更低采样成本超越强化学习微调。
- [Opsahl-Ong et al. "Optimizing Instructions and Demonstrations for Multi-Stage Language Model Programs." EMNLP (2024).](https://arxiv.org/abs/2406.11695)
  导读：深入理解 DSPy 核心优化器 MIPROv2 的联合搜索机制——如何利用贝叶斯优化在多阶段复合程序中协同优化系统指令（Instructions）与自举少样本示范（Demonstrations）。
- [Shao et al. "DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models." arXiv (2024).](https://arxiv.org/abs/2402.03300)
  导读：重点精读群体相对策略优化（GRPO）算法，理解它如何以组内多次采样的相对奖励均值替代独立的 Critic 价值网络，大幅降低可验证任务（RLVR）强化学习训练的显存与算力门槛。
