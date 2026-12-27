# CS329Z Lecture 16：专题研讨与复合 Agent 架构复盘

> 课程大纲中本课时为客座专题研讨（Guest Lecture）。为串联全课程三大工程支柱（数据、系统、评测），本讲提炼了一套面向课程项目与生产落地的复合 Agent 架构选型矩阵与端到端故障诊断树。

---

## 1. 五层递进架构选型矩阵

面对真实业务或研究问题，避免一开始就堆叠多智能体群聊或盲目微调模型权重。工程上建议按以下五个层级从简到繁逐级演进：

| 决策阶段 | 核心工程问题 | 默认首选方案（Keep It Simple） | 何时升级至更复杂方案（Upgrade Trigger） |
| :--- | :--- | :--- | :--- |
| **1. 控制流选型** | 谁决定下一步？（Workflow vs. Agent） | 步骤固定、分类明确的任务，优先使用 **Prompt Chaining / Routing / Parallelization** 等确定性工作流 | 任务须依环境反馈做多轮未知探索（排查未知代码故障、多跳动态检索）时，再引入 **ReAct / CodeAct** 循环 |
| **2. 知识与工具接入** | 如何补充外部信息与行动能力？ | 优先使用 **BM25 + 稠密向量混合检索（RRF）**；工具集保持极简正交（遵循 MCP 等标准协议） | 单次检索召回不足时，升级为带跳数上限的 **Agentic RAG** 或引入 **ColBERT / Cross-Encoder 重排** |
| **3. 上下文与记忆治理** | 如何管理长周期与跨会话状态？ | 维护不可变 **Event Log**，配合低成本 **Observation Masking** 截断旧巨型输出，保持前缀稳定以复用 KV Cache | 逼近窗口预算时触发结构化 **Compaction**；需跨会话延续偏好或技能时引入 **Mem0 / MemGPT / Skill Files** |
| **4. 单智能体 vs. 多智能体** | 是否拆分多个角色？ | 先充分打磨**强单 Agent 基线**（Strong Single-Agent Baseline） | 仅当子任务天然可解耦并行、或需严格上下文隔离（Sub-agents）且实测收益大于协调成本时，再引入 **Orchestrator-Workers + Task Ledger + Worktree 隔离** |
| **5. 系统优化路径** | 如何提升最后一公里准确率与性价比？ | 先冻结评测指标，使用 **DSPy Bootstrapping / MIPROv2 / GEPA** 优化少样本示范与提示词 | 提示优化触及瓶颈，或需将大模型能力蒸馏至低延迟小模型时，再开展轨迹 **SFT / GRPO / 在线策略蒸馏** |

---

## 2. 端到端系统故障诊断树

当 Agent 在评测集或线上运行失败时，按以下五步由外向内排查根因：

1. **检查评测器与环境**（Is the Eval Broken?）：打开完整 Transcript，先排除测试环境未重置、外部依赖抖动，或 Verifier 断言过于死板（False Negative）误杀合理方案。
2. **检查感知与检索层**（Did it Find the Right Context?）：若答案错误，先核对正确文档或邮件是否出现在 `search` 返回结果中（排查检索端 Recall Ceiling），还是已经召回却因上下文过长被忽略（排查阅读端 Lost in the Middle）。
3. **检查工具契约与执行层**（Did the Tool Call Succeed?）：检查是否存在 JSON 截断、参数类型不匹配，或工具返回不透明错误码导致模型在同一失败命令上死循环重试。
4. **检查长程状态与记忆层**（Did Context Drift or Conflict Occur?）：在 10 轮以上的长任务中，检查 Compaction 摘要是否丢掉了初期用户硬约束，或跨会话记忆是否同时召回了相互矛盾的新旧事实。
5. **检查安全与人机边界**（Did it Violate Policy or Act Without Clarifying?）：检查 Agent 是否在需求模糊时盲目猜测而非调用 `ask_user`，或是否被外部文档中的间接提示注入劫持了执行方向。

---

## 原课程阅读清单与导读

> 说明：CS329Z 官方课程表中未提供独立幻灯片的两场客座专题课分别为 Week 8 *Fireside Chat with Andrew Ng*（无指定阅读材料）与 Week 9 *Guest Lecture: SWE-bench*（Carlos Jimenez & Alexander Wettig），以下收录该客座专题对应的原课程阅读材料。

- [Jimenez et al. "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?" ICLR (2024).](https://arxiv.org/abs/2310.06770)
  导读：理解 SWE-bench 如何从真实开源 Python 仓库的 GitHub Issue 与 PR 中构建端到端执行评测基准，通过 `FAIL_TO_PASS` 与 `PASS_TO_PASS` 单元测试严格检验复合编码 Agent 的真实问题解决能力。
