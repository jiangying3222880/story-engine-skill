# 数据模型参考 — novel-writer-pure-v3.4

完整 DB 表结构 + 关键字段说明，提取自 migration 文件和源码。

---

## 核心业务表

### `projects`

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | `p_xxx` |
| name | TEXT | 书名 |
| author | TEXT | 作者名 |
| genre | TEXT | 主题材（id，如 `dushi`）|
| sub_genres | TEXT | 副题材（中文顿号分隔）|
| platform | TEXT | 平台 |
| word_target | INT | 全书目标字数 |
| words_per_chapter | INT | 每章目标字数 |
| created_at | TEXT | |
| updated_at | TEXT | |

---

### `books`

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | `b_xxx` |
| project_id | TEXT FK | |
| title | TEXT | 书名（分卷名）|
| volume_no | INT | 分卷号 |
| created_at | TEXT | |

---

### `chapters`

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | `c_xxx` |
| book_id | TEXT FK | |
| chapter_no | INT | 章节号 |
| title | TEXT | 章节标题 |
| scene_context | TEXT | 场景上下文（写前注入 prompt）|
| word_count | INT | 字数 |
| created_at | TEXT | |
| updated_at | TEXT | |

---

### `chapter_drafts`

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | |
| chapter_id | TEXT FK | |
| version | INT | 草稿版本号 |
| content | TEXT | 正文内容 |
| is_current | INT | 0/1，是否当前版本 |
| word_count | INT | |
| created_at | TEXT | |

---

### `chapter_outlines`（migration 029）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | |
| chapter_id | TEXT FK | |
| version | TEXT | `A` / `B` / `C` |
| outline | TEXT | 大纲文本 |
| core_events | TEXT | 核心事件 |
| emotion_arc | TEXT | 情感弧线 |
| word_target | INT | 本章目标字数 |
| selected | INT | 0/1，是否选中 |
| created_at | TEXT | |
| UNIQUE(chapter_id, version) | | |

---

## 设定表（setting_service）

### `settings`（key-value blob 存储）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | |
| project_id | TEXT FK | |
| key | TEXT | 设定 key（见下）|
| value_json | TEXT | JSON 值 |
| updated_at | TEXT | |
| UNIQUE(project_id, key) | | |

**合法 key 列表：**
- `worldbuilding` — 世界观（dict：era/regions/rules/powers）
- `characters` — 角色列表（list of dict）
- `anti_rules` — 全文反规则（list of str）
- `hooks` — 伏笔/钩子（list of dict）
- `voice_profiles` — 声音档案（dict: {角色名: 5维}）
- `plot_outline` — 情节大纲
- `chapter_outline` — 章节大纲
- `volume_outline` — 分卷大纲
- `notes` — 笔记

---

## 记忆系统表（L1-L4）

### `memory_entries`（L1-L4 主表）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | |
| project_id | TEXT FK | |
| chapter_id | TEXT FK | 关联章节（NULL=全局）|
| level | TEXT | `L1`/`L2`/`L3`/`L4` |
| category | TEXT | 具体类别（见下）|
| content | TEXT | 记忆内容 |
| importance | INT | 1-10 |
| created_at | TEXT | |

**category 取值：**
- L1：`arc_main`（主线）/ `arc_sub`（副线）/ `arc_char`（角色弧）
- L2：`commitment_active`（活跃承诺）/ `commitment_promise`（待履行承诺）/ `world_rule_power`（力量规则）/ `world_rule_view`（世界观规则）
- L3：`rag_chunk`（RAG 检索片段）
- L4：`faded_detail`（优雅遗忘）

---

### `narrative_pressures`（压力计）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | |
| project_id | TEXT FK | |
| chapter_id | TEXT FK | |
| pressure | INT | 总压力值 |
| active_hooks | INT | 活跃钩子数 |
| open_promises | INT | 待履行承诺数 |
| unresolved_subplots | INT | 未解支线数 |
| zone | TEXT | `green`/`yellow`/`orange`/`red` |
| deadline_chapter | INT | 截止章（可选）|
| created_at | TEXT | |

---

## 风格与声音表

### `author_fingerprints`（L1 作者指纹）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | `af_xxx` |
| user_id | TEXT | 默认 `default` |
| sentence_rhythm | INT | 1-10 |
| dialogue_density | INT | 1-10 |
| description_style | INT | 1-10 |
| emotion_expression | INT | 1-10 |
| paragraph_density | INT | 1-10 |
| language_level | INT | 1-10 |
| source | TEXT | `manual`/`ai_learned`/`hybrid` |
| created_at | TEXT | |
| updated_at | TEXT | |

---

### `book_fingerprints`（L2 作品指纹）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | `bf_xxx` |
| project_id | TEXT FK | |
| genre_tone | INT | 1-10 |
| atmosphere_tendency | INT | 1-10 |
| narrative_complexity | INT | 1-10 |
| pacing_preference | INT | 1-10 |
| source | TEXT | `manual`/`ai_learned`/`hybrid` |
| created_at | TEXT | |
| updated_at | TEXT | |

---

### `voice_profiles`

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | |
| project_id | TEXT FK | |
| character_name | TEXT | 角色名 |
| personality | INT | 1-10 |
| sentence_length | INT | 1-10 |
| tone_words | TEXT | 语气词（`/` 分隔）|
| catchphrases | TEXT | 口头禅（`/` 分隔）|
| metaphor_pref | INT | 1-10 |
| source | TEXT | `manual`/`ai_inferred`/`hybrid` |
| created_at | TEXT | |

---

## 世界观表（worldbuilding.py）

### `world_powers_systems` / `world_locations` / `world_items` / `world_characters` / `world_factions`

