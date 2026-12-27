# CS329Z Lecture 18：主动式 Agent

> 本讲对比被动响应与主动介入两类 Agent 的系统差异，介绍通用用户模型（GUM）、下一步动作预测（Next Action Prediction）与开源常驻助手 OpenClaw，并从隐私透明度、混合主动权（Mixed Initiative）期望效用模型及四级介入阶梯探讨主动式系统的工程边界。

---

## 1. 从 Reactive 到 Proactive

### Reactive 与 Proactive 的系统对比

![被动响应式与主动式智能体对比（Lu et al., 2024）：前者等待用户显式指令，后者持续观测环境事件并主动提出日程协助](images/lecture-18/p07.webp)

被动响应式与主动式 Agent 在触发机制、意图分担与评测指标上截然不同：

| 维度 | 被动响应式智能体（Reactive Agents） | 主动式智能体（Proactive Agents） |
| :--- | :--- | :--- |
| **触发起点** | 仅由用户**显式指令**（Explicit User Prompt）触发 | 由**环境事件、时间周期、状态变化或观测到的用户行为流**自主触发 |
| **意图发现责任** | 完全落在**用户**身上（须自行发现问题并组织清晰提示词） | 由 **Agent 与用户分担**（持续感知上下文，识别潜在需求、冲突或可自动化重复劳动） |
| **主要失败模式** | 答非所问、工具调用失败、执行超时 | **误触发打扰**（False-positive Interruption）、擅自行动引发副作用、过度窥探造成隐私不安 |
| **核心评测指标** | 给定指令的任务通过率、成本与延迟 | 建议采纳率、节省的操作步数、**打扰率（Interruption Rate）与撤销成本** |

仅靠 Reactive 在许多场景下并不够用，因为用户在专注工作时面临三重障碍：（1）意识不到某件繁琐事务可交给 Agent；（2）把复杂上下文敲成提示词的**提示规范开销**（Prompting Overhead）高于自己顺手做完；（3）对尚未察觉的日程冲突、后台告警或临近截止日，用户自然不会主动提问。

### 通用用户模型（General User Models, GUM）

要恰到好处地主动帮忙，Agent 须先理解用户正在推进的项目、常用工具、合作者及待办事项。斯坦福提出的 **GUM**（Shaikh et al., 2025, *Creating General User Models from Computer Use*）展示了从日常多模态计算机使用中自动构建结构化用户表征的方法：

1. **多源交互观测**（Multimodal Computer Use Observation）：在本地受控环境下观测操作系统交互（屏幕截图变化、活跃窗口切换、文档编辑与网页浏览轨迹）；
2. **结构化命题归纳与置信度更新**（Propositional User State）：不直接把数万张截图塞进向量库，而是用视觉—语言模型从交互流持续提炼并更新结构化命题（如“用户正在准备 CS329Z 期中项目报告，重点关注 RAG 评估指标”“用户习惯用 `uv` 而非 `pip` 管理 Python 环境”），同时维护置信度、证据来源与时效衰减；
3. **跨应用泛化复用**：下游应用或 Agent 启动时可直接查询 GUM 获取个性化上下文，无需用户从零交代背景，既能补全模糊指代，也能发现跨应用工作流衔接机会。

![通用用户模型（GUM）三层架构：从多模态计算机交互观测中提炼带置信度的结构化命题，并驱动下游主动建议](images/lecture-18/p24.webp)

### 下一步动作预测（Next Action Prediction）

理解用户状态后，下一个计算问题是**下一步动作预测**（Shaikh et al., 2026, *Learning Next Action Predictors from Human-Computer Interaction*）：给定交互历史序列 $(s_1, a_1, s_2, a_2, \dots, s_t)$，预测用户接下来最可能执行的操作 $a_{t+1}$ 或高层意图。

![LongNAP 长上下文下一步动作预测架构：结合跨应用历史交互轨迹进行意图推理，并对未来候选动作打分排序](images/lecture-18/p35.webp)

工程上必须明确区分预测与执行：**准确预测用户下一步想做什么，绝不等于 Agent 应当立刻替用户执行**。

- 预测出用户正把邮件里的 10 个日期逐个复制到表格时，后台生成后 8 行预览供一键确认（Autocomplete / Draft），体验很好；
- 预测出用户看完邮件准备点“发送辞职信”或“合并生产分支”时，绝不能不经确认直接代点。预测模型提供的是**意图先验**（Intent Prior），决定具体介入方式的是上层**主动决策策略**（Initiative Policy）。

### 开源常驻个人 Agent：OpenClaw

**OpenClaw**（Steinberger, 2025）展示了用简洁组件构建 7×24 小时常驻主动助手的工程架构（第 05 讲曾简述）：

1. **单一常驻网关进程**（Long-lived Gateway）：后台常驻服务统一接管消息通道（Telegram、Slack、邮件通知与本地目录监听），不再是临时网页会话；
2. **定时心跳轮询与静默默契**（Scheduled Heartbeat Turns）：每隔固定周期（如 30 分钟）触发一次隐式心跳轮次，唤醒 Agent 检查时间、新消息、日历待办与监控列表。若无值得打扰的事项，Agent 输出特殊标记 `NO_REPLY`，网关直接静默丢弃；仅在发现紧急冲突或到期提醒时推送通知；
3. **文件化身份与夜间整理**（File-based Identity & Sleep-time Consolidation）：通过 `AGENTS.md`、`SOUL.md`、`USER.md`、`MEMORY.md` 维护长期状态，并在每日凌晨（如 3 AM）后台将当天交互提炼归档。

