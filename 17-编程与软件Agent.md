# CS329Z Lecture 17：编程与软件 Agent

> 本讲拆解端到端编程智能体的五阶段工作流，对比 SWE-agent（ACI）、Claude Code 与 OpenHands 三类代表性架构，梳理脚手架关键设计决策、SWE-bench 四元组基准及软件工程的未来开放问题。

---

## 1. 端到端流程与三大代表架构

### 从代码补全到端到端 Coding Agent

早期代码工具（如第一代 GitHub Copilot）本质是光标处的自动补全（Autocomplete）：由人类负责定位文件、函数与架构，模型只续写几行代码。

![从单轮生成到交互式编程（InterCode）：对比 Single Turn 代码生成与基于终端执行反馈的 ReAct 多轮迭代循环](images/lecture-17/p39.webp)

**端到端编程智能体**（End-to-End Coding Agent）直接接收仓库级自然语言需求或 Bug 报告（如真实 GitHub Issue：“传入空 DataFrame 且设 `multi_index=True` 时，`groupby.agg()` 抛出 `KeyError`”），自主完成五个阶段：

1. **探索与定位**（Exploration & Localization）：在包含成百上千文件的陌生仓库中，借助目录浏览、`grep` / `ripgrep` 或符号跳转锁定相关源码与测试文件；
2. **故障复现**（Reproduction）：编写或运行最小复现脚本/测试，确认报错堆栈与根因；
3. **编辑与补丁生成**（Editing & Patching）：保持原代码风格与缩进正确，跨单文件或多文件做精准修改；
4. **验证与迭代修复**（Verification & Iteration）：跑复现测试与回归测试套件，依编译或测试报错迭代修正；
5. **生成补丁并提交**（Submission）：检查 `git diff` 确认无临时调试文件或无关改动，输出干净补丁（Patch / Pull Request）。

![编程 Agent 轨迹与失败模式分析：各轮次工具动作分布清晰呈现“探索定位→编辑→测试→提交”阶段演进，右图为主要失败归因占比](images/lecture-17/p63.webp)

### SWE-agent 与智能体—计算机接口（ACI）

直接把原生 Linux Bash 与 `vim` 交给大语言模型，容易出现非交互管道卡死、`cat` 万行源码撑爆上下文，或 `sed` 因转义与行号偏移改坏文件等问题。

![SWE-agent 智能体—计算机接口（ACI）架构：在语言模型与底层终端文件系统间构建面向 LM 的专用浏览、搜索与编辑接口](images/lecture-17/p57.webp)

普林斯顿的 **SWE-agent**（Yang et al., 2024）提出了**智能体—计算机接口**（ACI: Agent-Computer Interface）：正如人类程序员需要图形界面或 IDE（HCI）来高效工作，以语言模型为核心的 Agent 也需要贴合其感知与编辑特点的专用接口。其核心设计有三点：

- **滑动窗口文件查看器**（Windowed File Viewer）：提供 `open <path> [<line_number>]`、`scroll_down`、`scroll_up`，每次展示约 100 行带行号的代码窗口，并在顶部标出总行数与当前位置，避免整文件输出撑爆上下文；
- **内置语法检查的受控编辑**（Linter-gated Edit）：提供 `edit <start_line>:<end_line> <<EOF ... EOF`，每次编辑底层**立即自动运行 Linter（如 `flake8`）**；若修改漏了冒号或缩进错误，ACI 直接拒绝写入并返回明确报错行号，防止一步语法错误引发后续连锁崩溃；
- **高信噪比搜索输出**：定制 `search_dir` 与 `find_file`，匹配过多时提示缩小搜索词而非灌入数千行结果。消融实验表明，同一模型下，专用 ACI 可将 SWE-bench 解决率比原生 Bash 提升数倍。

![编辑接口设计对比：原生 Bash 编辑策略与 SWE-agent 内置 Linter 语法检查的受控编辑命令对比](images/lecture-17/p58.webp)

