# 数据模型

## 单元段落存储

```
unit_paragraphs:
  id: 段落ID
  unit_id: 所属单元ID
  para_index: 段落序号（在单元内的位置）
  content: 段落正文
  created_at: 创建时间
  updated_at: 更新时间
```

## 单元元数据

```
story_units:
  id: 单元ID
  title: 单元标题
  unit_type: 单元类型（battle/romance/reveal/...）
  story_order: 故事时间顺序
  present_order: 呈现时间顺序
  status: 状态（draft/writing/completed/split）
  synopsis: 单元简介
  emotion_basis: 情绪基调
  transition_type: 衔接类型
  transition_text: 衔接文本
  pov_character: 视角角色
  timeline_label: 时间线标签
  entry_characters: 入口角色状态（JSON）
  exit_characters: 出口角色状态（JSON）
  hooks_planted: 本单元埋设的伏笔（JSON）
  hooks_paid: 本单元回收的伏笔（JSON）
```

## 章节视图

```
chapters:
  id: 章节ID
  title: 章节标题
  unit_ids: 包含的单元ID列表（JSON）
  para_range: 段落范围（JSON，如 [{"unit_id":"u1","start":1,"end":10}]）
  chapter_hook: 章末钩子
  pressure_zone: 压力区间
  word_count: 字数（从单元段落聚合）
```

## 因果边

```
unit_causal_edges:
  from_unit_id: 因单元
  to_unit_id: 果单元
  edge_type: 边类型（direct/setup_payoff/character_change/...）
  description: 因果关系描述
  strength: 因果强度 0-1
```