![OpenClaw 按需唤醒常驻架构：集成网关调度、定时心跳与自动化任务、Skills/MCP 工具链及本地 Markdown 记忆模板](images/lecture-18/p18.webp)

---

## 2. 隐私、信任与 Mixed Initiative

### 隐私边界与透明度（Privacy & Trust）

观测的屏幕与个人数据越全面，隐私与信任边界就越敏感：

- **持续观测的最小化与本地化**：屏幕截图、键鼠记录与私人通信含大量高度敏感信息（密码框、私聊、银行账单）。类似 GUM 的系统应支持**应用级黑名单**（排除密码管理器、金融与医疗页面）、优先在本地端侧模型提炼抽象命题后立即销毁原始截图，严禁将未脱敏监测流上传至不可信云端。
- **可审计与可修正的透明度**（Inspectability & Correctability）：用户须能随时查看“Agent 对自己形成了哪些推断与记忆”，并一键删除或纠正错误画像（例如划掉对某次临时搜索商品的误判兴趣），这是建立长期信任的前提。

![主动式智能体的隐私透明与可审计设计（GUM Observe–Audit–Connect）：允许用户查看、审核并修正系统推断出的用户画像](images/lecture-18/p52.webp)

### 混合主动权：Initiate vs. Wait

主动式 Agent 的核心决策问题是**混合主动权**（Mixed Initiative，Horvitz, 1999 人机交互理论在 LLM 时代的延续）——每个时刻在「主动行动（Initiate）」「提供建议或草稿（Suggest / Ask）」与「安静等待（Wait）」之间权衡。

可用**期望效用模型**形式化这一抉择。设系统估计用户当前确实需要帮助的概率为 $P(\text{Need})$，猜对带来的净收益为 $U_{\text{help}} > 0$，误触发的打扰与撤销代价为 $C_{\text{interrupt}} > 0$，仅当期望收益大于期望打扰代价时才应发起主动介入：

$$P(\text{Need}) \cdot U_{\text{help}} > \bigl(1 - P(\text{Need})\bigr) \cdot C_{\text{interrupt}}$$

![混合主动系统决策理论（Horvitz, 1999）：行动与静默的期望效用决策矩阵及最优主动介入概率阈值曲线](images/lecture-18/p12.webp)

更关键的是，通过**渐进式介入阶梯**（Graduated Spectrum of Initiative）可大幅压低误判代价 $C_{\text{interrupt}}$：

| 介入等级 | 触发条件（置信度 $P$ 与操作可逆性） | Agent 具体行为 | 误判撤销成本 |
| :--- | :--- | :--- | :--- |
| **Level 0：完全静默**<br>（Wait / `NO_REPLY`） | 置信度低，或用户正处于高频专注输入 / 会议免打扰状态 | 后台静默记录，不发通知或动作 | 零打扰 |
| **Level 1：无侵入就地准备**<br>（Silent Staging / Draft） | 置信度中等，发现待处理邮件或待办 | 不弹窗打扰，在后台查好资料并生成回复草稿或待办卡片，等用户主动打开时直接呈现 | 极低（忽略即可） |
| **Level 2：轻量主动建议**<br>（Proactive Suggestion） | 置信度高，或检测到临近的日程冲突 / 截止日 | 发送简明通知卡片并附预备方案，提供「一键确认执行」与「忽略」按钮 | 中等（占用数秒注意力） |
| **Level 3：自主执行并留痕**<br>（Autonomous Action + Log） | 置信度极高、**操作完全可逆**且用户已预先授权该类规则 | 自动归档、打标签或启动本地构建，在活动日志留存一键回滚记录 | 仅限预授权低风险可逆操作 |

评测主动式 Agent 时，不能只拿正样本测试“有没有主动提醒”。合格基准必须包含大量**应当保持安静的日常流水样本**，同时衡量**精确率**（Precision，发出的提醒中有多少被真正采纳）、**召回率**（Recall，关键事件捕获比例），以及用户拒绝建议后的静默退避能力（避免刚被拒绝几分钟后换个花样再次打扰）。

![主动式观察者智能体的介入判定四象限与用户反馈信号：区分正确检测（Correct Detection）与误触发打扰（False Detection）](images/lecture-18/p48.webp)

---

## 原课程阅读清单与导读

- [Shaikh et al. "Creating General User Models from Computer Use." UIST (2025).](https://arxiv.org/abs/2505.10831)
  导读：学习通用用户模型（GUM）如何从日常多模态计算机交互流中自动提炼带置信度的结构化用户命题，并跨应用为下游主动式 Agent 提供可审计、可修正的个性化上下文。

### 延伸阅读（Additional Readings）

- [Shaikh et al. "Learning Next Action Predictors from Human-Computer Interaction." arXiv (2026).](https://arxiv.org/abs/2603.05923)
  导读：理解基于人机交互历史序列建模“下一步动作预测（Next Action Prediction）”的方法，区分意图先验预测与上层主动介入决策边界，思考如何借此支撑低打扰的主动辅助。
- [Steinberger. "OpenClaw: Open-source proactive AI agent." (2025).](https://github.com/openclaw/openclaw)
  导读：结合开源项目架构，拆解常驻网关、定时心跳轮询（无事返回 `NO_REPLY` 静默）、本地 Markdown 身份记忆文件与夜间后台整理如何拼装出轻量级 7×24 小时主动个人助手。
