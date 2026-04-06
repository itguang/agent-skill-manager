很好，这个收敛是对的 👍 —— 你把问题从“平台级系统”降维到：

> 👉 **只优化 `~/.agents/skills` 这一套规范**

这会让你 **实现难度下降 80%，但价值仍然很高**（甚至更实用）。

下面给你一套**简化但工程上非常干净的最终方案**，可以直接丢给 Codex 实现。

---

# 🔥 最终方案（单目录版）

---

# 一、设计目标（明确边界）

---

## 🎯 只做这 3 件事：

```text
1. 统计 skill 的真实调用（execution-level）
2. 根据数据评估质量
3. 自动启用 / 禁用 skill（减少上下文污染）
```

---

## ❌ 不做：

* 不区分 Claude / Codex
* 不做多目录
* 不做 registry
* 不做跨 Agent

---

👉 聚焦：

# 👉 `~/.agents/skills`

---

# 二、目录结构（固定）

---

```bash
~/.agents/
    skills/
        search_files/
            SKILL.md              # 启用
            SKILL.md.disabled     # 禁用
            run.sh                # wrapper
            real.sh               # 实际逻辑

    skill_stats.db
```

---

# 三、核心机制（两件事）

---

# ✅ 1. 启用 / 禁用机制

```text
启用   → SKILL.md
禁用   → SKILL.md.disabled
```

---

# ✅ 2. 调用统计机制

👉 通过 `run.sh` wrapper

---

# 四、Wrapper（核心实现）

---

## 📄 `run.sh`

```bash
#!/bin/bash

SKILL_NAME=$(basename "$(dirname "$0")")
ARGS="$@"

START=$(date +%s%N)

# ===== 1. 过滤无效调用 =====

if [[ -z "$ARGS" ]]; then
    exit 0
fi

if [[ "$ARGS" == *"--help"* ]]; then
    exit 0
fi

# ===== 2. 执行真实 skill =====

REAL_PATH="$(dirname "$0")/real.sh"

"$REAL_PATH" "$@"
EXIT_CODE=$?

END=$(date +%s%N)
LATENCY=$((($END - $START)/1000000))

# ===== 3. 记录调用 =====

agent-skill-manager log \
    --skill "$SKILL_NAME" \
    --success $([ $EXIT_CODE -eq 0 ] && echo 1 || echo 0) \
    --latency "$LATENCY"

exit $EXIT_CODE
```

---

# 五、数据库设计（简单版）

---

## 📄 SQLite

```sql
CREATE TABLE IF NOT EXISTS skill_stats (
                                           skill_name TEXT PRIMARY KEY,
                                           call_count INTEGER DEFAULT 0,
                                           success_count INTEGER DEFAULT 0,
                                           avg_latency REAL DEFAULT 0,
                                           last_called DATETIME,
                                           last_toggled DATETIME
);
```

---

# 六、Metrics（核心逻辑）

---

## 📄 metrics.py

```python
def log_call(skill_name, success, latency):

    stats = load(skill_name)

    stats.call_count += 1
    stats.success_count += success

    # 滑动平均
    stats.avg_latency = (
        stats.avg_latency * 0.8 +
        latency * 0.2
    )

    stats.last_called = now()

    save(stats)
```

---

# 七、评分模型（简单但有效）

---

## 📄 score.py

```python
def score(stats):

    success_rate = stats.success_count / max(stats.call_count, 1)

    freshness = max(0, 1 - days_since(stats.last_called)/30)

    return (
        log(stats.call_count + 1) * 0.4 +
        success_rate * 0.4 +
        freshness * 0.2
    )
```

---

# 八、优化策略（核心）

---

## 📄 controller.py

---

## ✅ optimize()

```python
def optimize():

    skills = scan_all_skills()

    for skill in skills:

        stats = load_stats(skill.name)

        # ===== 冷启动保护 =====
        if stats.call_count < 5:
            continue

        # ===== 防抖 =====
        if not can_toggle(stats):
            continue

        success_rate = stats.success_count / stats.call_count

        # ===== 禁用规则 =====
        if success_rate < 0.3:
            disable(skill)
            continue

        if days_since(stats.last_called) > 14:
            disable(skill)
            continue

    # ===== Top-N 控制 =====

    enabled = [s for s in skills if is_enabled(s)]

    ranked = sorted(enabled, key=lambda s: score(load_stats(s.name)), reverse=True)

    MAX_ACTIVE = 10

    for s in ranked[MAX_ACTIVE:]:
        disable(s)
```

---

# 九、启用/禁用实现

---

## 📄 skill_control.py

---

### 禁用

```python
def disable(skill):

    src = skill.path / "SKILL.md"
    dst = skill.path / "SKILL.md.disabled"

    if src.exists():
        src.rename(dst)
        update_last_toggled(skill)
```

---

### 启用

```python
def enable(skill):

    src = skill.path / "SKILL.md.disabled"
    dst = skill.path / "SKILL.md"

    if src.exists():
        src.rename(dst)
        update_last_toggled(skill)
```

---

# 十、探索机制（必须）

---

```python
def exploration(skills):

    for s in skills:
        if not is_enabled(s):
            if random.random() < 0.1:
                enable(s)
```

---

👉 防止“被禁用后永远没机会”

---

# 十一、扫描模块

---

## 📄 scanner.py

```python
def scan_all_skills():

    base = Path("~/.agents/skills").expanduser()

    return [
        Skill(name=d.name, path=d)
        for d in base.iterdir()
        if d.is_dir()
    ]
```

---

# 十二、CLI 设计（简洁版）

---

## 命令

---

### 初始化

```bash
agent-skill-manager init
```

---

### 查看统计

```bash
agent-skill-manager stats
```

---

### 优化

```bash
agent-skill-manager optimize
```

---

### 手动控制

```bash
agent-skill-manager enable search_files
agent-skill-manager disable search_files
```

---

# 十三、执行流程（端到端）

---

```text
1. Agent 调用 skill
2. run.sh 执行（wrapper）
3. 记录调用数据

4. 用户运行 optimize

5. 系统：
   - 计算 score
   - 禁用低质量 skill
   - 限制 Top-N

6. 修改 SKILL.md 文件名

7. Agent 重启后生效
```

---

# 十四、关键设计原则（总结）

---

## 🔥 1. 不侵入 Agent

* 不 hook
* 不 proxy

---

## 🔥 2. 控制“可见性”

```text
SKILL.md 是否存在 = 是否进入上下文
```

---

## 🔥 3. 数据驱动优化

```text
调用 → 统计 → 决策 → 生效
```

---

# 十五、参考指令

```text
实现一个 CLI 工具 agent-skill-manager，仅管理 ~/.agents/skills：

1. 每个 skill：
   - 启用：SKILL.md
   - 禁用：SKILL.md.disabled

2. 使用 run.sh wrapper：
   - 记录 skill 调用（success + latency）
   - 过滤空调用和 --help
   - 调用 real.sh

3. 使用 SQLite 存储：
   - skill_name（主键）
   - call_count
   - success_count
   - avg_latency
   - last_called
   - last_toggled

4. optimize：
   - call_count < 5 → 跳过
   - success_rate < 0.3 → 禁用
   - 14 天未调用 → 禁用
   - Top 10 保留，其余禁用

5. 防抖：
   - 24 小时内不重复切换

6. 探索：
   - 10% 概率重新启用 disabled skill

7. CLI：
   - init
   - log
   - stats
   - optimize
   - enable / disable
```

---

# 🔥 最后一句（本质）

> 👉 这个版本的系统，本质是：**用最小复杂度，实现对 Agent 上下文质量的自动优化**
