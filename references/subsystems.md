# 子系统详细文档 — novel-writer-pure-v3.4

提取自源码，按流水线阶段组织。每个子系统含：用途、关键数据结构、关键函数签名、与管线的连接、设计决策。

---

## 阶段 A：项目与设定

### A1. `app/core/genre_presets.py` — 题材预设（L0 纯数据）

**用途：** 定义中文网文常用题材标签，供项目创建/设定页 UI 下拉选择，并提供给 `prompt_assembler` 在 writer prompt 中注入题材提示。

**关键常量：**
```python
GENRE_PRESETS = [  # 16 个主题材
    ("xuanhuan", "玄幻", "...", ["升级","热血",...]),
    ("dushi", "都市", "...", ["都市","职场",...]),
    # ...共 16 个
]
SUBGENRE_PRESETS = [...]  # ~80 个副题材标签
PLATFORM_PRESETS = ["起点","番茄","七猫","晋江","纵横","飞卢","刺猬猫","公众号","其他"]
GENRE_WRITING_GUIDES = {  # v3.4 新增，5 大题材写法指导
    "xuanhuan": {"ai_sick_sentences":[...], "writing_tips":[...], "taboos":[...]},
    "dushi": ...,
    "xianxia": ...,
    "xuanyi": ...,
    "qingxiaoshuo": ...,
}
```

**关键函数：**
```python
list_genres() -> List[dict]           # [{id,name,desc,keywords}]
list_subgenre_names() -> List[str]
list_platforms() -> List[str]
genre_to_keywords(genre_str) -> List[str]   # 反查关键词供 prompt 注入
parse_genre_string(s) -> List[str]       # 支持逗号/中文顿号
serialize_genres(genres) -> str           # 用中文顿号分隔
```

**设计决策：** L0 纯数据分层，放在 `app/core/` 避免循环依赖；`services/genre_presets.py` 是兼容 shim。

---

### A2. `app/services/worldbuilding.py` — 世界观存储（D3）

**用途：** 项目世界观的"事实底座"。维护 5 类实体 + 实体间关系的双写存储（SQLite 表 + JSON 文件备份）。

**5 类实体：**
| 类型 | 特有字段 | 表名 |
|------|---------|------|
| power（修炼体系） | level | world_power_systems |
| location（地理位置） | region | world_locations |
| item（法宝物品） | owner, tier | world_items |
| character（人物） | role, faction_id, birth, personality | world_characters |
| faction（势力组织） | — | world_factions |

**10 种关系类型：** emotional(粉红) / benefit(金黄) / hostile(红) / mentor(蓝) / blood(紫) / location(绿) / ownership(橙) / alliance(青) / neutral(灰) / general(蓝紫)

**关键函数：**
```python
create(project_id, kind, name, **kwargs) -> Entity
list_all(project_id, kind) -> List[Entity]
search(project_id, kind, query, top_k=5) -> List[Entity]
add_relation(project_id, src_id, src_type, dst_id, dst_type, relation, ...) -> str
get_for_chapter(project_id, chapter_brief, per_kind_limit=3) -> Dict[str, List[Entity]]
backup_all(project_id) -> Dict[str, int]
restore_from_store(project_id, kind) -> int
```

**设计决策：**
- 双写策略：每次 CRUD 后同步写 JSON 文件（人看 + 物理备份）
- 简单中文分词（`_tokenize`）：单字 + 2 字 bigram，用于 `search` 的 TF 打分
- ID 前缀编码 kind：`f"{kind[0]}_{uuid.uuid4().hex[:8]}"`

**⚠️ 注意：** `get_for_chapter` 已定义但在当前 orchestrator 管道中未被直接调用。Prompt 阶段的世界观上下文走的是 `setting_service` 的 JSON blob，而非本服务的 DB 实体库。DB 实体库主要服务"写后分析"。

---

### A3. `app/services/outline_service.py` — 大纲服务（H1）

**用途：** 章节大纲的 A/B/C 三版本存储与选择。每章最多 3 个版本。

**表模型（`chapter_outlines`）：** `id` / `chapter_id` / `version`(A/B/C) / `outline` / `core_events` / `emotion_arc` / `word_target` / `selected`(0/1) / `created_at`

