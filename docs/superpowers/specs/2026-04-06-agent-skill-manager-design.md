# Agent Skill Manager 设计文档

**日期：** 2026-04-06

## 1. 背景

本项目要实现一个聚焦型 CLI 工具，用于管理 `~/.agents/skills` 下的 skills。
系统不尝试解决多 Agent 注册中心、跨平台 Agent 深度集成，或多目录发现等问题。
它只围绕本地 Agent 可见的 skill 集合做优化，核心能力包括：

- 记录 skill 的真实执行情况
- 基于聚合指标评估 skill 质量
- 通过控制 `SKILL.md` 的可见性启用或禁用 skill
- 生成 wrapper 入口，降低运行时接入日志统计的成本

实现目标是跨平台，并使用 Python 作为唯一核心运行时。

## 2. 目标

- 构建一个跨平台 Python CLI：`agent-skill-manager`
- 只管理一个根目录：`<agents-home>/skills`
- `agents-home` 默认值为 `~/.agents`
- 所有命令都支持使用 `--agents-home` 覆盖根目录
- 记录 execution-level 的 skill 指标：成功与耗时
- 使用 SQLite 持久化聚合指标
- 通过重命名 `SKILL.md` 与 `SKILL.md.disabled` 实现启用和禁用
- 同时支持自动生成 wrapper 与手动接入 wrapper
- 同时支持批量生成 wrapper 和单个 skill 生成 wrapper
- 将所有行为调优参数放入配置文件

## 3. 非目标

- 不做 Claude/Codex 专用分支逻辑
- 不做多目录 skill 搜索
- 不做分布式 registry 或远程同步
- 首版不存储逐次调用明细日志
- 不做插件系统、Web UI 或后台守护进程
- 不尝试把 `SKILL.md` 这类协议级文件名做成可配置

## 4. 核心设计决策

### 4.1 单一运行时架构

所有核心逻辑都放在 Python 包中。
平台相关脚本只作为薄启动层。
业务逻辑不能在 `sh`、`cmd`、`ps1` 中重复实现。

### 4.2 固定的 skill 可见性协议

skill 可见性只通过以下两个文件名控制：

- 启用：`SKILL.md`
- 禁用：`SKILL.md.disabled`

这部分在首版中不做成可配置项，因为它属于集成协议，不属于行为调优参数。

### 4.3 配置优先的行为控制

所有原本可能写死在代码里的行为调优参数，都必须来自 `<agents-home>/config.toml`，并允许通过 CLI 参数做单次覆盖。

### 4.4 优先使用聚合指标

首版只存储每个 skill 的聚合指标，不存储完整执行历史。
这样可以控制 SQLite 规模，降低 optimize 逻辑复杂度，并与当前需求保持一致。

## 5. 用户流程

### 5.1 初始化一个新的受管根目录

1. 用户运行 `agent-skill-manager init`
2. 工具在缺失时创建 SQLite 数据库
3. 工具在缺失时创建默认 `config.toml`
4. 用户如果显式要求，工具为所有已发现 skill 批量生成 wrappers

### 5.2 后续新增单个 skill

1. 用户在 `<agents-home>/skills/<skill-name>` 下添加新的 skill 目录
2. 用户运行 `agent-skill-manager generate-wrapper <skill-name>`
3. 工具只为这个 skill 生成 wrapper 文件

### 5.3 删除单个 skill

1. 用户运行 `agent-skill-manager remove <skill-name>`
2. 工具删除该 skill 目录中的 wrapper 文件与其余 skill 文件
3. 工具移除数据库中该 skill 的相关记录
4. 命令完成后，该 skill 不再出现在扫描结果中

### 5.4 通过 wrapper 执行 skill

1. Agent 执行 `run.sh`、`run.cmd` 或 `run.py`
2. wrapper 过滤无效调用
3. wrapper 解析真实执行入口
4. wrapper 统计耗时并执行真实 skill
5. wrapper 记录聚合指标
6. wrapper 使用真实 skill 的 exit code 退出