### Claude Code 架构

随着前沿模型对长上下文与原生工具调用掌握越来越强，**Claude Code**（Anthropic, 2025）代表了「极简原子工具 + 终端原生协作」路线：

1. **正交精简的工具原语**：提供少数高正交性核心工具——文件读取（`View` / `Read`）、基于唯一上下文片段匹配的精确替换编辑（`Edit`，避免数错行号）、全文件写入（`Write`）、模式搜索（`Glob` / `Grep`）与直接运行构建和测试的 `Bash`；
2. **项目级持久指令**（`CLAUDE.md`）：读取仓库根目录或子目录的 `CLAUDE.md`，自动加载构建命令、测试方法、代码规范与架构约定；
3. **子智能体上下文隔离**（Sub-agents for Exploration）：跨大量文件探索代码时派生只读子 Agent，仅把精简结论带回主会话；
4. **分层权限与人机共驾**：文件读取与搜索默认放行，文件写入与 Shell 执行按目录与命令前缀精细授权，支持开发者随时看 diff、打断引导或切换至先规划再执行（Plan Mode）。

### OpenHands 架构

开源软件工程 Agent 平台 **OpenHands**（原 OpenDevin, Wang et al., 2025）采用**事件流驱动的客户端—沙箱分离架构**：

- **不可变事件流中枢**（Event Stream）：Agent、运行环境（Runtime）与用户界面全部通过结构化 Action 与 Observation 事件通信；
- **全功能持久化容器沙箱**：每个会话运行在独立 Docker 容器中，集成持久化 `tmux` Bash 会话（保留工作目录与虚拟环境）、Jupyter IPython 内核（支持 CodeAct 执行 Python）及无头浏览器（支持前端渲染检查与网页查阅）；
- **多 Agent 委派与卡死检测**：支持委派浏览或验证子 Agent，并在底座层内置循环检测器防无限空转。

![OpenHands 平台架构：由智能体抽象层、不可变事件流（Event Stream）与集成终端/Jupyter/浏览器的容器化运行时（Runtime）组成](images/lecture-17/p67.webp)

---

## 2. 脚手架决策、SWE-bench 与未来问题

### Scaffold 是决定成败的架构决策

![2024 年以来 Coding Agent 脚手架创新演进：新脚手架设计在 SWE-bench Verified 上持续推动性能与成本效益突破](images/lecture-17/p64.webp)

对比三套系统可见，包裹在模型外层的脚手架（Scaffold / Harness）绝非无关紧要的胶水代码。参考 Anthropic *Effective Harnesses for Long-Running Agents*（Young, 2025），设计 Coding Agent 脚手架须重点权衡四个核心问题：

1. **文件编辑接口**（Line-based vs. Search-Replace vs. Full Rewrite）：按行号替换易因行号偏移改坏邻近代码；全文重写在大文件上昂贵且易漏代码；**要求提供足够长且唯一的原始上下文段（Old String）精确替换为 New String**，再叠加保存前语法校验，是目前最稳健的做法。
2. **Shell 状态是否持久**：独立子进程简单无副作用；持久会话保留环境变量，但须防进程挂起。
3. **测试输出防爆窗**：全量 `pytest` 可能输出数万行日志与长堆栈，须对终端输出做首尾截断保留或按需查询（Observation Masking）。
4. **长周期任务的跨窗口交接**（Multi-Window Handover）：大型开发跨越数十小时与多次窗口重置时，单靠模型记忆远远不够。工程实践常拆分为**初始化智能体**（Initializer Agent，搭建环境、编写功能清单 `feature_list.json` 与进度日志 `claude-progress.txt` 并做初始 Git 提交）与**增量编码智能体**（Coding Agent，每次新会话先读进度日志与 `git log`，每次专注完成并测试一个原子特性、提交干净 Commit 并更新进度）。

### SWE-bench 的四元组拆解