**关键函数：**
```python
save_outline(chapter_id, version, outline, ...) -> dict   # upsert
select_version(chapter_id, version) -> dict                   # 同章互斥选中
list_outlines(chapter_id) -> List[dict]                     # 按 version 排序
get_selected(chapter_id) -> Optional[dict]                  # 优先返回选中版本
diff_versions(chapter_id) -> dict                           # A/B/C 三栏对齐
```

**管线连接：** `ai_body_gen.py` 的 `_get_chapter_outline()` 调 `list_outlines`，优先返回 `selected` 版本的大纲文本。

---

## 阶段 B：上下文构建

### B1. `app/services/memory.py` + `memory_manager.py` — 记忆系统 L1-L4（E3）

**用途：** L1-L4 四层记忆的 CRUD + 拼装（`assemble_for_writing`）+ 写后处理（`after_writing`）。

**4 层详解：**

| 层级 | 名称 | 类别 | 特性 |
|------|------|------|------|
| L1 | 故事弧 | arc_main / arc_sub / arc_char | 贯穿全书，不随章节变化 |
| L2 | 承诺 + 世界规则 | commitment_active / world_rule | 承诺可回收，规则不可变 |
| L3 | RAG 检索 | rag_chunk | 临时检索片段，写后自动 fade |
| L4 | 优雅遗忘 | faded_detail | 从 L3 转入，保留索引但不入 prompt |

**v4.1 分层增强：**
- protected（永远进 prompt）：L1 全部 + L2 世界规则 + L2 活跃承诺 + 本章出场角色 + 未回收伏笔
- compressible（可压缩）：旧弧线 + 不出场角色 + 已完成承诺 + L3 RAG（仅保留最近 20 条）

**关键函数（`memory_manager.py`）：**
```python
assemble_for_writing(project_id, chapter_id) -> AssembleResult
after_writing(project_id, chapter_id, draft) -> AfterWriteResult
```

**`AssembleResult` 字段：** `full_text`(≤2000 字) / `character_snapshots` / `pressure_zone` / `anti_ai_issues`

---

### B2. `app/services/subtext.py` — 潜文本卡

**用途：** 每章一张，13 个字段覆盖表面事件到潜文本。

**13 字段：**
1. `surface_event` — 表面事件
2. `true_intent` — 真实意图
3. `lie` — 嘴上说的
4. `truth` — 心里想的
5. `emotional` — 情感基调
6. `pacing` — 节奏
7. `viewpoint` — 视角
8. `anti_rules` — 反规则
9. `foreshadow_callback` — 呼应伏笔
10. `scene_map` — 场景地图
11. `physical_anchor` — 物理锚点
12. `ending_scene_state` — 结尾状态
13. `notes` — 备注

**心智 6 问映射：** 见 SKILL.md 主文档 Step 2 说明。

**3 种生成模式：** `ai_auto`（默认）/ `manual`（选模板）/ `closed`（关闭）

**⚠️ 已知问题：** `_load_mindset_from_subtext()` 中 Q2 和 Q3 映射到同一个字段（`physical_anchor`）。Q2 语义是"核心物件"，Q3 语义是"身体本能反应"，应映射到不同字段。

---

### B3. `app/services/character_tracker.py` — 人物 5 维追踪（E1）

**用途：** 为每个 `(project, character, chapter)` 三元组记录 5 维度状态快照，append-only 历史模型。

**5 个维度：**
| 维度 | 字段 | 说明 |
|------|------|------|
| 位置 | `location` | 主角在哪 |
| 状态 | `state` | 身体/精神（伤/疲惫/清醒）|
| 实力 | `power_level` | 境界/战力 |
| 装备 | `equipment` | 当前持有 |
| 关系 | `relationship` | 关键人际关系快照 |

**关键函数：**
```python
record(project_id, chapter_id, character_name, location="", state="", ...) -> TrackerSnapshot
get_latest(project_id, character_name, as_of_chapter=None) -> Optional[TrackerSnapshot]
get_all_latest(project_id) -> Dict[str, TrackerSnapshot]  # 单条 SQL 避免 N+1
diff(project_id, character_name, from_chapter, to_chapter) -> List[DiffEntry]
format_all_latest(project_id) -> str  # 供 prompt 拼装，~200 字
```

**设计决策：**
- append-only 模型天然支持时间轴回溯和 diff
- `as_of_chapter` 语义：取"该章之前最后一条"
- `get_all_latest` 用 INNER JOIN 子查询避免逐角色 N+1 查询

---