### 5.5 执行 skill 优化

1. 用户运行 `agent-skill-manager optimize`
2. 工具扫描 skill 目录
3. 工具加载配置驱动的阈值
4. 工具计算禁用、启用和跳过决策
5. 工具按需重命名 `SKILL.md` 文件
6. 工具输出本次动作结果

## 6. 文件系统布局

工具在 `agents-home` 下管理如下布局：

```text
<agents-home>/
  config.toml
  skill_stats.db
  skills/
    <skill-name>/
      SKILL.md | SKILL.md.disabled
      real.py | real.sh | real.cmd | real.ps1
      run.py
      run.sh
      run.cmd
```

说明：

- `run.py`、`run.sh`、`run.cmd` 是本工具生成的 wrapper 资产
- `real.*` 由 skill 作者维护
- skill 可以在未接入 wrapper 的情况下存在
- skill 也可以在没有 `real.*` 的情况下存在，但 wrapper 执行时必须明确报错

## 7. Wrapper 协议

### 7.1 生成的 wrapper 文件

对于每个受管 skill，工具可以生成：

- `run.py`
- `run.sh`
- `run.cmd`

其中 shell wrapper 只是薄启动层，负责调用 `run.py`。
真实运行时逻辑统一放在 Python 中。

### 7.2 单个 skill 与批量生成

wrapper 生成必须同时支持：

- 单个 skill：`generate-wrapper <skill-name>`
- 所有 skills：`generate-wrapper --all`

`init` 可以触发批量生成，但“单个 skill 生成”必须是一个独立的一等命令，不能只是 `init` 的副作用。

### 7.3 生成安全性

- 目标 skill 目录不存在时，命令直接失败
- wrapper 文件已存在时，默认跳过，只有传入 `--force` 才覆盖
- 即使没有发现受支持的 `real.*` 文件，也允许先生成 wrapper，但运行时必须给出精确错误

### 7.4 运行时行为

每个生成出来的 wrapper 都必须：

- 默认从目录名推断 `skill_name`，除非显式覆盖
- 支持传入 `--agents-home`
- 过滤配置定义的无效调用
- 按配置定义的平台优先级选择真实入口
- 以毫秒为单位统计耗时
- 以 exit code `0` 作为成功标准
- 通过与 CLI 相同的内部日志路径写入指标
- 保留真实 skill 的 stdout、stderr 和 exit code

### 7.5 wrapper 的生效方式

wrapper 不是一个“旁路监听器”，不会在外部被动监听 Agent 的行为。
它生效的前提是：Agent 实际调用的 skill 执行入口，本身就是 wrapper。

也就是说，调用链必须是：

```text
Agent -> run.py / run.sh / run.cmd -> real.py / real.sh / real.cmd / real.ps1
```

而不是：

```text
Agent -> real.*
wrapper 在外部尝试感知
```

首版设计中，wrapper 知道“Agent 正在调用某个 skill”，不是通过 hook、拦截、代理或文件系统监听实现的，而是因为：

- Agent 或 skill 运行时配置直接把 `run.*` 当作执行入口
- `run.*` 所在目录天然对应一个 skill 目录
- wrapper 从自己的所在目录推断 `skill_name`
- wrapper 在启动真实入口前后完成计时与日志记录

### 7.6 集成前提

要让 wrapper 生效，必须满足以下前提之一：

- skill 的标准执行入口已经是 `run.py`、`run.sh` 或 `run.cmd`
- skill 的 `SKILL.md`、调用脚本或相关执行配置中，引用的是 `run.*`，而不是 `real.*`
- 用户手动接入了一层自定义 wrapper，并在其中显式调用 `agent-skill-manager log` 或 `agent-skill-manager wrapper-run`

如果 Agent 直接执行 `real.*`，而中间没有经过 `run.*` 或等效包装层，那么：

