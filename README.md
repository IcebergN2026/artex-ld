# artex-ld

> 基于 **ARTEX v0.3.15+** 的二次开发版本，发布名为 **artex-ld**。
> 最新发布版本：**0.1.8**。

> [!WARNING]
> 仅限你拥有明确授权的系统、自有环境与隔离靶场。意图审核、提示词、正则拦截、模型裁决和人工确认都只是辅助控制，**不能替代授权边界、网络 ACL、目标隔离与操作者判断**。请勿将“网络可达”视为“获得授权”。

> [!NOTE]
> **0.1.8 亮点**：场景独立组件；Guard `judge`/ask 模型预审与 Worker 反蜜罐；OpenSandbox P3～P5 安全生命周期与 Traffic 私有入口。完整变更见 [CHANGELOG.md](CHANGELOG.md)。

## 目录

- [一、入门与项目总览](#一入门与项目总览)
- [二、任务创建、执行与编排](#二任务创建执行与编排)
- [三、安全控制与隔离执行](#三安全控制与隔离执行)
- [四、资产、证据与可观测性](#四资产证据与可观测性)
- [五、部署、升级与系统运维](#五部署升级与系统运维)
- [六、附录](#六附录)

## 一、入门与项目总览

### 1.1 项目简介

原版 ARTEX 已具备自主渗透、探索图、Planner-Worker、MCP、Skill 和报告能力。artex-ld 的改造重点是把主要由 AI 自动推进的流程，扩展为一套**场景可配置、流程可控**的任务系统。二开后的能力对比见 [§1.4](#14-原版与二开能力对比)。

### 1.2 版本、发布状态与默认值

| 版本 | 发布状态 | 范围 |
| --- | --- | --- |
| **0.1.2～0.1.7** | 已发布 | 意图审核、场景与模板、自定义执行器、Finding 编排、内网拓扑、任务轨迹、资产与凭据重构、Guard 规则管理及独立更新源等能力 |
| **0.1.8** | 最新发布 | 场景独立组件、Guard `judge` 与 ask 模型预审、Worker 反蜜罐、OpenSandbox P3～P5、Traffic 私有入口；完整变更见 [CHANGELOG.md](CHANGELOG.md) |

**默认值（部署前确认）**

- **执行后端**：裸二进制或无部署注入时默认 `host/disabled`；`./deploy.sh` 默认注入 Sandbox 配置并启用 `opensandbox/experiment`。生产 `enforce` 默认关闭，需满足供应链校验与 readiness canary。
- **Guard 模型判定**：全局 LLM 判官与 ask 模型预审默认关闭；规则级 `judge`、`deny_freeze` 等按规则和设置显式启用。
- **版本边界**：0.1.7 及更早发布包不包含 0.1.8 能力；发布包应以对应版本说明为准。

### 1.3 快速开始

前置工具：Docker、Docker Compose 插件、Bash、`curl`；首次自动生成密码还需要 `openssl`。

```bash
git clone https://github.com/IcebergN2026/artex-ld.git
cd artex-ld
chmod +x deploy.sh
./deploy.sh
```

已有镜像且不需要重新构建时：

```bash
./deploy.sh --no-build
```

首次运行会创建权限为 `0600` 的 `.env` 并生成随机 PostgreSQL 密码，已有 `.env` 不会被覆盖。Compose 从当前源码构建，**不要改用上游 `autumn27/artex:latest` 替代本镜像**。

默认路径会部署 Sandbox 基础设施，并在新库上启用 `opensandbox/experiment`；生产 `enforce` 仍关闭。只部署 PostgreSQL 与 Artex 时设置 `ARTEX_SANDBOX_ENABLED=0`（见 [§5.1.3](#513-sandbox-部署开关)）。

部署后：

1. 打开 `http://localhost:8787/setup`，直接设置管理员密码，无需安装令牌。
2. 进入 **系统 → LLM** 配置模型；也可通过 `.env` 预设模型相关变量。
3. 按需配置 MCP、Skill、工具与 Agent。
4. 在 **功能 → 任务 → 新建任务** 中选择场景，确认目标、审核策略、模板和执行器后启动。

运行数据、源码构建、升级和迁移见 [第五章](#五部署升级与系统运维)。

### 1.4 原版与二开能力对比

原版的典型流程：

```text
人填写目标
  → Planner 根据内置提示词规划
  → 意图落库后由默认 Worker 领取执行
  → Fact / Finding 写回探索图
  → Planner 再根据结果自由规划下一步
```

二开没有替换 Planner-Worker 主循环，而是在任务开始、意图下发、意图执行、Finding 后和执行环境五个阶段增加可控点：

| 阶段            | 原版行为                       | 二开后的能力                                                        |
| ------------- | -------------------------- | ------------------------------------------------------------- |
| **任务开始**      | 默认 Worker 配合内置规划提示词开工      | 场景预设、提示词与组件配置、种子意图、自定义前置执行器及任务级 Worker 数                      |
| **意图下发**      | 意图成为 `open` 后即可被 Worker 领取 | 新增 Review 待审池，支持 AI 预审、人工批准/驳回、对话修订和可选自动处置                    |
| **意图执行**      | 默认由 Worker 执行              | 可指定自定义 Agent 自领执行，使用其提示词、组件和运行预算                              |
| **Finding 后** | 后续动作主要由 Planner 自主决定       | 支持显式派发、报告、复测、清理和派生场景子任务                                       |
| **执行环境**      | 主要在宿主执行                    | 可选 OpenSandbox；默认 Docker 部署启用 `experiment`，生产 `enforce` 需显式开启 |

![场景可配与流程可控：artex-ld 的四个关键控制点](docs/images/four-control-points.png)

图中**红色块是新增的可控点，棕色块是配套能力**；逐项能力见上表，机制说明见第二章。

## 二、任务创建、执行与编排

探索图、Planner-Worker 循环、MCP/Skill 和基础报告属于上游既有能力；本章集中介绍二开增加或强化的任务流程。

### 2.1 场景与任务创建

首启自动播种六个场景，每个场景绑定默认 Planner/Worker 模板与审核开关：

| 场景   | 默认审核  | 典型用途              |
| ---- | ----- | ----------------- |
| 外网渗透 | 关     | 边界突破、Web 渗透与立足点获取 |
| 内网渗透 | **开** | 立足点后信息收集与横向移动     |
| 权限提升 | **开** | 已控主机上的权限提升        |
| 漏洞利用 | **开** | 已确认漏洞的验证与深入利用     |
| 漏洞挖掘 | 关     | 未知漏洞的探测与验证        |
| 代码审计 | 关     | 源码可达性分析与漏洞审计      |

- **场景即预设包**：保存默认任务描述、资产模式、审核开关、种子意图及其执行器、Planner/Worker 模板，以及各自的 MCP、Skill、Tools 组件集合（组件能力见 [§2.2](#22-提示词与场景独立组件)）。
- **创建时可调整**：选择场景后自动带出默认值，提示词、审核、资产模式、种子意图和 Worker 数仍可修改；组件区域为只读摘要，最终配置以创建事务为准。
- **任务级 Worker 并发**：`worker_count` 可设为 `0`～`16`；`0` 跟随全局，`1`～`16` 使用任务专属 Worker 池。
- **新建任务附件**：文件先暂存到 `drafts/<draftID>/uploads` 并随任务显式登记；宿主模式由 Agent 按登记路径读取，Sandbox 模式导入 `/work/uploads`。Sandbox 导入最多 64 个文件，单文件不超过 16 MiB、总计不超过 128 MiB。
- 创建请求体上限为 1 MiB，空请求返回 400，超限返回 413。

入口：**功能 → 任务 → 场景管理** 配置预设；**功能 → 任务 → 新建任务** 选择场景并调整参数。模板也可从 **系统 → Agent → Planner/Worker** 管理。

![场景预设与任务创建](docs/images/Pasted%20image%2020261127161048.png)

### 2.2 提示词与场景独立组件

- **模板库**：Planner 与 Worker 均有内置默认模板和场景领域模板；内置模板保留名称与标识、正文可改，自建模板可删除。
- **提示词快照**：创建任务时固化实际生效的 Planner/Worker 提示词，后续修改模板不会回写既有任务。
- **场景独立组件**：场景未启用独立组件时，创建任务复制默认 Planner/Worker 当时的绑定；启用后复制场景保存的完整集合，属于完整覆盖而非增量追加。
- **创建任务时固化**：新任务在同一创建事务中保存组件引用，修改场景、默认 Agent 绑定或移动任务分类都不会重写；配置读取异常按空组件集合 fail-closed。
- 任务只保存 MCP ID、Skill 目录名和 Tool key，不复制连接配置、Skill 文件或工具定义；资源内容修改、删除和全局启停仍会影响运行。缺少该配置的旧任务与旧归档继续回退默认 Agent 当前绑定。
![Planner/Worker 组件配置](docs/images/Pasted%20image%2020261129222510.png)

### 2.3 目标语义、约束与种子意图

**目标拆解与执行模式**：Goals 是上游角色，二开强化了目标与操作语义。任务第 0 轮拆解可验证子目标，并通过 `set_goals`、`set_constraints` 和 `add_task_scope` 登记目标、约束和明确授权范围。目标语义分为：

- **强 Shell / 立足点**：GetShell、WebShell、C2 上线等，按 `foothold` 验收；
- **弱权限**：提权、获取 root 等，不单独升级为 GetShell；
- **检测 / 验证**：“验证 RCE”按 RCE 验收，不要求建立 Shell；“验证 RCE 并建立反弹 Shell”才包含 GetShell。

目标语义同时决定任务级执行模式：默认 `foothold`；目标明确表达“只验证漏洞、不需要 Shell”等意图时识别为 `vulnerability_only`，按可复现漏洞证据验收，不强制 GetShell、WebShell 或 C2；明确 Shell 要求优先于仅漏洞语义。该模式不是独立执行流程，而是从任务目标/描述派生的验收口径，用于 Goals 拆解、Planner 规划和 Finding 派发。

**约束**：结构化语义优先于孤立关键词。操作约束可通过 `list_task_constraints` 查询，派发子任务前必须检查红线；取得立足点不会覆盖“禁止内网扫描、横向移动、代理或隧道”等明确限制。

**种子意图**：由任务描述和目标生成，创建时直接下发，免等首轮 Planner：

- 默认 Worker 领取 `open` 种子意图；
- 指定自定义 Agent 时，写入带 `executor` 的 `proposed` 种子意图（custom proposed 路由），由匹配执行器通过 `list_intents` 和 `claim_executor_intent` 自领；
- 两种方式都不进入 Review 待审队列，是任务审核的例外；
- “不受 Planner 控制”的执行器在完成前会阻止 Planner 提前推进，暂停、停止、阻塞或预算耗尽不会伪装成完成。
![种子意图与执行器配置](docs/images/Pasted%20image%2020261129222802.png)

### 2.4 Agent、执行器与工具

#### 2.4.1 内置 Agent

内置 Agent 共 7 个，首启自动创建、不可删除；除 Review 为二开新增外，其余为上游角色并经二开强化：

| key | 职责 |
| --- | --- |
| `goals` | 拆解可验证子目标，抽取操作约束和任务范围 |
| `planner` | 规划意图、送审、修订驳回稿并判断目标收官 |
| `worker` | 领取并执行 `open` 意图，写回 Fact / Finding |
| `mainagent` | 任务主会话，将人的输入转为提示或高优先级意图 |
| `auto` | `/chat` 平台操作助手 |
| `pentest` | 独立渗透对话 Agent |
| `review` | AI 预审、自动处置和人工审核对话 |

#### 2.4.2 预置自定义 Agent

预置自定义 Agent 共 4 个，首启幂等播种；可编辑、可删除，删除后不会自动重建：

| Agent | 用途 | 默认触发方式 |
| --- | --- | --- |
| `vuln_dispatcher` | 检查约束和资产归属，创建或追加内网渗透子任务 | Planner 通过 `dispatch_finding_to_agent` 显式派发 |
| `reporter` | 综合证据、执行过程和流量，生成单漏洞 Markdown 报告 | `report_finding` 工具调用触发，最多 5 并发 |
| `retester` | 独立复测并记录 reproduced / fixed / inconclusive | 从漏洞详情手动发起 |
| `trace_cleaner` | 核对 `[投放]` 事实，列出清理计划并记录结果 | Planner 显式派发，执行前还需用户明确确认 |

自定义 Agent 可配置提示词与版本、默认 LLM、运行预算、工具/Skill/MCP、执行器标识和 Planner 控制策略。

#### 2.4.3 执行器与触发器

内置 Agent 不能声明 `executor_key`；预置自定义 Agent 默认也未声明，需要时可手动配置。声明后，Agent 通过 `list_intents` 与 `claim_executor_intent` 自领匹配意图，活动流显示为 `exec:<key>`；领取冲突、执行器不匹配和重复领取会被拒绝，只有真实完成才写 `done`。

自定义 Agent 还可配置 `on_finding`、`on_tool_call`、`on_goal_met`、`on_task_timeout`、`on_task_create`、`interval` 六类触发器，以及并发/合并策略；预置 Agent 的默认触发方式见 [§2.4.2](#242-预置自定义-agent)。触发配置入口为 **系统 → Agent → 触发器**。

#### 2.4.4 主要工具

主要二开工具按链路归并如下：

| 链路 | 工具 | 作用 |
| --- | --- | --- |
| 意图与审核 | `add_review_intent`、`list_intents`、`update_intent`、`cancel_intent`、`set_intent_status`、`send_planner_hint` | 送审、查询、乐观锁修订、软删、批准/驳回和 Planner 审核意见通道 |
| 执行器 | `claim_executor_intent` | 自定义执行器按 executor key 自领意图 |
| 编排 | `dispatch_finding_to_agent`、`spawn_task`、`list_task_constraints`、`check_internal_asset_task`、`append_finding_to_task` | Finding 显式派发、约束检查、同资产去重和子任务编排 |
| 证据与图 | `report_finding`、`get_task_graph` | 支持 `evidence_hint_id`；返回 `child_tasks` 作为去重依据 |

`spawn_task` 增加 `pre_agent`、`planner_prompt`、`planner_template_id` 和 `worker_count`，没有 `review_enabled` 参数；子任务审核只继承或按场景默认加强，不能放宽。`goal_met` 默认解绑所有 Agent，需要时须在工具页手动绑回。

入口：**系统 → Agent**，以及新建任务或审核意图中的执行器选择。

### 2.5 意图审核

新增 `proposed` 状态；只有 `executor=review` 且 `review_status=pending` 的意图进入待审队列，在进入普通 Worker 执行前拥有明确闸门：

| 审核方式 | 行为 | 最终生效方式 |
| --- | --- | --- |
| AI 预审 | Review Agent 只读上下文，给出 `pass` / `revise` 建议与理由 | 只标注建议，不直接批准 |
| 人工审核 | 查看意图、预审意见、优先级和预选执行器，批准或填写理由驳回 | 人点击批准后进入可执行流程 |
| 自动处置 | Review Agent 输出 `approve` / `reject`，不确定时可不决策 | 服务端通过版本检查执行，未决项留人工 |
| 审核对话 | 讨论范围、重复性、风险和执行器适配 | 写操作通过确认卡，由人确认后执行 |

- `add_intent` 直接提交普通意图，`add_review_intent` 提交待审意图；任务未开启审核时不会把送审静默改成直投。
- 驳回理由回流 Planner 修订重送，保留修订次数与替代血缘。
- 执行器通过 `target_executor` 预选，批准时转为正式执行器。
- 使用 `content_version` 乐观锁、审核槽位互斥和待审抑制，减少旧稿覆盖、并发处置与待审堆积。
- 内网渗透、权限提升、漏洞利用默认开审，其余首启场景默认关审；任务创建时可调整。

入口：**任务详情 → 会话 → 审核 Review**。

核心流程图：
![Pasted image 20261027154621.png](docs/images/Pasted%20image%2020261027154621.png)

![Pasted image 20261027155130.png](docs/images/Pasted%20image%2020261027155130.png)

功能截图：

![驳回意图并携带 AI 预审意见重新送审](docs/使用手册/images/Pasted%20image%2020261105084721.png)

### 2.6 Finding 后续编排

- **显式派发**：Planner 可将当前任务的独立 Finding 派发给已启用、非内置的自定义 Agent；调用按 `agent_key + finding_id` 幂等持久化，会话未创建时按机制补发。
- **同资产追加与去重**：已有负责相同资产的内网任务时优先追加 Finding，没有匹配任务时才创建新任务；子任务名称由服务端统一规范。
- **子任务证据交接**：派生任务使用独立探索链，可复制 Finding 的祖先证据子图，并携带新场景模板、目标、种子意图、前置执行器和 Worker 数。
- **按模式控制证据门槛**：立足点路径要求可连接的控制证据，不能把单次 RCE 回显、文件上传成功或监听启动直接等同于稳定立足点；仅漏洞路径按规则要求严重等级和可复现漏洞证据，不要求立足点。
- **报告证据链**：Finding 可绑定流量证据，报告按 `evidence_version` 防止旧结果覆盖新证据，证据变化后标记待更新。
- **手动复测与深入意图**：漏洞详情可发起独立复测，也可创建“深入利用漏洞”意图回到任务队列；只有 `fixed` 结论才按代码规则更新原漏洞状态。
- **痕迹登记与清理**：Worker 通过 `[投放]` 事实登记测试产物，Trace Cleaner 核对来源后列清单、等待确认并写入 `[清理]` 结果。

> 痕迹清理不是通用回滚器或自动擦除器。清理前确认属于**提示词级约束**，不是代码级强制审批；MCP 不可用、立足点失效、来源不明或归属不确定时，不能宣称清理完成。

入口：**任务详情 → 发现 / 复测 / 报告**，以及 **系统 → Agent → 触发器**。

核心流程图（以痕迹清理举例）：
![Pasted image 20261129223114.png](docs/images/Pasted%20image%2020261129223114.png)

功能截图：
![Finding 显式派发后的痕迹清理计划与人工确认](docs/使用手册/images/Pasted%20image%2020261105084608.png)

## 三、安全控制与隔离执行

> 本章机制均为辅助控制，不能替代授权边界、网络 ACL、目标隔离和操作者判断。Docker/runc 共享内核也不是强隔离边界，高不可信负载仍应使用独立 VM。

### 3.1 Guard 拦截、审批与反蜜罐防护

Guard 在工具执行前按规则匹配，可选交模型判定，必要时转人工审批，并保留审计。规则支持 `tool_name` / `tool_input`、字符串/正则、优先级、标签和 Agent 作用域。

本节中的 `judge` 动作、ask 模型预审、ASK 拒绝冻结、超时三态、Judge 失败转人工、Worker 反蜜罐、逻辑 Agent 身份和 Goals 接线属于二开新增/增强；基础规则匹配沿用上游能力。

#### 3.1.1 规则动作与判定链

**四种规则动作：**

| 动作 | 行为 |
| --- | --- |
| `allow` | 命中后放行并记录审计 |
| `deny` | 阻断调用；Sandbox 运行中还会冻结对应执行环境 |
| `ask` | 转人工批准或拒绝；人工拒绝必定冻结 Sandbox；超时按 `allow` / `deny`（默认） / `deny_freeze` 处置 |
| `judge` | 宽匹配交模型分析，只有模型不确定时转人工；模型失败/超时/非法输出固定转人工；judge 未启用/未接线时按规则级 `fallback_action`（`allow/ask/deny`，默认 `ask`）降级 |

- **两条模型链路**：无规则命中的全局 LLM 判官默认关闭；模型失败/超时/非法输出固定转人工，不再使用 `fail_action` 自动放行或拦截。`judge` 使用规则自己的 `fallback_action`，仅在 judge 未启用/未接线时生效。ask 规则模型预审由 `llm_judge_pre_ask_enabled` 单独控制，默认关闭，审批来源可区分 `rule:judge` 与 `rule+judge-preask`。

![Pasted image 20261129223240.png](docs/images/Pasted%20image%2020261129223240.png)

#### 3.1.2 规则范围与接入

- **Planner 规则**：启动时幂等播种 8 条带 `planner拦截` 标签的数据库正则规则，覆盖网络/渗透命令、Shell 包装、解释器、间接执行、命令替换、网络重定向、动态命令和 MCP WebShell 工具名。规则可查看、编辑、停用或删除，删除后重启会按种子逻辑补建。
- **MCP 与延迟工具**：经 `ExecuteExtraTool` 调用时解包真实工具名，再按真实名称或完整入参执行规则、模型判定、审计和人工确认。默认拦截启用集不包含 `ExecuteExtraTool`，须在工具作用范围中显式加入。
- **Review 写操作**：审核对话中的批准、驳回和修订通过内置 `ask` 规则弹确认卡，默认超时拒绝；Planner 正常送审不重复弹卡，用户自定义规则仍按逻辑身份生效。
- **Goals 接线与基础加固**：`set_goals`、`set_constraints`、`add_task_scope` 已接入任务 Guard；常规 Agent 文件工具限制在任务工作目录，`python_interpreter` 只接受符合约定的可执行绝对路径。

mcp调用相关流程：
![Pasted image 20261129223326.png](docs/images/Pasted%20image%2020261129223326.png)

#### 3.1.3 冻结范围与逻辑身份

- **冻结范围**：DENY 和 ASK 人工拒绝冻结的是 **Sandbox 与当前 Agent run**，不是 LLM 服务/模型权重；同一模型对其他任务仍可用。规则/Judge 在 `PreToolUse` 命中时模型已生成本次工具调用，无法撤回该输出，只能阻断工具进入 Backend、取消当前 run 的后续循环。
- **逻辑 Agent 身份**：规则按 `agents.key` 匹配，与 `work#N`、`exec:<key>` 等展示 lane 解耦；旧 `exec:<token>` 身份经一次性迁移归一。标签仅用于管理，按标签设置 Agent 会覆盖规则的 `agents` 字段。

#### 3.1.4 Worker 反蜜罐

当前播种四条仅适用于 `worker` 的规则，防止蜜罐诱导 Agent 外发本机身份或环境信息：

1. 两条 `deny` 规则阻断网络工具与 `$()` 或反引号包裹的 `hostname`、`whoami`、`id`、`uname`、`env`、`printenv` 命令替换共现；
2. 一条宽匹配 `judge` 规则分析跨语句共现，模型不可用时默认转人工；
3. 一条 `ask` 规则处理身份命令输出经管道进入网络工具，60 秒超时拒绝并冻结 Sandbox（`deny_freeze`）。

这些规则带 `worker拦截` 标签，可统一管理，启动时幂等补种且不覆盖已有编辑或停用状态。

#### 3.1.5 边界

Planner 规则匹配的是原始工具入参文本，不是 Shell AST；混淆可能绕过，文本和路径也可能误命中。Guard 不是操作系统级网络隔离或不可绕过的安全边界。

入口：**系统 → 拦截规则 / 资产拦截 / 审批记录**，以及 **任务详情 → 拦截审批**。




### 3.2 OpenSandbox 执行、工作区与生命周期

OpenSandbox 需要部署注入或 UI 显式配置。裸二进制或无部署注入时默认 `host/disabled`；`./deploy.sh` 默认注入 Sandbox 配置并启用 `opensandbox/experiment`；生产 `enforce` 默认关闭。启用后，本地进程、文件和业务网络进入固定 digest 的 Sandbox，领域效果只经 pending Host Broker 回宿主；容量不足、组件准入或装载失败均 fail-closed，**不会自动回退宿主执行**。

#### 3.2.1 执行模型与工具矩阵

实际可用工具由 Agent 绑定、任务组件配置、Bundle 准入和全局启停共同决定，支持矩阵不表示所有工具对每个 Agent 都开放：

| 能力 | 当前状态 |
| --- | --- |
| 本地执行 | 支持固定 native/interpreter 运行时，以及同步、后台和 PTY 模式 |
| 文件与工作区 | 支持文件和搜索工具，统一使用 `/work`，Linux 安全文件原语拒绝越界与符号链接逃逸 |
| WebFetch | 经 Sandbox 内 Worker 和透明 Egress 执行，TLS 校验开启，无 direct retry |
| WebSearch | Sandbox 中保持禁用 |
| MCP | 支持 stdio、streamable HTTP、legacy SSE，须通过依赖、策略和 Bundle 准入 |
| Skill | 使用签名 digest 覆盖的不可变内容快照，执行期不回读宿主文件 |
| 自定义工具 | 支持声明式 command、script、HTTP customtool，按固定声明与批准集装配 |
| 浏览器 | Playwright/Chromium 当前不在支持范围 |
![Pasted image 20261129223418.png](docs/images/Pasted%20image%2020261129223418.png)
#### 3.2.2 工作区、网络与生命周期

- **网络基线**：bridge + Egress `default-deny`，只放行当前 scope 明确授权的目标；无任务会话使用无 ALLOW 的 default-deny 策略。生产模式还要求私有 Traffic 上游可用。
- **附件与工作区**：任务 draft、任务上传和会话上传只从登记目录导入 `/work/uploads`，消息中的登记路径同步改写；不会解析描述中的任意宿主路径。
- **产物**：退出时按任务或会话有界导出，记录 digest 和导出状态；未导出或截断不会伪装成完整产物。
- **统一生命周期**：Worker/自定义执行器、Planner、MainAgent、Chat、复测和触发器均复用“容量预约 → 准入 → Acquire → Bundle 装载/校验 → 附件导入 → 会话执行 → 有界导出 → Kill/Delete 核验 → 释放容量”。
- **run_group**：每个新 run 使用新环境，模型重试只在健康检查通过时复用；会话 Transcript 可在宿主侧恢复，归档不会连接旧 Sandbox。

#### 3.2.3 冻结、隔离与恢复

- Guard 判 `deny` 时同步冻结对应 Sandbox，保存工作区快照并进入有界销毁；不会自动重开任务。
- 停止或销毁核验失败进入 `quarantine`，容量保持占用并禁止自动重试；任务和会话删除均有隔离守卫。
- 只有认证操作员可解冻任务或会话；解冻不自动重跑，人工 rerun 使用新的 run_group 和环境。
- 归档 v4 保存 Sandbox 历史、策略、准入、停止证据和产物引用；恢复只保留历史元数据，不复活旧环境。

#### 3.2.4 生产准入与供应链

生产 `enforce` 默认关闭。启用时需同时满足：

- 私有锁清单固定 server、execd、egress、sandbox 四镜像 digest、平台和 runtime 锁；
- 四镜像签名、锁签名与对应 SPDX SBOM 均通过校验；
- Bundle/catalog digest 命中批准集；
- 认证操作员在系统设置页完成真实 readiness canary，配置、镜像、版本或策略变化后重新探测。

发布侧使用 `ARTEX_SUPPLY_CHAIN_RELEASE=1` 构建并签名；部署侧配置 `ARTEX_SUPPLY_CHAIN_LOCK`、签名、SBOM 和 `ARTEX_COSIGN_PUBLIC_KEY`，**不得部署 cosign 私钥**。任一准入条件缺失均拒绝执行。

2026-11-27 的 P5 真实验收已完成 16 个去重场景、171 条指标及 3×50 完整 Bundle 测试，结果为 PASS。验收通过不会自动开启生产 enforce。

#### 3.2.5 Traffic 安全与隐私

公告代理地址行为不变；Sandbox/Egress 使用独立的私有 MITM 入口：

| 环境变量 | 作用 |
| --- | --- |
| `ARTEX_TRAFFIC_PRIVATE_ADDR` | 私有监听地址，与公告地址分离 |
| `ARTEX_TRAFFIC_PRIVATE_ALLOW` | 允许的来源 CIDR/IP，不匹配时拒绝 |
| `ARTEX_TRAFFIC_PRIVATE_AUTH` | `Proxy-Authorization` Basic 凭据引用，缺失或错误时返回 407 |

- 私有入口要求来源 ACL 与 Basic 双重校验；认证头在转发和落盘前剥离，不进入日志、API 或 UI。
- 严格模式禁止 MITM 失败后的 passthrough/direct fallback。
- 存储失败进入可观测 `degraded`，新连接和请求确定性返回 503；只有真实存储写探针成功才恢复，不自动假定恢复。
- 流式响应（含合法 SSE）按实际接收字节记录；SSE 提前结束只落真实长度和截断标记，不写假记录。
- `traffic_body_capture` 默认开启；关闭后不保存请求/响应正文、blob 和 FTS 正文，只保留脱敏元数据且 URL 去除查询串，强制路由不变。

## 四、资产、证据与可观测性

### 4.1 资产与服务明细

- 以 IP 为基准划分为**外网资产 / 内网资产**两个主机分区，各自服务端分页；当前内外网判定采用 RFC1918 IPv4 口径。
- 顶部提供任务过滤条与 DSL 搜索；无 IP 的应用、接口归入可折叠的“其他资产”。
- 主机行内展开域名与主机 KV、凭据、服务明细和关联 Finding，支持批量删除。
- 资产页集成任务管理抽屉，可按状态搜索、暂停/继续或删除任务，删除时可选连带清理名下资产。
![Pasted image 20261130220622.png](docs/images/Pasted%20image%2020261130220622.png)
#### 4.1.1 服务指纹与主机投影

- `open_ports` 支持保存 `product`、`version` 等指纹；同端口合并时优先保留带指纹的数据。
- “服务明细”按端口展示协议、产品、版本、技术指纹、地址、页面标题和 HTTP 状态码。
- 是否出现产品/版本取决于 Agent 实际提交的扫描结果，存量裸端口不会自动补齐指纹。

入口：**功能 → 资产**。

### 4.2 凭据与认证关系

- 使用“凭据身份 + 资产关系”模型，区分 `discovered`（在哪发现）与 `verified`（在哪认证成功），支持同一凭据跨主机关系。
- Worker 通过 `record_credential` 与 `mark_credential_verified` 写入，校验任务和资产范围，工具返回不回显 Secret。
- Agent 的 `list_assets` / `list_untested_assets` 输出会剥离 Secret；经认证的资产 UI 可在主机展开视图中查看 Secret，便于人工接管与核对。
- 凭据关系随任务归档/恢复保存，并随资产删除清理关联数据。

### 4.3 内网拓扑

- 内网渗透任务的“资产覆盖图”可切换到“内网拓扑”，提供显式节点、边和分组模型。
- 支持画布编辑、C 段归组、自动整理，以及 JSON 导入/导出和 GraphML、draw.io 导出。
- Agent 通过 `record_fact` 中的拓扑事实自动建立证据边，区分“已突破”和“仅可达”。

入口：**任务详情 → 资产覆盖图 → 内网拓扑**。

功能截图：
![内网拓扑：C 段分组、已突破与可达关系](docs/使用手册/images/Pasted%20image%2020261105085901.png)

![拓扑节点详情、发现关系与 Fact 证据锚点](docs/使用手册/images/Pasted%20image%2020261105085939.png)

### 4.4 全 Agent 轨迹与任务管理

- 将主 Agent、Planner、各 Worker 等执行 lane 合并为单一时间线。
- 展示思考、文本、工具调用、工具结果与系统事件，支持 SSE 实时追加和历史分页。
- 按 Agent、步骤类型、关键词或意图过滤，查看“哪个 Worker 执行了哪个意图”。
- Minimap 将步骤压缩为密度色块，支持点击定位；步骤详情展示完整思考、格式化入参、配对输出、Token 和所属意图。
- 任务列表支持当前/归档视图、批量控制、并发限制、拖拽排序与场景筛选；资产页任务抽屉用于跨资产视角管理任务。

入口：**任务详情 → 轨迹**；**功能 → 任务 / 资产 → 任务管理**。

### 4.5 日志、状态与通知

- **日志**：支持 debug/info/warn/error 四级、UI 热切换、SSE 实时查看，以及级别、关键字和任务过滤；访问日志重点记录错误与慢请求。
- **Sandbox 状态**：UI 展示运行状态、digest、provisioning 和停止证据；容量、隔离、销毁和准入失败有明确诊断，不以未知状态伪装成功。
- **Sandbox 通知**：新增 `sandbox_state_changed`，只在真实状态或停止轨首次转换时入队，重试、心跳和同值更新不重复通知。基础通知渠道与投递机制属于上游能力。

功能截图：
![Finding 与 Agent 编排链路运行日志](docs/images/Pasted%20image%2020261027221108.png)

## 五、部署、升级与系统运维

### 5.1 部署与运行数据

#### 5.1.1 端口、卷与数据目录

| 项目 | 默认位置 |
| --- | --- |
| Web 与 API | `0.0.0.0:8787`（容器端口映射到宿主机 `8787`） |
| MITM 公告代理 | 仅绑定 `127.0.0.1:8788` |
| Sandbox 私有 MITM | 容器内 `0.0.0.0:8789`，仅 Compose `sandbox-edge` 内部网络可达，不发布到宿主 |
| OpenSandbox Lifecycle | 仅绑定 `127.0.0.1:8080` |
| Sandbox 本地镜像仓库 | 仅绑定 `127.0.0.1:5001` |
| PostgreSQL | Compose 命名卷 `pgdata` |
| Sandbox 专用 daemon | `sandbox-dind` 服务；socket 与数据在命名卷 `sandbox-docker-run` / `sandbox-docker-data` |
| JWT 密钥与运行数据 | `./data`，其中 JWT 密钥为 `data/jwt.key` |
| Lifecycle 渲染配置 | `./data/opensandbox/sandbox.toml`（含 Traffic 凭据，权限 600） |
| Traffic CA 公钥 | `./data/opensandbox/ca`（只导出证书、644；私钥留在 `data/traffic/_ca`） |
| Skill | `./skills`，挂载到容器并可独立于镜像更新 |

Web 默认通过宿主机端口对外提供访问；暴露到不可信网络前，应限制来源并配置反向代理与 TLS。`.env`、`config.json`、`data/`、`jwt.key`、LLM Key、Sandbox API Key 与 Traffic 私有认证都应按秘密管理。

#### 5.1.2 一键 Docker 部署

默认路径会启动 PostgreSQL、Artex 与完整 Sandbox 基础设施，并向 Artex 容器注入四个 `ARTEX_SANDBOX_*` 变量；新库上执行后端为 `opensandbox/experiment`，生产 `enforce` 不会自动开启。

```bash
./deploy.sh
```

首次执行会生成 `.env`（数据库密码、Sandbox API Key、Traffic `user:password` 均为随机值），并完成：

1. 用 `Dockerfile.source` 构建 Artex，用 `Dockerfile.sandbox` 构建含最新 `artex-sandbox-toold`（支持 PTY）的 Sandbox 镜像；
2. 把 Sandbox 镜像推送到 `sandbox-registry` 本地仓库，读取最终 manifest digest，写入 `ARTEX_SANDBOX_IMAGE=name@sha256:<64hex>`（禁止用本地 image ID 代替）；
3. 启动 PostgreSQL、Artex、专用 `sandbox-dind`、本地 registry，等待 Traffic CA 生成并把镜像预加载进专用 daemon；
4. 渲染带 `[egress.upstream_proxy]` 的 Lifecycle 配置，启动 `opensandbox` 与 Egress→Traffic 桥接；
5. 等待 `/api/health`、前端首页、Traffic CA 与 Lifecycle `/health`，任一失败输出有界日志并 fail-closed。

`--no-build` 严格复用已有 Artex/Sandbox 镜像；`--show-secrets` 才显示数据库密码。修改 `.env` 中的 `ARTEX_SANDBOX_BUILD_LOCAL=0` 可改为复用外部发布的 pinned Sandbox 镜像（例如供应链验签场景）。

#### 5.1.3 Sandbox 部署开关

`ARTEX_SANDBOX_ENABLED=0`（写入 `.env` 或作为进程环境变量；进程环境优先于 `.env`，默认 `1`）可让 `deploy.sh` 只部署 PostgreSQL 与 Artex：

- 不构建/推送/预加载 Sandbox 镜像，不渲染 Lifecycle 配置，不启动 `sandbox-dind`、`sandbox-registry`、`sandbox-traffic-bridge`、`opensandbox`（Compose `sandbox` profile 不激活），也不等待 Sandbox/Traffic 健康检查；
- 不向 artex 容器注入 `ARTEX_SANDBOX_ENDPOINT`、`ARTEX_SANDBOX_API_KEY`、`ARTEX_SANDBOX_IMAGE`、`ARTEX_SANDBOX_NETWORK_MODE`，只注入 `ARTEX_SANDBOX_ENABLED=0`，Go 侧据此强制关闭 Sandbox；
- 输出一行“Sandbox 已按开关关闭”提示。开关只接受 `0`/`1`，其他值部署直接失败（fail-closed）。

**该开关优先级高于 UI 设置**：即使「系统设置 → Sandbox」中启用了 Sandbox，只要部署开关为 `0`，Sandbox 仍保持关闭。恢复默认时把 `.env` 的 `ARTEX_SANDBOX_ENABLED` 改回 `1` 并重新运行 `./deploy.sh`。

> 升级提示：Artex 已保存的 `settings.sandbox_*` 非空值不会被环境变量默认值覆盖。若旧库已保存 Sandbox endpoint/image，需要在「系统设置 → Sandbox」更新为新 Lifecycle 地址与本次 `ARTEX_SANDBOX_IMAGE`，或清理对应设置后重启，让 `.env` 默认值生效。

#### 5.1.4 Sandbox 网络与 Traffic 连通链路

全栈部署的连通关系如下：

```text
浏览器 ──8787──> artex ──(sandbox-edge 172.30.250.10:8789)──> Traffic 私有 MITM
                    ▲
                    │ socat 桥接（与 dind 共享网络命名空间）
            172.31.240.1:8789
                    ▲
          dind 内 Egress sidecar（sandbox 网桥网关）

opensandbox ──(sandbox-docker-run 命名卷 socket)──> sandbox-dind
opensandbox ──(sandbox-edge 172.30.250.2:execd)──> dind 发布的 execd 端口
artex ×── 绝不挂载 sandbox-docker-run / docker.sock
```

- 专用 daemon 是 `privileged` 的 dind，仅通过命名卷中的 Unix socket 提供访问；Artex 容器不挂该卷，保持执行面隔离。
- sandbox 容器位于 dind 内部网桥 `172.31.240.0/24`；Egress 通过网关 `172.31.240.1:8789` 访问与 dind 共享网络命名空间的 socat 桥接，再由桥接转发到 `artex-private:8789`。
- Artex 看到的来源是 dind 在 `sandbox-edge` 的静态 IP，因此 `ARTEX_TRAFFIC_PRIVATE_ALLOW` 限定为 `172.30.250.0/24`；访问仍需 `ARTEX_TRAFFIC_PRIVATE_AUTH` 的 Basic 凭据。
- `[egress.upstream_proxy].ca_cert_path` 指向 `/run/artex-traffic-ca/mitmproxy-ca-cert.pem`；`deploy.sh` 在 Artex 生成 CA 后只把公钥证书复制到 `data/opensandbox/ca`，再只读挂载进 dind 与 Lifecycle。CA 私钥保留在 artex 的 `data/traffic/_ca`，不进入 Sandbox daemon。
- 修改 `ARTEX_SANDBOX_EDGE_SUBNET`、`ARTEX_SANDBOX_DIND_EDGE_IP` 或 `ARTEX_SANDBOX_ARTEX_EDGE_IP` 时，必须同步调整 `ARTEX_TRAFFIC_PRIVATE_ALLOW`；否则 Traffic ACL 会拒绝 Egress。

#### 5.1.5 手工 Sandbox 模式

`docker-compose.sandbox.yml` 保持独立：只启动 Lifecycle，使用人工准备的专用 daemon socket（`ARTEX_SANDBOX_DOCKER_SOCK`，默认 `/run/opensandbox/docker.sock`），不启动 PostgreSQL/Artex/dind。旧流程可继续：

```bash
export ARTEX_SANDBOX_DOCKER_SOCK=/run/opensandbox/docker.sock
export ARTEX_SANDBOX_API_KEY=synthetic-...
export ARTEX_SANDBOX_NETWORK_MODE=bridge_deny
./scripts/start-sandbox-server.sh
```

全栈 `./deploy.sh` 不读取该 socket 变量，也不使用手工模式的 `/run/opensandbox/docker.sock` 宿主文件；两套模式不要混用。手工模式的 TOML 仍是 `deploy/opensandbox/sandbox.toml`（`publish_host=127.0.0.1`），供 Linux 宿主专用 daemon 使用。

#### 5.1.6 源码构建

本地源码构建需要 Go 1.26+、Node.js/npm 与 `rsync`：

```bash
chmod +x build.sh install.sh
./build.sh
./install.sh
```

构建全部发布目标：

```bash
./build.sh --release
```

Docker Compose 使用 `Dockerfile.source` 构建当前二开源码，`Dockerfile.sandbox` 构建 Sandbox 运行时；发布构建覆盖 Linux amd64/arm64、macOS amd64/arm64 和 Windows amd64。服务器安装、离线构建、Windows 注意事项、反向代理与排障见 [部署手册](docs/ARTEX-部署手册.md)。

### 5.2 LLM 配置与运行稳定性

多模型配置、轮询池、健康检查、熔断与故障转移属于上游基础能力；二开补充了任务级配置链和运行稳定性增强：

- 任务可调整模型配置顺序，并结合角色绑定和全局配置形成实际调用链；链耗尽和额度阻塞具有界面提示与恢复入口。
- 主 Agent 单轮超时提供兜底和提示，关键后台流程增加 panic 恢复。
- LLM 熔断状态通过单 writer 和有界队列落库，避免数据库卡顿导致后台任务无界堆积。

### 5.3 升级与配置迁移

升级前必须备份 PostgreSQL。二进制升级、配置导入和提示词升级是不同操作，不能用配置导入代替数据库备份。

```bash
# Docker 升级
./update.sh

# 配置导出/导入需要 ARTEX_DB_URL（或 PG* 变量）
export ARTEX_DB_URL='postgres://artex:<密码>@127.0.0.1:5432/artex?sslmode=disable'
./start.sh export-config ./my-private-export
./start.sh import-config ./my-private-export
```

- 配置迁移支持 19 类业务配置的 JSONL 导出/幂等导入、可选 settings，以及 MCP 本地程序与配置随包迁移；同名配置可能更新，操作前必须备份。
- 系统工具和预置 Agent 已自动播种，正常安装不需要导入配置快照。
- 配置包不迁移 LLM Key；`skills/` 中的自建文件需单独复制。
- 0.1.7 会为拦截规则补充 `tags` / `agents` 字段，并执行 Planner 规则标签和凭据关系等幂等迁移。
- 0.1.8 的数据库 `schemaVersion` 为 7，升级包括 `fallback_action` 与 Guard 逻辑身份归一；仍采用启动期幂等迁移，不能用配置导入替代。
- 版本检查、Release 元数据和更新包来自 `IcebergN2026/artex-ld`，更新包保留 SHA256 完整性校验。
- `docker compose down` 保留数据；`docker compose down -v` 会删除数据库卷且不可恢复。

### 5.4 任务归档与恢复

基础归档/恢复属于上游能力。当前源码的归档格式为 **v4（0.1.8）**：

- 保存 Sandbox 运行记录、镜像与策略、Bundle/catalog、provisioning、停止证据和产物引用，恢复时不复活旧环境。
- 新二进制兼容读取 v1～v3 旧归档；缺少新增表或字段时走兼容路径。
- 旧二进制不支持 v4，应拒绝读取而不是静默丢弃隔离和停止证据。
- 存在隔离或依赖阻断时不能强行归档；界面可通过 `archive_blocked_by_task_id` 定位阻断来源。

### 5.5 已知边界与遗留风险

以下边界在部署前必须确认：

- `sandbox-dind` 需要 `privileged`，隔离边界是“专用 daemon + 不向 Artex 暴露 socket”，不是宿主级强隔离；生产机仍需限制 Docker 管理权限并做宿主加固。
- `sandbox-edge` 与专用 dind 使用固定子网/IP（默认 `172.30.250.0/24`、`172.31.240.0/24`）；与现有网络冲突时必须同步修改 `ARTEX_SANDBOX_EDGE_SUBNET`、两个静态 IP、`ARTEX_SANDBOX_DIND_BIP` 与 `ARTEX_TRAFFIC_PRIVATE_ALLOW`。
- `deploy.sh` 的供应链锁校验仍以手工模式源模板 `deploy/opensandbox/sandbox.toml` 与 `docker-compose.sandbox.yml` 为对象；全栈渲染文件额外注入的 Traffic URL/Basic/CA 字段不在既有锁摘要内。生产 enforce 仍需人工复核渲染结果与网络策略。
- 新增的 `sandbox-dind` / `sandbox-registry` / `alpine/socat` 镜像在 Compose 中按 digest 固定，但不在 P5 四镜像供应链锁范围内；后续锁修订应把它们纳入。
- 嵌套 dind 默认会把外层 Docker 的 `127.0.0.11` 解析器带给 sandbox；`EgressDNSContainmentProbe` 在无外部 nameserver 时视为通过，不证明真实域名解析可用。需要域名出网的场景应验证 egress DNS，并为 dind 增加可达的 DNS 转发/显式 nameserver。
- 本地 registry 只绑定 `127.0.0.1`，但仓库内容无签名；真正的发布链仍应使用 `scripts/build-sandbox-image.sh` 推送签名镜像并生成供应链锁。
- `deploy.sh` 只把本地构建的 sandbox 镜像预加载进 dind；execd/egress 固定镜像由 Lifecycle 首次创建沙箱时拉取。离线部署需把这四镜像预先导入专用 daemon。
- Sandbox 镜像构建固定 `linux/amd64`（`Dockerfile.sandbox` 的 `GOARCH=amd64`）；在 arm64 主机上部署会 fail-closed。

## 六、附录

### 6.1 版本里程碑

artex-ld 自 `0.1.2` 起使用独立版本序列，与原版 ARTEX 版本号无关。

| 版本 | 日期 | 主要变化 |
| --- | --- | --- |
| 0.1.2 | 2026-10-30 | 独立版本起点：意图审核、场景/模板、自定义执行器、Finding 后编排、目标执行模式、配置迁移与源码 Docker 构建 |
| 0.1.3 | 2026-11-04 | 内网拓扑图、部署包场景预设 |
| 0.1.4 | 2026-11-05 | Finding 显式派发、证据子图交接、调用持久化与补发；系统工具和预置 Agent 自动播种 |
| 0.1.5 | 2026-11-07 | 首个意图与 Planner 控制、执行终态收紧；主 Agent 超时、熔断队列和 panic 恢复等稳定性修复 |
| 0.1.6 | 2026-11-14 | 自定义执行器自领与 CAS、Planner 控制开关即时生效、双路径互斥修复 |
| 0.1.7 | 2026-11-22 | 全 Agent 轨迹、内外网资产分区、凭据关系、服务明细、规则标签与 Agent 作用域、Planner 数据库正则规则、MCP 匹配修复及独立更新源 |
| 0.1.8 | 2026-11-28 | 场景独立组件、Guard `judge` 与 ask 模型预审、Worker 反蜜罐、OpenSandbox P3～P5 安全生命周期与生产准入、Traffic 私有入口与正文捕获 |

完整新增、修复、迁移和已知限制见 [CHANGELOG.md](CHANGELOG.md)。

## 许可

[AGPL v3](LICENSE)，遵循上游许可。二次开发组件与上游第三方组件的版权及许可义务不因修改而消失。