### B4. `app/services/voice_profile.py` — 声音档案（G9）

**用途：** 存储"这人说话是啥样"的 5 维声音档案。

**5 个维度：**
| 维度 | 类型 | 范围 | 含义 |
|------|------|------|------|
| personality | int | 1=内敛, 10=张扬 | 性格外向度 |
| sentence_length | int | 1=惜字如金, 10=滔滔不绝 | 句长偏好 |
| tone_words | str | — | 语气词（用 `/` 分隔）|
| catchphrases | str | — | 口头禅（用 `/` 分隔）|
| metaphor_pref | int | 1=不用, 10=善用类比 | 隐喻偏好 |

**3 种来源：** `manual` / `ai_inferred` / `hybrid`

**关键函数：**
```python
get(project_id, character_name) -> VoiceProfile   # 无则返回默认（全 5）
upsert(project_id, character_name, **dims) -> VoiceProfile
to_prompt_block(profile) -> str                 # 转成注入 prompt 的文本块
```

**设计决策：** 默认值兜底（`get()` 无记录时返回全 5 的默认 VoiceProfile），保证 prompt 拼装永远有内容。

---

### B5. `app/services/voice_inferrer.py` — 声音推断（G8）

**用途：** 读某角色前 10 句对话，用 0-token 本地规则自动算出 5 维声音。

**算法：** 纯正则 + Counter 统计，不调 LLM
- `_calc_personality`：决断词频次 → 外向张扬
- `_calc_sentence_length`：平均字数 → 短句/长句
- `_calc_tone_words`：句尾/行内语气词 ≥2 次
- `_calc_catchphrases`：2-4 字短语 ≥2 次，长词优先 + 子串去重
- `_calc_metaphor`：比喻句比例

**关键函数：**
```python
infer(project_id, character_name, sample_size=10) -> InferredVoice
apply_inferred(project_id, character_name, inferred) -> VoiceProfile  # 落库
infer_and_apply(project_id, character_name) -> tuple[InferredVoice, VoiceProfile]
```

**≥3 句才推断**，不足则返回默认。

---

### B6. `app/services/style_fingerprint.py` — 风格指纹双层系统（rev2）

**用途：** 双层风格指纹：L1 作者指纹（跨书迁移）+ L2 作品指纹（随书而定）。

**L1 作者指纹 6 维（跨书不变）：**

| 维度 | 1 端 | 10 端 |
|------|------|-------|
| sentence_rhythm | 短促快节奏 | 流水长句 |
| dialogue_density | 叙述为主 | 对话为主 |
| description_style | 动作驱动 | 氛围描写 |
| emotion_expression | 直说情绪 | 身体暗示 |
| paragraph_density | 密集长段落 | 舒朗短段落 |
| language_level | 口语/网络语 | 文学/书面语 |

**L2 作品指纹 4 维（随题材变）：**

| 维度 | 1 端 | 10 端 |
|------|------|-------|
| genre_tone | 轻快明亮 | 厚重暗沉 |
| atmosphere_tendency | 温情日常 | 紧张压迫 |
| narrative_complexity | 单线简单 | 多线交织 |
| pacing_preference | 快节奏 | 慢热铺垫 |

**关键函数：**
```python
# L1
get_author_fp(user_id="default") -> AuthorFingerprint
upsert_author_fp(user_id, **dims) -> AuthorFingerprint
to_author_prompt_block(fp) -> str

# L2
get_book_fp(project_id) -> BookFingerprint
upsert_book_fp(project_id, **dims) -> BookFingerprint
to_book_prompt_block(fp) -> str
```

**设计决策：** 双层分离是核心创新——L1 跨书迁移（作者笔法不变），L2 随书重置（调性随题材变）。

---

### B7. `app/services/style_learner.py` — 风格学习器（G7 rev2）

**用途：** AI 学项目前 N 章（默认 10）正文，用启发式统计算出 L1 作者指纹 6 维。

**6 维启发式计算（0 token）：**
- `_calc_sentence_rhythm`：平均句长 + 短句占比（非线性分段映射）
- `_calc_dialogue_density`：引号内字符占比 × 20 + 1
- `_calc_description_style`：形容词+环境词 / (动作词+形容词+环境词)
- `_calc_emotion_expression`：身体暗示词 / (直接情绪词+身体暗示词)
- `_calc_paragraph_density`：每千字段落数 / 3 + 1
- `_calc_language_level`：文学词(含成语×2) / (口语词+文学词)

