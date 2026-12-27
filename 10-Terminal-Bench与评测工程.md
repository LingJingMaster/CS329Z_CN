# CS329Z Lecture 10：Terminal-Bench 与评测工程

> 本讲以 Terminal-Bench 与 Harbor 为核心，阐释 Agent 时代“规格即评测”的范式反转，解析命令行终端作为通用评测环境的优势，系统介绍评测术语、标准任务目录、指令与验证器对齐、跨信任域隔离、六层任务质量审查以及基准语义化版本控制（Major / Minor / Patch）。

---

## 1. 从软件工程历史到评测范式

### 抽象层级的上移

20 世纪 50 年代初，掌握机器码与汇编的程序员被 FORTRAN 之父 John Backus 称为“守护神秘技艺的祭司阶层”。高级编译器大幅提升了生产力，1954 年 IBM 的 FORTRAN 初步报告甚至乐观地宣称它“几乎能彻底消除编码和调试工作”。

历史证明调试并未消失——抽象层级每提高一层，人类的工作重心只是从纠结底层语法，上移到**定义更高层逻辑与验证程序行为是否正确**。

### Deductive 与 Inductive 范式反转

传统软件工程与 AI Agent 工程的底层范式发生了反转：

| 维度 | 传统软件开发（Traditional Software） | 智能体时代开发（Agentic World） |
| :--- | :--- | :--- |
| **推理范式** | **演绎式**（Deductive）：$\text{规则（代码）} + \text{输入} \to \text{输出}$ | **归纳式**（Inductive / Empirical）：$\text{输入} + \text{输出验证标准} \to \text{习得策略与软件}$ |
| **系统行为** | 确定性（Deterministic） | 随机性（Stochastic） |
| **生产方式** | 人类逐行编写（Handcrafted） | 由模型与 Agent 从数据及评测反馈中习得或生成（Learned） |
| **唯一事实来源** | **源代码**（Code） | **评测套件**（Evals） |

### 规格说明与评测合二为一

![传统演绎式软件工程生命周期与智能体时代归纳式（目标—评测—实验—优化）开发生命周期的范式对比](images/lecture-10/p22.webp)

在 Agent 时代：

1. **模型**（Models）从海量数据与奖励信号中训练而来；
2. **智能体**（Agents）围绕评测指标（Evaluation）迭代构建；
3. **最终软件与产物**（Software & Artifacts）由智能体自主生成。

若无法用清晰、可自动验证的评测（Eval）定义“什么算做对”，就既无法训练模型，也无法改进 Agent，更不敢将产出部署上线。**编写规格说明（Specification）与编写验证器（Evaluation）正在合二为一**。

---

## 2. 为什么终端是理想的通用环境

### 通用接口与环境统一

静态选择题测不出多步工具操作与错误恢复能力；针对单一 GUI 编写脆弱的 DOM 点击脚本又难以跨领域通用。**命令行终端**（Bash / Terminal）是覆盖绝大多数计算任务的通用接口：

- 编程、系统管理、数据处理、云计算调度（如 `aws ec2 run-instances ...`）、编译构建与科学计算等任务，都可通过终端命令与文件系统完成；
- 终端天然统一了训练采样环境（Rollout Environment）与测试环境，贴近真实生产，又易于装进轻量级 Docker 容器大规模并发执行。

### Terminal-Bench 规模与社区

**Terminal-Bench** 自 2025 年 1 月提交首行代码（恰逢同年 2 月 Claude Code 发布）以来，已发展为涵盖 64+ 模型卡片、171 位任务贡献者、超 1,000 名 GitHub 参与者与 **700 万次以上基准运行**（Benchmark Runs）的开源评测生态。

### 典型案例：从二维图纸构建三维 CAD 模型

![Terminal-Bench 典型任务示例：依据二维工程视图构建三维 STEP 模型，并结合 Dockerfile 与几何物理属性断言进行客观验证](images/lecture-10/p38.webp)

终端基准并不局限于简单的脚本修改。Terminal-Bench 中的一道跨学科任务要求**根据二维工程视图构建三维 CAD 模型**：

- **任务指令**（`instruction.md`）：

  > “请根据 `/app/schematic.png` 中的二维工程视图，在 `/app/out.step` 路径下输出对应的三维 STEP 模型文件。”

- **初始环境**（`environment/Dockerfile`）：

  ```dockerfile
  FROM python:3.12-slim
  COPY schematic.png /app/schematic.png
  ```