- wrapper 不会生效
- 本工具无法感知这次调用
- 这次调用也不会进入统计数据

### 7.7 自动生成 wrapper 的意义

`generate-wrapper` 和 `init --generate-wrappers` 的作用，不只是“生成几个辅助文件”，而是为每个 skill 提供一层标准入口。

当 skill 接入完成后，推荐约定是：

- `real.*` 只保留真实业务逻辑
- `run.*` 成为 Agent 应该调用的稳定入口

这样 wrapper 才能稳定地承担以下职责：

- 过滤无效调用
- 统计 success 和 latency
- 转发参数
- 保留真实 exit code
- 统一日志接入方式

## 8. CLI 命令

首版暴露以下命令：

```text
agent-skill-manager init [--agents-home PATH] [--generate-wrappers] [--force]
agent-skill-manager generate-wrapper <skill-name> [--agents-home PATH] [--force]
agent-skill-manager generate-wrapper --all [--agents-home PATH] [--force]
agent-skill-manager log --skill <name> --success <0|1> --latency-ms <n> [--agents-home PATH]
agent-skill-manager wrapper-run --skill-dir PATH [--agents-home PATH] -- <args...>
agent-skill-manager stats [--agents-home PATH] [--format table|json]
agent-skill-manager optimize [--agents-home PATH] [--dry-run] [--format table|json]
agent-skill-manager enable <skill-name> [--agents-home PATH]
agent-skill-manager disable <skill-name> [--agents-home PATH]
agent-skill-manager remove <skill-name> [--agents-home PATH]
```

命令语义：

- `init` 负责初始化状态，并按需生成 wrappers，但不会隐式执行 optimize
- `generate-wrapper` 是显式 onboarding 与刷新 wrapper 的入口
- `log` 用于支持用户自定义 wrapper 的手动集成
- `wrapper-run` 提供标准运行时入口，并内建日志统计
- `stats` 同时支持人类可读与机器可读输出
- `optimize --dry-run` 只报告动作，不进行重命名
- `enable` 与 `disable` 是直接的人工控制命令
- `remove` 是强一致删除入口，用于同时删除 skill 文件、wrapper 文件和数据库记录

## 9. 配置

### 9.1 配置文件位置

工具把配置存储在：

```text
<agents-home>/config.toml
```

当文件不存在时，`init` 应负责创建它。

### 9.2 优先级

行为参数按以下顺序解析：

1. CLI 显式参数
2. `<agents-home>/config.toml`
3. 内置默认值

### 9.3 配置结构

本次设计中识别出的所有行为调优参数都必须放入配置文件：

```toml
[optimize]
min_call_count = 5
min_success_rate = 0.3
stale_days = 14
max_active_skills = 10
exploration_ratio = 0.1
toggle_cooldown_hours = 24

[stats]
latency_ema_alpha = 0.2

[scoring]
call_count_weight = 0.4
success_rate_weight = 0.4
freshness_weight = 0.2
freshness_days = 30

[wrapper]
ignored_arg_patterns = ["--help", "-h"]
ignored_when_no_args = true

[wrapper.priority]
windows = ["real.py", "real.ps1", "real.cmd", "real.sh"]
unix = ["real.py", "real.sh", "real.cmd", "real.ps1"]
```

配置项含义：

- `min_call_count`：冷启动保护阈值
- `min_success_rate`：低于该成功率时 skill 可被禁用
- `stale_days`：多少天未调用后视为陈旧 skill
- `max_active_skills`：排序后最多保留多少个启用 skill
- `exploration_ratio`：在 optimize 过程中随机重新启用 disabled skill 的概率
- `toggle_cooldown_hours`：启用/禁用后的防抖冷却时间
- `latency_ema_alpha`：延迟指数滑动平均中，新样本的权重
- `call_count_weight`：评分时调用量的权重
- `success_rate_weight`：评分时成功率的权重
- `freshness_weight`：评分时新鲜度的权重
- `freshness_days`：把调用时间归一化为 freshness 分值时使用的时间窗口
- `ignored_arg_patterns`：哪些参数模式代表“无意义调用”
- `ignored_when_no_args`：如果为 true，则无业务参数调用不记日志
- `wrapper.priority.windows`：Windows 平台下真实入口查找顺序
- `wrapper.priority.unix`：Unix-like 平台下真实入口查找顺序