**关键函数：**
```python
learn(project_id, sample_size=10) -> LearnedStyle
apply_learned(project_id, learned) -> AuthorFingerprint
learn_and_apply(project_id) -> tuple[LearnedStyle, AuthorFingerprint]
```

**3 套指纹设计：** A 版学平稳线、B 版学上升线、C 版学翻转线 → 用户选 1 套 → upsert 到 author_fingerprints。

---

### B8. `app/services/style_variant.py` — 风格变体生成器

**用途：** 多版本正文生成的"发散→收敛"算法。

**收敛参数：**
- `INITIAL_SPREAD = 4` — 第 1 轮 ±4
- `MIN_SPREAD = 1` — 最小波动 ±1
- `SPREAD_DECAY = 0.5` — 每轮衰减系数

**发散→收敛两阶段：**
1. 第 1 轮（无 selected_label）：3 个版本各自独立 `base ± random(-spread, spread)`
2. 第 2+ 轮（有 selected_label）：选定版本作为"锚点"只 ±1 微调

**关键函数：**
```python
generate_variants(base: dict, spread=4, selected_label=None) -> List[StyleVariant]
next_spread(current_spread) -> int   # max(1, int(current * 0.5))
```

**不在自动管线中调用**，由 `body_gen_dialog.py` UI 对话框驱动。

---

## 阶段 C：质量管控

### C1. `app/services/anti_ai.py` — 反 AI 味检查器（E2）

**用途：** 完全本地、不调 AI，纯函数式检测中文小说里的"AI 病"。

**9 项检查（6 原项 + 3 新增三遍法）：**

| 检查项 | 枚举名 | 检测内容 |
|--------|---------|---------|
| 句式去重 | SENTENCE_PATTERN | 连续 ≥3 句同句式模板 |
| 对话个性 | DIALOGUE_VOICE | 角色对话是否千人一面 |
| 节奏呼吸 | PACING_BREATH | 一段 ≥4 句全 ≥30 字或全 ≤5 字 |
| 修辞适度 | RHETORIC_MOD | 段落 ≥100 字且修辞词 ≥3 个 |
| 视角一致 | POV_CONSIST | 一/三人称检测 |
| 信息差 | INFO_GAP | 单段"心想/暗想"类 ≥3 处 |
| 去泛化（Pass1） | PASS1_GENERALIZATION | 泛化词["非常","极其",...] |
| 去书面化（Pass2） | PASS2_WRITTEN_STYLE | 4 个书面化正则模式 |
| 回自然感（Pass3） | PASS3_NATURAL | 2 个不自然模式 |

**severity 等级：** `INFO` / `WARN` / `BLOCK`（阻断生成）

**误杀防护（v3.4）：** 对对话内、心理描写、环境描写、文学性表达跳过检查。

**关键函数：**
```python
run_all(text, expected_pov="", enable_three_pass=True) -> List[Issue]
format_report(issues, max_items=20) -> str
```

---

### C2. `app/services/pressure.py` — 叙事压力计

**用途：** 每章记录一条压力值，自动计算 zone（4 区），控制钩子节奏。

**压力计算公式：** `pressure = hooks×5 + promises×8 + subplots×3`

**4 压力区：**
| 区 | 值 | 含义 | 决策 |
|-----|-----|------|------|
| green | 0-29 | 舒适区 | 可开新钩子 |
| yellow | 30-69 | 预警区 | 可以开，但要谨慎 |
| orange | 70-94 | 高压区 | 不建议开新钩子 |
| red | 95+ | 危险区 | 阻断写作，必须收束旧线 |

**关键函数：**
```python
record(project_id, chapter_id, active_hooks=0, ...) -> Pressure
compute_zone(pressure) -> str
can_open_new_hook(pressure_val) -> tuple[bool, str]
rhythm_report(project_id, last_n_chapters=10) -> dict  # v3.4 新增
```

**`rhythm_report` 输出：** 压力分布 + 平均压力 + 钩子密度 + 压力趋势 + 警告 + 建议

---

### C3. `app/services/consistency.py` — 一致性检测（G5）

**用途：** 每章写完跑一次，扫 4 维（人物/地理/时间/物品）文本级矛盾。

**4 维检测：**