- **客观状态验证器**（`tests/test_outputs.py`）：

  ```python
  assert valid_step_file()            # 验证 STEP 文件格式合法
  assert watertight()                 # 验证三维网格封闭无孔洞（水密性）
  assert correct_volume()             # 验证三维实体体积精确匹配
  assert correct_surface_area()       # 验证表面积精确匹配
  assert correct_principal_inertia()  # 验证主转动惯量匹配
  assert correct_convex_hull_volume() # 验证凸包体积与面积匹配
  assert correct_topology()           # 验证拓扑结构与平均曲率匹配
  assert correct_mean_curvature()
  ```

指令只有一句话，Agent 拥有完全开放的工具自由度（可写 Python 调用 CAD 库建模、渲染多视角投影图并与原图比对修正），而验证器通过对产物 `/app/out.step` 做严密的几何与物理属性断言，保证结果客观、可验证且难以蒙混过关。

---

## 3. Terminal-Bench 与 Harbor

### 基准集与评测基础设施

工程中需区分两个配合使用的项目：

- **Terminal-Bench**（`tbench.ai`）：社区维护的**具体基准测试集**（Benchmark），回答“用哪些真实困难任务评测 Agent”；
- **Harbor**（`harborframework.com`）：底层的**评测驱动开发基础设施**（Evaluation Harness & Tooling），回答“如何构建、并行运行、隔离验证并管理成千上万个自定义评测基准”。

### 评测工程七个标准术语

![单轮问答评测与智能体多步交互评测的架构对比（涵盖环境状态、轨迹记录与评分逻辑）](images/lecture-10/p41.webp)

参照 Anthropic 与 Harbor 术语体系，评测工程明确区分七个核心概念：

1. **Task**（任务）：具备明确初始输入、环境状态与成功判定标准的单个测试用例；
2. **Trial**（试验 / 尝试）：Agent 针对某个 Task 的单次运行（因模型有随机性，同一 Task 常跑多次 Trials）；
3. **Benchmark / Evaluation Suite**（基准 / 评测套件）：用于衡量特定能力的一组 Tasks 集合；
4. **Verifier / Grader**（验证器 / 评分器）：对单次 Trial 最终环境状态或产物打分的程序或逻辑；
5. **Trajectory / Trace / Transcript**（轨迹 / 记录）：单次 Trial 从初始提示、每步思考、工具调用到环境返回的完整记录；
6. **Agent Harness**（智能体运行底座）：包裹在模型外层、驱动工具调用与上下文管理的系统（如 Claude Code、OpenHands 或 HW1 实现的系统）；
7. **Evaluation Harness**（评测运行底座）：最外层负责拉起容器、注入任务、调用 Agent Harness、控制超时、运行 Verifier 并归档结果的评测基础设施（如 Harbor）。

### 标准任务目录结构

在 Harbor / Terminal-Bench 中，每个任务都是自包含、与具体 Agent 无关（Agent-agnostic）且可移植的独立目录：

```text
my-task/
├── instruction.md        # 呈现给 Agent 的自然语言任务指令
├── task.toml             # 任务元数据配置（超时时间、资源配额、标签等）
├── environment/
│   └── Dockerfile        # 构建任务初始运行环境的容器定义（依赖、数据文件、服务）
├── solution/
│   └── solve.sh          # 参考标准解（Oracle Solution），证明任务可解并校验测试脚本
└── tests/
    └── test.sh           # 任务结束后运行的验证器脚本（Verifier），判定最终成败
```

---

## 4. 任务设计与验证器编写

### 指令与评分的 1-to-1 对齐

编写高质量任务的首要准则是：**指令说明（`instruction.md`）与验证器断言（Verifier）必须严格一一对齐**（1-to-1 Mapping）：

- **Verifier 检查了指令未提及的隐含条件**（如指令只要求“输出 CSV 报表”，测试却要求列名全小写且按第二列降序）：Agent 即使完全遵循指令也会被判错，产生**假阴性**（False Negative）。
- **Verifier 检查过于宽松**（如只判断 `/app/out.csv` 存在且非空，不核对数值）：输出垃圾数据的 Agent 也能过关，产生**假阳性**（False Positive）与**奖励篡改**（Reward Hacking）。

### 写好 `instruction.md` 的三项原则

1. **完全指定**（Fully Specified）：所有会被 Verifier 校验的路径、输出格式、边界条件与 Schema 约束必须明确写清，不留隐含假设；
2. **尽可能简洁**（As Concise as Possible）：去掉无关背景赘述；
3. **自然真实**（As Natural as Possible）：像工程师提需求那样描述目标结果，而不是写成一步步教敲命令的填空剧本。