共 5 张表，对应 5 类实体。以 `world_characters` 为例：

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | `c_xxx`（kind[0]+uuid）|
| project_id | TEXT FK | |
| name | TEXT | 实体名 |
| description | TEXT | |
| role | TEXT | 主角/配角/敌人 |
| faction_id | TEXT | 所属势力 |
| birth | TEXT | 出身 |
| personality | TEXT | 性格 |
| metadata | TEXT | JSON |
| created_at | TEXT | |

---

### `world_relations`

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | |
| project_id | TEXT FK | |
| src_id | TEXT | 源实体 id |
| src_type | TEXT | 源实体类型 |
| dst_id | TEXT | 目标实体 id |
| dst_type | TEXT | 目标实体类型 |
| relation | TEXT | 关系描述 |
| relation_type | TEXT | 10 种类型之一 |
| intensity | INT | 1-10 |
| valid_from_chapter | INT | 生效章节（可选）|
| valid_to_chapter | INT | 失效章节（可选）|
| metadata | TEXT | JSON |
| created_at | TEXT | |

---

### `world_state_snapshots`（D4 快照）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | |
| project_id | TEXT FK | |
| chapter_id | TEXT FK | |
| entity_name | TEXT | 实体名 |
| entity_kind | TEXT | 实体类型 |
| snapshot_json | TEXT | 状态快照（JSON）|
| created_at | TEXT | |
| UNIQUE(project_id, chapter_id, entity_name) | | |

---

## 人物追踪表

### `character_trackers`（E1）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | |
| project_id | TEXT FK | |
| chapter_id | TEXT FK | |
| character_name | TEXT | 角色名 |
| location | TEXT | 位置 |
| state | TEXT | 状态 |
| power_level | TEXT | 实力 |
| equipment | TEXT | 装备 |
| relationship | TEXT | 关系 |
| updated_at | TEXT | |

**append-only：** 每次 `record()` 新增一行，靠 `ORDER BY chapter_id DESC` 取最新。

---

## 潜文本表

### `scene_subtext_cards`

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | |
| project_id | TEXT FK | |
| chapter_id | TEXT FK | |
| surface_event | TEXT | 表面事件 |
| true_intent | TEXT | 真实意图 |
| lie | TEXT | 嘴上说的 |
| truth | TEXT | 心里想的 |
| emotional | TEXT | 情感基调 |
| pacing | TEXT | 节奏 |
| viewpoint | TEXT | 视角 |
| anti_rules | TEXT | 反规则 |
| foreshadow_callback | TEXT | 呼应伏笔 |
| scene_map | TEXT | 场景地图 |
| physical_anchor | TEXT | 物理锚点 |
| ending_scene_state | TEXT | 结尾状态 |
| notes | TEXT | 备注 |
| created_at | TEXT | |

---

## 一致性检测表

### `consistency_logs`（G5）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | |
| project_id | TEXT FK | |
| chapter_id | TEXT FK | |
| chapter_no | INT | 章号（冗余，加速查询）|
| dimension | TEXT | `character`/`location`/`time`/`item` |
| severity | TEXT | `info`/`warning`/`error` |
| description | TEXT | 矛盾描述 |
| chapter_a | INT | 对比章号 A |
| chapter_b | INT | 对比章号 B（可选）|
| created_at | TEXT | |

---

## 使用统计表

### `usage_records`

| 字段 | 类型 | 说明 |
|------|------|------|
| id | TEXT PK | |
| project_id | TEXT FK | |
| chapter_id | TEXT FK | |
| step | TEXT | `writer`/`critic`/`outline`/`research`... |
| tokens_in | INT | 输入 token |
| tokens_out | INT | 输出 token |
| cost | REAL | 费用（元）|
| model | TEXT | 模型名 |
| created_at | TEXT | |

---

## JSON 文件存储（明文，不落 DB）

### `story_dir/{project_id}/`

```
{project_id}/
├── project.json           # 项目元数据备份
├── world_{project_id}/   # 世界观 JSON 备份
│   ├── powers.json
│   ├── locations.json
│   ├── items.json
│   ├── characters.json
│   └── factions.json
├── drafts/              # 草稿文件（可选）
├── tts/                # TTS 输出
│   ├── chapter_{id}.wav
│   └── chapter_{id}.json  # sidecar 元信息
└── exports/             # 导出文件
```

---

## 知识库文件结构

### `app/knowledge/`

```
app/knowledge/
├── builtin/             # 内置知识包（可读可改）
│   ├── 文风语料/
│   ├── 桥段/
│   ├── 人物人设/
│   ├── 场景描写/
│   └── 框架模板/
├── local/               # 用户知识包
│   └── （同上 5 类）
└── index/               # 运行时缓存
    ├── bm25.pkl        # BM25 索引（pickle）
    ├── vectors.npy      # 向量索引（numpy）
    └── vectors_meta.pkl # 向量元数据
```

---

## 关键枚举值汇总

### PressureZone

- `green`：0-29
- `yellow`：30-69
- `orange`：70-94
- `red`：95+

### Severity（anti_ai + consistency）

- `INFO`：提示级
- `WARN`：警告级
- `BLOCK`：阻断生成（anti_ai 专用）

### 实体类型（worldbuilding）

- `power`：修炼体系
- `location`：地理位置
- `item`：法宝物品
- `character`：人物
- `faction`：势力组织

### 大纲版本

- `A`：平稳线
- `B`：上升线
- `C`：翻转线

### 声音档案来源

- `manual`：手动设置
- `ai_inferred`：AI 推断
- `hybrid`：混合

### 风格指纹来源

- `manual`：手动设置
- `ai_learned`：AI 学习
- `hybrid`：混合

---

*此文档提取自 novel-writer-pure-v3.4 源码与 migration 文件，最后更新：2026-07-05*