| 维度 | 检测方法 | 触发条件 |
|--------|---------|---------|
| character（人物） | 正则抽 2-4 字中文串，累计出现 ≥2 次且未登记 | info |
| location（地理） | 正则抽"在X里/中/上/旁"等，未在地理库登记 | info |
| time（时间） | 扫"次日/明日/昨日"等，同章既出现过去又出现未来 | warning |
| item（物品） | 后缀模式+持有动词+形容词名词，未在物品库登记 | info（最多报 5 个）|

**与 D4（world_sync）互补：** D4 比 DB 状态（5 维度跳变），C3 比正文文本（实体名/地点/时间词/物品后缀）。

**关键函数：**
```python
check_project(project_id, write_log=True) -> dict
list_logs(project_id, dimension=None, severity=None) -> List[dict]
```

---

## 阶段 D：世界状态追踪

### D1. `app/services/world_sync.py` — 世界同步（D4）

**用途：** 章节写完后扫正文提取出现的实体，记快照到 `world_state_snapshots`、给 `character_trackers` 加出现记录。

**0 token 设计：** 完全靠正则扫实体名（从 DB 取已知实体名列表，按长度降序匹配防短名误匹配）。

**关键函数：**
```python
sync_after_chapter(project_id, chapter_id, chapter_no, draft) -> SyncResult
detect_contradictions(project_id, chapter_id, chapter_no, draft) -> List[Contradiction]
```

**`SyncResult` 包含：** `entities_mentioned` / `snapshots_recorded` / `characters_updated` / `new_relations_hints`

**设计决策：** 关系提示不自动写入，只产出 hints 列表，需用户手动确认。

---

### D2. `app/services/world_observer.py` — 世界观察器（G10）

**用途：** 世界状态的"读 + 聚合 + 导出"层。基于 `world_state_snapshots` + `character_trackers` 做纯 SQL 查询。

**关键数据结构：**
- `EntityHistory`：实体全章节出现记录
- `ChapterChange`：单章变化（新出现/回归/消失）
- `StateSnapshot`：单章完整快照
- `StateDrift`：状态漂移（absent/incomplete/stale_location）
- `GraphData`：实体图谱（供插件）

**关键函数：**
```python
observe_chapter(project_id, chapter_id, chapter_no, draft) -> dict
get_entity_history(project_id, entity_name) -> Optional[EntityHistory]
get_relations_graph(project_id, chapter_no=None) -> GraphData  # 注入 prompt
list_drifted_entities(project_id, threshold_chapters=5) -> List[StateDrift]
```

**prompt 注入：** `prompt_assembler.py` 调 `get_relations_graph()` 把当前章之前的实体共现图谱注入写作 prompt。

---

## 阶段 E：知识库与 RAG

### E1. `app/knowledge/` — 知识库系统

**用途：** BM25 + 向量混合检索，本地运行，0 token 费用。

**目录结构：**
```
app/knowledge/
├── __init__.py      # 目录管理 + 文档扫描
├── bm25.py          # BM25 检索引擎（k1=1.5, b=0.75）
├── vector_db.py     # 向量检索引擎（TF-IDF 兜底）
├── finder.py        # 混合检索融合
└── importer.py     # 知识导入
```

**5 类知识包：** 文风语料 / 桥段 / 人物人设 / 场景描写 / 框架模板

**检索范围（A1.7 拍板）：** 仅"文风语料"和"桥段"两类进 RAG，其余只供浏览。

**混合检索融合算法：**
1. BM25 分数 → min-max 归一化到 [0,1]
2. Vector 余弦 [-1,1] → 映射 [0,1]：`(score+1)/2`
3. `weighted_sum = 0.5 * bm25_norm + 0.5 * vector_norm`
4. 降序取 top_k

**关键函数：**
```python
# 面向用户（knowledge_service.py）
search(query, dimension, top_k=5) -> List[KnowledgeHit]
extract_for_prompt(query, max_total_chars=300) -> str

# 底层（finder.py）
finder.search(query, top_k=5, genre, category, source) -> List[HybridHit]
```

**设计决策：**
- 三层目录：`builtin`（内置可读可改）/ `local`（用户增减改）/ `index`（运行时缓存）
- 明文 MD 存储：不存 DB，避免 schema 膨胀
- 降级链：HybridFinder 失败 → 纯 BM25 → 关键词 count 兜底

---

## 阶段 F：产出与导出

### F1. `app/services/exporter.py` — 导出系统（M9-B）