### 环境设计原则

设计 `environment/Dockerfile` 应尽量贴近真实生产分布（Simulate "Prod" Distribution）：

- **真实软件优于 Mock**（Actual Software > Mocks）：优先运行真实数据库、编译器与 Web 服务，而非脆弱失真的 Mock 脚本；
- **权衡开放网络与可复现性**：联网虽更贴近现实，但外部网页改版、软件源更新或网络抖动会导致评测抖动（Flakiness）。最佳实践是将关键依赖、仓库快照与测试数据预先烘焙（Bake in）进镜像并锁死版本号。

### 基于最终状态评分与混淆矩阵

`tests/test.sh` 应遵循**基于环境最终状态的客观结果评分**（Outcome-based Classification）——检查最终产物、数据库记录、服务响应或测试套件，而不限定中间必须执行哪些命令。

验证器自身的质量可用四格混淆矩阵衡量：

- **真阳性**（TP）：Agent 真正解决任务，Verifier 判 `PASS`；
- **真阴性**（TN）：Agent 未解决任务，Verifier 判 `FAIL`；
- **假阳性**（FP）：Agent 作弊或结果有误，粗糙的 Verifier 误判 `PASS`；
- **假阴性**（FN）：Agent 用出题人未预料到的合法方案完成任务，死板的 Verifier 误判 `FAIL`。

终端任务优先采用确定性的**程序化检查**（如 `pytest` 断言）；对于视觉效果、文档可读性等难以纯靠程序断言的维度，可辅以受控的 **Agent / LLM Judges**。

---

## 5. 隔离、基础设施与六层任务质检

### 跨信任域环境隔离

![跨信任域环境隔离示意图：将 Agent 执行环境与挂载测试脚本的验证器环境物理分离以防止奖励作弊](images/lecture-10/p51.webp)

若把 `tests/test.sh` 与 `solution/solve.sh` 留在 Agent 同一容器中，Agent 遇到难题时可能直接 `find / -name "*test*"` 或 `cat /tests/test.sh` 偷看答案，甚至将 `test.sh` 改为 `exit 0`，即典型的**奖励篡改**（Reward Hacking）。

Harbor 通过**跨信任域隔离**（Environment Isolation）从物理层杜绝此类作弊：

```text
+-----------------------+              +--------------------------+
|   AGENT ENVIRONMENT   |              |   VERIFIER ENVIRONMENT   |
|  (Locked Down, No     |  --Artifact->|  (Isolated Container /   |
|   Tests or Solutions) |   Extraction |   Mounted Read-only      |
+-----------------------+              |   Artifact + Tests)      |
                                       +--------------------------+
```

1. **锁定的 Agent 环境**：执行阶段容器内绝不包含 `solution/` 与 `tests/`；
2. **隔离的验证器环境**：Agent 结束或超时后，由评测底座提取产物（Artifacts）或在隔离环境中以只读方式挂载 `tests/` 运行验证，确保 Agent 无法触碰或篡改评分逻辑。

### Oracle Solution（金标准参考解）

`solution/solve.sh` 是验证 Dockerfile 环境与 `tests/test.sh` 可正常拿满分的自动化冒烟测试（Smoke Test）。编写时应尽量模拟真实 Agent 的构建与求解步骤，而不是直接 `echo` 硬编码答案——只有跑通真实求解流程，才能暴露镜像中遗漏的系统依赖。

### 评测与采样基础设施的四项要求

![Harbor 并发采样与评测基础设施架构：统一调度任务、模型、智能体与沙箱环境，支撑评测、优化与任务质检](images/lecture-10/p57.webp)

支撑大规模研发与强化学习采样的 Eval & Rollout Infra 需具备四项特性：

1. **高可靠与容错**（Reliable & Fault Tolerant）：能区分“Agent 能力不足导致的失败”与“主机断网、容器崩溃或 API 限流导致的基础设施故障”；
2. **严格可复现**（Reproducible）：镜像、依赖与评分脚本全部锁定；
3. **高并发快速执行**（Fast）：可同时拉起成百上千个独立沙箱容器并行评测；
4. **跨平台可移植**（Portable）：同一套任务既能在本地 Docker 运行，也能调度到云端集群，统一服务于离线测试（Test）、强化学习采样（Train）与生产监控（Prod）。

### 六层任务质量审查（Multi-layer Task QA）