![SWE-bench 基准构建与评测闭环：输入真实 GitHub Issue 与历史代码库快照，生成补丁后通过前后单元测试验证修复效果](images/lecture-17/p46.webp)

普林斯顿提出的 **SWE-bench**（Jimenez et al., 2024）及人工验证子集 **SWE-bench Verified** 是编程 Agent 的核心基准。按第 13 讲的四元组框架拆解如下：

| 四元组组件 | SWE-bench 中的具体设计 |
| :--- | :--- |
| **1. Request**（请求） | 真实开源仓库（`django`、`scikit-learn`、`sympy` 等）的 **Issue 文本描述**（含现象或复现代码，不含后续 PR 讨论） |
| **2. Environment**（环境） | 精确回滚至修复前历史 Commit（`base_commit`）的独立 Docker 容器，含完整源码与配好的虚拟环境（剥离测试答案与未来 Git 历史） |
| **3. Stopping Criteria**（终止条件） | Agent 提交最终 `git diff` 补丁（`model_patch`），或达到最大轮数 / Token 费用 / 时间上限 |
| **4. Scorer**（评分器） | 在干净仓库上先应用 `model_patch`，再应用当年人类开发者提交的黄金测试补丁（`test_patch`）运行测试，须同时满足两项硬指标：<br>• **`FAIL_TO_PASS`**：复现该 Bug 的新增测试全部由失败转为通过；<br>• **`PASS_TO_PASS`**：原有回归测试全部保持通过（未破坏既有功能） |

### 软件开发的未来开放问题

当 Coding Agents 从“修单个 Issue”迈向“跨多天自主开发完整系统”，工程重心正面临两项深层转变：

- **从写代码转向写规格与测试**（Spec & Test Engineering）：代码生成速度大幅提升后，瓶颈转移到如何用无歧义规格说明与严密测试套件防止引入隐蔽架构债与安全漏洞。
- **代码审查与人类心智模型同步**（Code Review & Mental Model）：若 Agent 一夜生成 5,000 行能过测试但人类从未读过的代码，后续可维护性与事故责任如何界定？支持高可读性分解、小步提交与可验证不变量的协作范式仍是核心探索方向。

![编程与软件工程评测基准演进时间线（2023–2026）：从单函数 HumanEval 扩展至多语言、多模态 SWE-bench Pro 与 Terminal-Bench 系列](images/lecture-17/p76.webp)

---

## 原课程阅读清单与导读

- [Yang et al. "SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering." NeurIPS (2024).](https://arxiv.org/abs/2405.15793)
  导读：重点体会“智能体—计算机接口（ACI）”的设计理念——通过滑动窗口查看器、内置语法检查的受控编辑与高信噪比搜索命令，把裸终端改造成贴合语言模型认知特点的高效编程环境。
- [Wang et al. "OpenHands: An Open Platform for AI Software Developers." ICLR (2025).](https://arxiv.org/abs/2407.16741)
  导读：剖析开源软件工程 Agent 平台 OpenHands 的事件流架构与容器化沙箱设计，看其如何将 Bash、Jupyter CodeAct、浏览器与多智能体委派统一到可扩展的运行时底座中。

### 延伸阅读（Additional Readings）

- [Anthropic. "Claude Code: Best Practices for Agentic Coding." (2025).](https://www.anthropic.com/engineering/claude-code-best-practices)
  导读：汲取终端原生编程 Agent 的一线工程实践——善用项目级持久指令（`CLAUDE.md`）、先规划后编码工作流、测试驱动迭代、子智能体上下文隔离与分层权限人机共驾。
- [Young. "Effective Harnesses for Long-Running Agents." Anthropic (2025).](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
  导读：掌握跨多上下文窗口的长周期开发交接模式——通过初始化智能体（Initializer）与增量编码智能体分工，配合功能清单、进度日志与原子 Git 提交保障大型工程持续稳步推进。