**用途：** 支持 4 种格式导出 + PIL 模板封面生成。

**4 种格式：**
- **Markdown**：带目录锚点跳链
- **TXT**：纯文本，用 `─`/`=` 分隔
- **EPUB**：EPUB 3.0 最小实现（zip + xhtml），不依赖 `ebooklib`
- **DOCX**：极简 DOCX（zip + xml），不依赖 `python-docx`

**5 种封面模板：** default / minimal / wuxia / romance / scifi

**关键函数：**
```python
exporter = BookExporter(project_id, book_id)
result = exporter.export(format="epub", output_path, with_cover=True)
```

**设计决策：** Protocol 接口（`FormatExporter`），4 个 Exporter 都符合鸭子类型，加新格式只需加一个类 + 注册一行。

---

### F2. `app/services/tts_edge.py` — TTS 语音（H7）

**用途：** 章节转语音（原插件已固化）。mock 模式生成 .wav 占位文件，真实模式调 edge-tts。

**关键函数：**
```python
plugin = TTSEdgePlugin()
result = plugin.synthesize_chapter(chapter_id, voice="zh-CN-XiaoxiaoNeural", engine="edge")
```

**落盘路径：** `{project_dir}/tts/chapter_{id}.wav` + `.json` sidecar

---

### F3. `app/services/usage_analytics.py` — 用量统计（H8）

**用途：** 项目使用统计/周报/趋势。统计累计章节数、LLM 调用次数、tokens、cost。

**关键函数：**
```python
plugin = UsageAnalyticsPlugin()
summary = plugin.summary(project_id)
weekly = plugin.weekly_report(project_id, days=7)
breakdown = plugin.cost_breakdown(project_id)  # 按 step 拆 cost
```

---

## 阶段 G：Agent 体系

### G1. Orchestrator（将军）

`app/agents/orchestrator.py` — 总调度器，持有 8 个 Agent 实例，按 9 步编排调度。

### G2-G8. 专职 Agent

| Agent | 文件 | 职责 |
|-------|------|------|
| MemoryKeeper | `helpers/memory_keeper.py` | Step 1，记忆拼装 |
| ContextBuilder | `helpers/context_builder.py` | Step 2，上下文构建 |
| Researcher | `helpers/researcher.py` | Step 3，资料研究 |
| PressureWatcher | `helpers/pressure_watcher.py` | Step 4，压力决策 |
| Retriever | `helpers/retriever.py` | Step 5，RAG 检索 |
| StoryTeller | `helpers/storyteller.py` | Step 7，执行写作 |
| Editor | `helpers/editor.py` | Step 8，6 维评分 |
| Critic | `helpers/critic.py` | Step 8，风格偏移检测 |

---

## 完整管线连接图

```
[项目创建] genre_presets → UI 下拉选择题材
     │
     ▼
[写作前] memory_manager.assemble_for_writing()
     ├─ memory (L1-L4 记忆)
     ├─ pressure (压力区段)
     ├─ anti_ai_tips (静态提示注入 prompt)
     └─ knowledge_service/finder.extract_for_prompt() ─→ RAG 文风+桥段(~200字)
     │
     ▼
[Prompt 拼装] prompt_assembler
     ├─ genre_presets.genre_to_keywords() → 题材关键词
     ├─ GENRE_WRITING_GUIDES → AI 病句正反例+写法要点+禁忌
     ├─ style_fingerprint → 风格指纹
     └─ 拼成 system/user prompt
     │
     ▼
[AI 生成] ai_body_gen / router.real_client → LLM 调用 → usage_records 记录
     │
     ▼
[写作后] memory_manager.after_writing()
     ├─ anti_ai.run_all(draft) → 9 项检查
     ├─ pressure.record() → 更新压力
     └─ character_tracker → 更新角色
     │
     ▼
[落库 Step 9] orchestrator._dispatch_persist:
     ├─ chapter_service.create_draft (存正文)
     ├─ world_sync.sync_after_chapter → 写 world_state_snapshots + character_trackers
     └─ consistency.check_project → 写 consistency_logs
     │
     ▼
[产出] exporter.export() → EPUB/DOCX/MD/TXT + 封面
     tts_edge.synthesize_chapter() → 章节语音
     usage_analytics.summary() → 使用统计/周报
```

---

*此文档提取自 novel-writer-pure-v3.4 源码，最后更新：2026-07-05*