### 9.4 不可配置的协议值

以下内容在首版中保持固定：

- skills 根目录名：`skills`
- 启用标记文件：`SKILL.md`
- 禁用标记文件：`SKILL.md.disabled`
- 数据库文件名：`skill_stats.db`
- 配置文件名：`config.toml`
- 生成的 wrapper 文件名：`run.py`、`run.sh`、`run.cmd`

## 10. 数据库设计

首版只使用 SQLite 作为持久化机制。
schema 必须放在独立 SQL 文件中，而不是在 Python 代码里拼接长 SQL。
该 schema 文件必须通过 SQL 注释写清楚表用途和字段含义。

推荐 schema 文件位置：

```text
src/agent_skill_manager/sql/schema.sql
```

schema 必须定义以下两张表。

### 10.1 `skill_stats`

用途：

- 存储每个 skill 当前的聚合执行指标

必需字段：

- `skill_name TEXT PRIMARY KEY`
- `call_count INTEGER NOT NULL DEFAULT 0`
- `success_count INTEGER NOT NULL DEFAULT 0`
- `avg_latency_ms REAL NOT NULL DEFAULT 0`
- `last_called_at TEXT NULL`
- `last_toggled_at TEXT NULL`

字段含义：

- `skill_name`：skill 唯一标识，来源于目录名
- `call_count`：有效日志调用次数
- `success_count`：exit code 为 `0` 的调用次数
- `avg_latency_ms`：以毫秒为单位的指数滑动平均耗时
- `last_called_at`：最近一次有效调用时间，使用 ISO 8601
- `last_toggled_at`：最近一次启用或禁用时间，使用 ISO 8601

### 10.2 `skill_state`

用途：

- 存储工具最近一次观测到的 skill 状态

必需字段：

- `skill_name TEXT PRIMARY KEY`
- `last_known_enabled INTEGER NOT NULL`
- `wrapper_managed INTEGER NOT NULL DEFAULT 0`
- `updated_at TEXT NOT NULL`

字段含义：

- `skill_name`：skill 唯一标识，来源于目录名
- `last_known_enabled`：最近一次观测到 `SKILL.md` 时为 `1`，观测到 `SKILL.md.disabled` 时为 `0`
- `wrapper_managed`：该 skill 的 wrapper 是否由本工具生成，`1` 表示是，`0` 表示否
- `updated_at`：最近一次状态刷新时间，使用 ISO 8601

### 10.3 Schema 注释要求

由于 SQLite 没有原生列注释元数据，字段说明必须通过 schema 文件中的 SQL 注释实现。
这部分属于设计要求，不是可选的文档润色。

### 10.4 删除时的数据库同步规则

当通过 `remove <skill-name>` 删除 skill 时，工具必须同步删除：

- `skill_stats` 中对应 `skill_name` 的记录
- `skill_state` 中对应 `skill_name` 的记录

当用户绕过 CLI，直接手动删除 `<agents-home>/skills/<skill-name>` 目录时，工具无法做到实时拦截。
这种情况下，后续任何会扫描 skills 目录的命令，例如 `init`、`stats`、`optimize`，都必须执行 reconcile：

- 发现数据库中存在，但文件系统中已不存在的 `skill_name`
- 自动清理该 `skill_name` 的数据库记录
- 在输出中报告一次 `reconciled` 或 warning 信息，说明该 skill 是被动清理的

## 11. 指标与日志规则

### 11.1 有效调用规则

wrapper 在以下情况下不得记录执行：

