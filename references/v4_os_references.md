# v4.0 Story OS 架构参考

> **来源**：[novel-writer-pure v4.0](https://github.com/jiangying3222880/novel-writer-pure) 的 `story/` 包  
> **目的**：让 Agent 在执行 skill 时，能用 Story OS 的心智模型来组织每次写作  
> **状态**：参考性文档，不要求 skill 实现这些代码，只是改变"思考方式"

---

## 一、为什么 v3.4 → v4.0 是一次架构升级

v3.4 时代，novel-writer-pure 是一个**功能堆叠**的桌面应用：
- 7 步工作流（写作引擎）
- 8 个 Agent 协同（Orchestrator + 7 个 helper）
- L1-L4 记忆、压力计、反 AI 味、风格指纹…

这些功能**各自能跑**，但**没有形成统一的世界观**——当用户问"我现在的故事状态是什么"，没有一个模块能完整回答。

v4.0 引入了 **Story OS** 这个统一抽象：

> **故事世界在每一刻都有一个"完整事实快照"（StoryState），所有模块都是这个快照的"读者"或"注释者"。**

---

## 二、三大构件（skill 应内化的心智模型）

### 2.1 StoryState（故事状态）

**v4 实现**：`story/state/story_state.py` 中的 `@dataclass(frozen=True)`

```python
@dataclass(frozen=True)
class StoryState:
    unit_id: str
    pov: str
    characters: dict[str, CharacterSnapshot]   # 角色快照
    world: WorldSnapshot                       # 世界快照
    hooks: list[HookSnapshot]                  # 钩子快照
    commitments: list[CommitmentSnapshot]      # 承诺快照
    memories: list[str]                        # 记忆文本
    meta: dict                                 # 其他元数据
```

**skill 应用**：Agent 在 Step 1 拼装记忆时，应在脑中构造一个完整的 StoryState 快照：

| StoryState 字段 | skill 文件来源 |
|---------------|---------------|
| `characters` | 角色管理 tab / `setting_service` |
| `world` | 世界观 / `worldbuilding.py` |
| `hooks` | `hooks.md` |
| `commitments` | `memory-l2.txt` |
| `memories` | `memory-l1.txt` + `memory-l2.txt` |
| `meta` | `units/unit-index.md` + `novel-config.json` |

### 2.2 Guide / DecisionSignal（信号）

**v4 实现**：`story/guide/collector.py` 的 `DecisionSignal` dataclass

```python
@dataclass
class DecisionSignal:
    guide_id: str
    source: str        # memory / pressure / anti_ai / consistency / voice
    priority: float    # 0-1，紧急度
    confidence: float  # 0-1，置信度
    advice: str        # 人话建议
    reason: str        # 为什么
    evidence_ids: list # 证据链（段落 UUID）
```

**skill 应用**：与现有 14 步工作流 Step 1（Guide 收集）完全对齐。v4 增加的关键能力是**要求带证据**——每条 Guide 必须能追溯到具体段落。

### 2.3 Strategy（策略）

**v4 实现**：`story/decision/strategy.py` 4 种枚举

```python
class Strategy(Enum):
    DELAY   = "delay"      # 延后（保持张力）
    EXPLODE = "explode"    # 爆发（加速释放）
    RESOLVE = "resolve"    # 收束（解决伏笔）
    DETOUR  = "detour"     # 转向（颠覆预期）
```

**skill 应用（v6.0 引入）**：在 Step 8（精炼提示词）前，增加 **Step 8.6：选策略**。

```
从 5 源 Guide 综合判断本单元应该走哪个方向：
- 压力 ≥ 70 + 钩子 ≥ 3 → EXPLODE
- 钩子 ≥ 1 已熟 → RESOLVE  
- 压力 < 30 且 无紧迫信号 → DETOUR（挖新岔路）
- 否则 → DELAY（保持张力）
```

---

## 三、5 步心智管线

```
┌─────────────────────────────────────────────────────────────┐
│  1. 取状态    StoryState = 当前世界快照                      │
│      ↓                                                      │
│  2. 集信号    5 源 Guide 收集（带证据）                      │
│      ↓                                                      │
│  3. 判冲突    5 对规则检测，冲突只报告不裁决                  │
│      ↓                                                      │
│  4. 定方向    从信号向量选 1 种 Strategy                     │
│      ↓                                                      │
│  5. 编译提示  SUC 4 段式（character/world/hook/tension）     │
└─────────────────────────────────────────────────────────────┘
```

### 3.1 与 skill 14 步的对应

| 心智管线 | skill 工作流 | v4.0 文件 |
|---------|------------|----------|
| 1. 取状态 | Step 1（记忆拼装）| `story/state/state_bridge.py` |
| 2. 集信号 | Step 1（Guide 收集）| `story/guide/collector_v2.py` |
| 3. 判冲突 | Step 8.5（5 对规则）| `story/decision/conflict.py` |
| 4. 定方向 | **Step 8.6（新增）** | `story/decision/strategy.py` |
| 5. 编译提示 | Step 8（精炼提示词）| `story/prompt/suc_builder.py` |

---

## 四、SSOT 原则（Single Source of Truth）

**v4 核心宪法**：

> StoryState 是唯一真相源。UI、Agent、Prompt 都不能存状态。

**违反 SSOT 的反模式**：

| 反模式 | 为什么坏 |
|-------|--------|
| Agent 自己维护一个 "mental state" | 与 StoryState 漂移后无法调和 |
| UI 缓存故事状态 | 改了 DB 但 UI 还显示旧值 |
| Prompt 里嵌入角色硬编码信息 | 与运行时角色状态不一致 |

**skill 应遵守的 SSOT 实践**：

- ✅ 所有状态信息都从 `units/`、`memory-l*.txt`、`hooks.md`、`novel-config.json` 读取
- ❌ 不要让 Agent 假设角色 "已经死了" — 应查 `memory-l1.txt`
- ❌ 不要让 Agent 假设伏笔 "已经回收" — 应查 `hooks.md`

---

## 五、事件溯源（Event Sourcing）

**v4 实现**：`story/events/types.py` 的 `StoryEvent` + `story/events/reducer.py` 的 `reduce()`

```python
@dataclass(frozen=True)
class StoryEvent:
    id: str
    type: str         # character_state / hook_plant / hook_payoff / ...
    payload: dict     # 事件内容
    causality: dict   # 因果关系（谁导致谁）
    timestamp: float

def reduce(state: StoryState, event: StoryEvent) -> StoryState:
    """纯函数：state + event → new_state"""
```

**关键原则**：

- 事件是**事实**，不是命令（"角色 X 知道了秘密" 不是 "请把 X 标记为已知道秘密"）
- 状态是事件的**投影**，可以完全从事件流重建
- 因果关系（Causality）是事件的一部分，不是事后分析

**skill 应用**：

每次写完一个单元，Agent 应在 `unit-XXX.md` 末尾追加事件列表：

```markdown
## 本单元事件（Event Sourcing）

| 时间 | 类型 | 实体 | 旧值 | 新值 | 因果 |
|------|------|------|------|------|------|
| 序章末 | character_state | 林凡 | realm=筑基 | realm=金丹 | caused by 序章事件#3 |
| 序章末 | hook_plant | h001 | — | 师父临终遗言 | caused by 序章事件#1 |
```

这样下一个单元写作时，Agent 可以**重放事件流**来重建 StoryState，而不是凭记忆。

---

## 六、v4.0 已写但 skill 未启用的能力

v4.0 实现了但**尚未接通到产品路径**的模块（参考 [v4 acceptance_checklist](../acceptance_checklist)）：

| 模块 | v4 文件 | 状态 | skill 是否能用 |
|------|---------|------|---------------|
| 因果图服务 | `unit_causal_service.py` | 死代码 | ✅ skill 可用 `unit_causal_edges.md` |
| 情绪曲线分析器 | `emotion_analyzer.py` | 死代码 | ✅ skill Step 12 已实现 |
| review_causality | `orchestrator.py` | 死代码 | ✅ skill Step 11 末尾自查 |
| update_causal_graph | `orchestrator.py` | 死代码 | ✅ skill Step 11 写事件 |
| Story Compiler | `story_compiler.py` | 未集成 | ✅ skill Step 13 双向同步 |
| 单元 UI | `StoryUnitTab` | 注册但点不到 | ✅ skill 默认就是单元视图 |
| 双模式（新/老项目）| `virtual_unit_adapter` | 死代码 | ✅ skill 无此问题 |

**核心洞察**：

> **skill 在很多方面反而比 v4.0 的代码更"完成"**。  
> 这是因为 skill 是规范驱动，v4.0 是代码驱动——规范只要写下来就生效，代码要"接通"才生效。

---

## 七、给 Agent 的实操建议

### 7.1 每次写作前（Step 1 之前）

在脑中构造一个 **StoryState 快照**：

```
[当前状态]
- POV：林凡
- 时间：故事时间第 3 年初
- 地点：青云山·主峰
- 角色状态：林凡(金丹初期/伤)、慕容雪(筑基巅峰/健康)、师父(已故)
- 未回收钩子：h001 师父遗言(序章)、h007 藏剑峰秘道(第2章)
- 压力：橙区（67分）
- L1 故事弧：林凡复仇线推进中
- L2 承诺：林凡承诺查明师父死因（序章）
```

**不要假设**——所有信息应当**实际读取**对应文件。

### 7.2 每次写作后（Step 11）

**两件建议做的事**：

1. **写事件流**（追加到 `unit-XXX.md` 末尾）
2. **更新 StoryState 快照**（追加到 `story_state_snapshot.md` 或 `unit-index.md`）

```
新 StoryState：
- 林凡.realm: 金丹初期 → 金丹中期（闭关突破）
- 新钩子 h012：慕容雪的真实身份（第4章埋设）
- 承诺状态更新：查明师父死因（pending → in_progress）
```

这样下一个单元的 Agent 接手时，有**完整的 StoryState 继承链**。

### 7.3 当收到冲突信号时（Step 8.5）

**永远不要替 AI 裁决**。输出冲突日志即可：

```markdown
⚠️ 冲突信号

A) [pressure] 优先级 0.8：橙区压力过高，建议先收束旧钩子
   证据：hooks.md 中 h001/h007 已超 5 单元未回收
   
B) [voice] 优先级 0.6：慕容雪声音档案显示 "惜字如金"
   建议：当前场景需要慕容雪长篇独白
   
权衡：可由 AI 自主决定。建议方案：
- 方案1（采纳 A）：推迟慕容雪独白到第5单元，先回收 h007
- 方案2（采纳 B）：用动作+短句代替长篇独白，保持声音档案一致
- 方案3（折中）：慕容雪说 3 句短话 + 1 个动作暗示内心，余下在第5单元展开
```

把这种**结构化权衡**作为 prompt 的一部分传给写手 Agent，而不是写手自己猜。

---

## 八、版本对应关系

| skill 版本 | novel-writer-pure 版本 | 主要吸收 |
|----------|----------------------|--------|
| v1.0 | — | 原始 9 步工作流（章节中心） |
| v2.0 | — | 整合多技能优势 |
| v3.0 | v3.4 | 故事单元模式 |
| v3.1 | v3.4 | 双时间线 + 8 种衔接 + 6 种断章 |
| v4.0 | v3.5.1 | 单元中心架构、双向同步 |
| v5.0 | v3.5.2 / v4.0 | Guide 系统 |
| **v6.0（计划）** | **v4.0 完整** | **Story OS 心智模型 + 反向编译** |

---

## 九、参考链接

- [novel-writer-pure v4.0](https://github.com/jiangying3222880/novel-writer-pure) — 完整 PySide6 实现（参考）
- [`story/` 包源码](https://github.com/jiangying3222880/novel-writer-pure/tree/main/story) — v4.0 Story OS 核心
- [v4_0_completion_report.md](https://github.com/jiangying3222880/novel-writer-pure/blob/main/docs/v4_0_completion_report.md) — v4.0 完成报告（自承 Story Compiler 未集成）
- [v4_acceptance_checklist.md](https://github.com/jiangying3222880/novel-writer-pure/blob/main/docs/v4_acceptance_checklist.md) — 外部审计的"假完成陷阱"清单

---

**最后更新**：2026-07-07