![Terminal-Bench 六层任务质量审查流水线：从静态检查、规格评审、Oracle 与作弊代理测试到前沿模型试跑与轨迹复盘](images/lecture-10/p59.webp)

任务本身也是软件，合入 Terminal-Bench 前需通过六层审查流水线：

1. **静态检查**（Static Checks）：校验目录结构、`task.toml` 字段、Dockerfile 规范与脚本执行权限；
2. **智能体规格审查**（Agent Judge on Task Spec）：检查 `instruction.md` 与 `tests/` 是否存在不一致或歧义；
3. **Oracle 验证**（Oracle Agent Run）：在全新容器中运行 `solution/solve.sh`，必须 $100\%$ 通过所有断言；
4. **空操作与作弊代理测试**（Nop & Cheat Agents）：运行空操作 Agent 及专门尝试搜测试文件、造假或钻漏洞的 Cheat Agent，确保 $100\%$ 判 `FAIL`；
5. **前沿模型试跑**（Frontier Agents）：用多个当前顶尖前沿 Agent 实跑数轮；
6. **轨迹复盘**（Trajectory Inspection）：若所有前沿模型都在某题全部失败，不要急着认定题目出得够难——回看轨迹往往会发现是指令漏写格式要求，或容器缺依赖导致的假阴性。

---

## 6. 持续维护与语义化版本控制

### 基准的持续集成（Continuous Benchmarks）

![基准持续集成（CI/CD）闭环：基于 GitHub、Harbor 与社区运行反馈持续修复漏洞并发布演进版本](images/lecture-10/p60.webp)

许多学术基准论文发表后便停止维护，很快因依赖失效或漏洞而失去参考价值。工程级基准需要像开源软件一样建立 **CI/CD 演进机制**：随社区大规模运行持续收集抖动（Flakiness）、新型合法解法暴露出的假阴性以及新式作弊漏洞，持续修复发版。

### 基准语义化版本控制（`x.y.z`）

修改基准任务后，旧排行榜成绩是否依然有效、是否必须花大价钱重跑模型？Terminal-Bench / Harbor 制定了清晰的语义化版本规则：

| 版本级别 | 版本号变更 | 触发条件 | 已有成绩处理方式 |
| :--- | :--- | :--- | :--- |
| **Major**（主版本） | $(x+1, y, z)$ | 改动影响了 **Agent 运行时看到的环境、输入或交互过程**（增删任务、修改 `instruction.md`、变更容器初始数据/工具版本、调整 CPU/内存/超时配额） | **必须重跑**（`Rerun`）：任务条件已变，旧轨迹失效 |
| **Minor**（次版本） | $(x, y+1, z)$ | Agent 看到的提示词和环境**完全未变**，仅调整事后的 **Verifier 或计分逻辑**（修死板正则消假阴性、堵评分漏洞、调 Judge 提示或增新指标） | **重新打分**（`Regrade`）：无需重调大模型，直接拿已存 Artifacts 和轨迹重跑 Verifier |
| **Patch**（补丁版本） | $(x, y, z+1)$ | 既不影响 Agent 行为也不改变评分结果（更新 README、修 `solve.sh` 偶发问题、锁死浮动镜像版本、改无歧义拼写错误） | **直接复用**（`Reuse`）：沿用已有评测成绩 |

为支撑版本演进与科学审计，排行榜每一条成绩都应附带**完整原始凭证**（Full Receipts for Every Row）——公开每次 Trial 的完整轨迹（Trajectory）、容器日志（Logs）、最终产出（Artifacts）与逐项得分（Rewards），确保任何人均可核查与重评。

![Terminal-Bench 排行榜与单次 Trial 完整原始凭证（轨迹、容器日志、产物与奖励记录）可视化审计界面](images/lecture-10/p62.webp)

---

## 原课程阅读清单与导读

- [Terminal-Bench project site (leaderboard, tasks, and harness).](https://www.tbench.ai/)
  导读：浏览 Terminal-Bench 官方任务库、排行榜与 Harbor 评测底座文档，直观感受真实命令行任务的多样性、容器化任务目录结构以及不同模型与脚手架组合的实测差距。
- [Merrill et al. "Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces." ICLR (2026).](https://arxiv.org/abs/2601.11868)
  导读：系统了解终端环境作为通用 Agent 评测沙箱的设计哲学，掌握“规格即评测”、确定性后置状态验证器、六层任务质量审查与语义化版本维护等评测工程方法论。