- 没有业务参数，且 `ignored_when_no_args = true`
- 所有参数都被 `ignored_arg_patterns` 识别为帮助类调用

### 11.2 成功判定规则

只有真实入口 exit code 为 `0` 时，`success = 1`。
其他所有 exit code 都视为失败。

### 11.3 耗时规则

耗时从真实入口执行前一刻开始，到其退出时结束，单位为毫秒。

### 11.4 聚合规则

延迟移动平均更新公式为：

```text
new_avg = old_avg * (1 - latency_ema_alpha) + sample_latency * latency_ema_alpha
```

这里的系数必须从配置读取，不能在代码里写死。

## 12. 启用与禁用语义

### 12.1 禁用

通过以下重命名实现禁用：

```text
SKILL.md -> SKILL.md.disabled
```

### 12.2 启用

通过以下重命名实现启用：

```text
SKILL.md.disabled -> SKILL.md
```

### 12.3 状态更新

任何启用或禁用操作都必须：

- 更新 `skill_stats.last_toggled_at`
- 刷新 `skill_state`

### 12.4 幂等性

- 对已启用 skill 再次执行 enable，结果应为成功 no-op
- 对已禁用 skill 再次执行 disable，结果应为成功 no-op

### 12.5 删除语义

`remove <skill-name>` 必须作为首版唯一的强一致删除入口。
它必须做到以下几点：

- 仅删除目标 skill 目录，不影响其他 skill
- 删除该目录中的 wrapper 文件和其余 skill 文件
- 删除完成后同步清理数据库记录
- 当目标 skill 不存在时返回非零 exit code

如果用户手动删除 skill 目录，系统只保证后续扫描时最终一致，不保证实时一致。

## 13. Optimize 算法

optimize 完全由配置与当前聚合指标驱动。
这一流程中的阈值参数不能写死在实现逻辑中。

### 13.1 评估顺序

1. 扫描 `<agents-home>/skills` 下的所有 skill 目录
2. 对数据库与文件系统做 reconcile，清理已不存在 skill 的陈旧记录
3. 加载当前基于文件系统的启用/禁用状态
4. 加载当前指标与配置参数
5. 对 `call_count < min_call_count` 的 skill 跳过基于质量的禁用判断
6. 如果 skill 仍处于 `toggle_cooldown_hours` 冷却期内，则跳过所有切换动作
7. 当 skill 成功率低于 `min_success_rate` 时，执行禁用
8. 当 `last_called_at` 超过 `stale_days` 时，执行禁用
9. 对剩余启用 skill 按评分排序，并对超过 `max_active_skills` 的 skill 执行禁用
10. 对当前已禁用 skill 按 `exploration_ratio` 概率尝试重新启用，同时仍要遵守冷却期

### 13.2 评分公式

排序评分公式为：

```text
score =
  log(call_count + 1) * call_count_weight +
  success_rate * success_rate_weight +
  freshness * freshness_weight
```

其中：

- `success_rate = success_count / max(call_count, 1)`
- `freshness = max(0, 1 - days_since(last_called_at) / freshness_days)`

实现中应校验评分权重为非负值。
是否在运行时对其做归一化可以自行决定，但评分逻辑必须是确定性的，并在实现中保持清晰。

### 13.3 Dry-run 行为

`optimize --dry-run` 必须：

- 计算所有决策
- 展示哪些 skills 会发生变化
- 不做文件重命名
- 不修改数据库状态

## 14. 错误处理

工具必须优先给出可操作的错误信息，而不是静默跳过。

### 14.1 需要命令失败退出的错误

以下情况应返回非零 exit code：

- `agents-home` 路径非法
- 数据库初始化失败
- schema 执行失败
- 对不存在 skill 执行 `generate-wrapper`
- 对不存在 skill 执行 `remove`
- 配置文件格式错误
- wrapper 运行时找不到任何受支持的 `real.*` 入口

### 14.2 非致命扫描告警

