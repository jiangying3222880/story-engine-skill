# 8 Agent 协同架构详情

提取自 `novel-writer-pure-v3.4` 的 `app/agents/` 模块。

---

## 架构总览

```
用户操作（开始生成）
       │
       ▼
Orchestrator.run_chapter()  ← 将军，调度一切
       │
       ├─ 1. MemoryKeeper    → L1-L4 记忆拼装  → MEMORY Report
       ├─ 2. ContextBuilder   → 0-token 上下文  → CONTEXT Report
       ├─ 3. Researcher       → 资料研究        → RESEARCH Report
       ├─ 4. PressureWatcher  → 叙事压力决策    → PRESSURE Report
       ├─ 5. Retriever        → RAG 知识检索    → RETRIEVE Report
       ├─ 6. _refine()        → 合并 5 份 Report 成精炼提示
       ├─ 7. StoryTeller      → 写作            → WRITE Report
       ├─ 8. Editor + Critic  → 评估门控（<60 分 → 改稿 loop）
       └─ 9. _dispatch_persist → 落库
```

---

## 核心数据类

### Report

所有 Agent 之间通过 Report 通讯，Agent 之间不直接互通。

```python
@dataclass
class Report:
    agent_id: str        # 产出 Agent 的 ID
    agent_role: str      # Agent 角色（writer/editor/critic/...）
    kind: ReportKind     # 报告类型（MEMORY/CONTEXT/RESEARCH/...）
    ok: bool             # 是否成功
    data: dict           # 产出数据
    task_id: str         # 任务 ID
    error: str           # 错误信息（ok=False 时）
    suggestions: list    # 建议
```

### ReportKind 枚举

| 值 | 说明 | 产出 Agent |
|----|------|-----------|
| MEMORY | 记忆拼装 | MemoryKeeper |
| CONTEXT | 格式化上下文 | ContextBuilder |
| RESEARCH | 资料研究 | Researcher |
| PRESSURE | 压力决策 | PressureWatcher |
| RETRIEVE | RAG 检索 | Retriever |
| WRITE | 章节正文 | StoryTeller |
| EDIT | 编辑评分 | Editor |
| CRITIC | 风格一致性 | Critic |
| PERSIST | 落库 | Orchestrator |

---

## 各 Agent 详解

### 1. MemoryKeeper

**职责：** 调用 `memory_manager.assemble_for_writing()` 拼装 L1-L4 记忆

**输入：** project_id, chapter_id

**输出 Report.data：**
- `text`: 记忆文本（max 2000 字）
- `zone`: 压力区（green/yellow/orange/red）
- `can_open_hook`: 是否可开新钩子

**四层记忆：**
| 层级 | 常量 | 内容 | 生命周期 |
|------|------|------|----------|
| L1 | L1_ARC | 故事弧（全局主线） | 跨章节持久 |
| L2 | L2_COMMITMENT / L2_WORLD_RULE | 承诺 + 世界规则 | 跨章节持久 |
| L3 | L3_RAG | RAG 检索片段 | 按需检索 |
| L4 | L4_FADE | 优雅遗忘（远章节淡化） | 自动衰减 |

### 2. ContextBuilder

**职责：** 0 token 格式化项目设定（不做 AI 调用）

**输入：** project_id, chapter_id

**输出 Report.data：**
- `world_text`: 世界观（~600字）
- `chars_text`: 角色列表（~400字）
- `hooks_text`: 伏笔列表（~300字）
- `voice_text`: 声音档案（~200字）
- `mindset_text`: 心智 6 问
- `fingerprint_text`: 风格指纹指令
- `genre_guide_text`: 题材写法指南
- `genre_keywords_text`: 风格关键词
- `ctx_formatted`: 合并版本（max 2400 字）

**数据来源：**
| 字段 | 来源 |
|------|------|
| 世界观 | `setting_service.get_setting(pid, "worldbuilding")` |
| 角色 | `setting_service.get_setting(pid, "characters")` |
| 伏笔 | `setting_service.get_setting(pid, "hooks")` |
| 声音 | `setting_service.get_setting(pid, "voice_profiles")` |
| 心智 6 问 | subtext card |
| 风格指纹 | `style_fingerprint` L1+L2 |
| 题材 | `project_service.get(pid)` + `genre_presets` |