以下情况应报告 warning，但不应中断批量命令：

- 某个 skill 的 wrapper 文件不完整
- 某个 skill 的目录结构异常
- wrapper 文件已存在但未传 `--force`
- 某个 skill 无法被 optimize，但其他 skill 仍可继续处理
- 扫描时发现数据库里残留了已被手动删除 skill 的记录，并已自动 reconcile

### 14.3 输出风格

批量命令应返回结构化汇总，至少包含以下计数：

- changed
- reconciled
- skipped
- warnings

## 15. 内部模块边界

代码应拆分成职责清晰的小模块。
具体文件名可以微调，但职责边界不能混乱。

建议包结构：

```text
src/agent_skill_manager/
  __init__.py
  cli.py
  config.py
  db.py
  scanner.py
  models.py
  stats.py
  scorer.py
  optimizer.py
  skill_control.py
  wrapper_runtime.py
  wrapper_generator.py
  sql/
    schema.sql
```

职责拆分：

- `cli.py`：参数解析与命令分发
- `config.py`：加载默认值、解析 TOML、合并 CLI 覆盖
- `db.py`：SQLite 连接与 schema 初始化
- `scanner.py`：skill 发现与当前状态识别
- `models.py`：stats、state、config、skill 描述等类型定义
- `stats.py`：聚合指标读取与更新
- `scorer.py`：评分计算
- `optimizer.py`：优化决策流程
- `skill_control.py`：启用/禁用文件操作
- `wrapper_runtime.py`：入口解析、进程执行、耗时统计、日志写入
- `wrapper_generator.py`：wrapper 文件生成

## 16. 测试策略

实现应尽量采用 TDD 思路，并使用临时目录构造假的 `agents-home`。

### 16.1 单元测试

必须覆盖：

- `--agents-home` 覆盖逻辑
- 配置加载与优先级合并
- 基于 `SKILL.md` / `SKILL.md.disabled` 的状态识别
- `remove` 删除 skill 目录后同步清理数据库记录
- 扫描阶段发现文件系统已删除 skill 后的 reconcile 行为
- enable/disable 的重命名行为
- 使用配置系数的 latency EMA 更新
- score 计算
- optimize 决策，包括：
  - 冷启动保护
  - 低成功率禁用
  - stale 禁用
  - cooldown 跳过
  - top-N 禁用
  - exploration 重新启用

### 16.2 集成测试

必须覆盖以下场景：

- `init` 创建数据库与默认配置
- `init --generate-wrappers` 为所有 skills 生成 wrappers
- `generate-wrapper <skill-name>` 只为一个 skill 生成 wrappers
- `generate-wrapper --force` 刷新已有 wrapper 文件
- `remove <skill-name>` 删除 skill 目录并清理数据库记录
- `wrapper-run` 执行一个假的 `real.py`，保留 exit code 并写入指标
- `stats --format json` 返回稳定的机器可读结构
- `stats` 或 `optimize` 扫描时，自动 reconcile 已手动删除 skill 的数据库残留
- `optimize --dry-run` 报告预期动作且不修改文件系统
- `optimize` 执行预期的重命名动作

### 16.3 输出验证

JSON 输出要足够稳定，方便脚本消费和测试断言。
人类可读表格输出应保持简洁且具备诊断价值。

## 17. 已确认的实现约束

除非出现明确阻塞，否则实现阶段不再重新讨论以下选择：

- 语言：Python
- 平台目标：跨平台
- 所有命令支持 agents root 覆盖
- 支持自动生成 wrapper
- 支持手动接入 wrapper
- 必须支持单个 skill 生成 wrapper
- 数据库字段说明必须写在 schema SQL 注释中
- 所有行为调优参数必须放在配置中

## 18. 实现准备度

这份设计已经足够聚焦，可以进入单个 implementation plan 的编写阶段。
下一步是把本设计文档拆成可执行的细粒度开发任务。