### 3. Researcher

**职责：** 按题材+章节检索历史/题材资料

**输入：** project_id, chapter_id

**输出 Report.data：**
- `snippets`: 资料片段（~400字）
- `topics`: 检索关键词

**实现：** 调用 `knowledge.finder.extract_for_prompt()`

### 4. PressureWatcher

**职责：** 基于记忆 pressure zone 做叙事压力决策

**输入：** project_id, chapter_id, extra={"memory_zone": "green"}

**输出 Report.data：**
- `zone`: 压力区
- `pressure`: 压力值（0-100）
- `can_open_hook`: 是否可开新钩子
- `anti_rules_text`: 反规则文本（来自 setting_service anti_rules）

### 5. Retriever

**职责：** RAG 检索文风语料和桥段

**输入：** project_id, chapter_id

**输出 Report.data：**
- `snippets`: 检索片段（~200字）

### 6. StoryTeller（写手/士兵）

**职责：** 拿到精炼提示后写章节正文

**设计原则：** 士兵只看精炼版，不知道其他 Agent 的内部数据。防止信息过载。

**System Prompt：**
```
你是一位追求"真人感"的小说作者。拿到精炼的写作提示后，在心里钉死后动笔。

写作铁律（违反任何一条都不合格）：
1. 写了画面就不用写结论
2. 本场情绪基调要一致
3. 做出来了就不必再说"我在做这个"
4. 事件的冲击力要体现在角色反应上
5. 不解释
6. 不凑数

篇幅：2500-3500 字。只输出章节正文。
```

**AI 调用参数：** temperature=0.7, max_tokens=4096, task="write"

**降级：** AI 失败时返回 mock 段落

### 7. Editor（编辑）

**职责：** 6 维评分

**评分维度：** plot / character / writing / rhythm / style / foreshadow（每维 0-20）

**输出 Report.data：**
- `score`: 0-100
- `issues`: 问题列表
- `summary`: 评估摘要

### 8. Critic（批评家）

**职责：** 比对生成文本 vs L1 作者指纹，检测风格跑偏

**输出 Report.data：**
- `score`: 一致性得分
- `style_notes`: 风格调整建议

---

## Orchestrator 精炼逻辑

`_refine()` 按以下顺序拼接：

```
1. ctx_formatted（上下文，max 2400）   ← ContextBuilder
2. [记忆 L1-L4] + mem_text（max 2000） ← MemoryKeeper
3. [历史/题材资料] + snippets（400）   ← Researcher
4. [叙事压力] + zone + hook 决策       ← PressureWatcher
5. [反规则] + anti_rules_text          ← PressureWatcher
6. [文风+桥段参考] + snippets（600）   ← Retriever
7. [追读率调剧情] (可选)               ← retention 参数
8. [写作铁律 6 条]                      ← 常量
```

返回：refined_prompt（一份文本，StoryTeller 只看这个）

---

## 评估门控改稿循环

```
StoryTeller 产出 → Editor 评分 + Critic 风格检查
                            │
                   ┌──── score ≥ 60? ────┐
                   │ YES                  │ NO
                   ▼                      ▼
              进入落库            构建 feedback prompt
                                        │
                                  StoryTeller 改稿
                                        │
                                  revision_count++
                                        │
                                  ┌─ count < 2? ─┐
                                  │ YES           │ NO
                                  ▼               ▼
                            重新评估          强制落库（带警告）
```

**改稿 feedback prompt 构成：**
- Editor 检测到的 issues（前 5 个）
- Critic 的风格偏离 notes

---

## 落库操作

```python
_dispatch_persist():
    1. chapter_service.create_draft(chapter_id, content)
    2. chapter_service.set_current_draft(chapter_id, draft_id)
    3. world_sync.sync_after_chapter(project_id, chapter_id, chapter_no, content)
    4. consistency.check_project(project_id, write_log=True)
```
