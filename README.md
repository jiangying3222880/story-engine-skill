> ⚠️ **已归档 · 仅参考**
> 本仓库已停止维护，仅作为历史参考保留。
> 所有能力已融合到 **Novel Engine v1.1**：https://github.com/jiangying3222880/novel-engine
>
> 演进路线：novel-writer-jy v5.4（硬约束）→ novel-writer-pure（Python）→ story-engine-skill v6.0（Guide）→ **Novel Engine v1.1**（当前）
# Story Engine Skill

> 长篇网文写作 Agent Skill — novel-writer-pure 的**活跃配套版本**
> 
> 👉 想用代码看实现？去看 sister project [**novel-writer-pure**](https://github.com/jiangying3222880/novel-writer-pure)（PySide6 桌面应用，参考实现）
> 
> 💡 这是 novel-writer-pure 的**简化版本**，将核心写作引擎提炼为纯 skill 形式

---


## 🌟 Sister Project 关系

| 项目 | 角色 | 活跃度 |
|------|------|--------|
| **story-engine-skill** (本项目) | 方法论 / 产品 | ✅ 活跃（每周迭代） |
| [**novel-writer-pure**](https://github.com/jiangying3222880/novel-writer-pure) | 参考实现 / 代码考古 | 🟡 维护模式（bug fix only） |

**使用建议**：

- 📖 **新手作者** → 从 **本 skill 开始**，5 分钟上手
- 🔧 **想贡献代码** → 看 **novel-writer-pure** 源码，本 skill 的所有 references/ 都标注了出处
- 🤖 **想让 AI 跑这套工作流** → 加载本 skill 到 MiMoCode / Claude Code
- 💻 **想用 GUI 写小说** → 安装 novel-writer-pure（注意：从 v4.0 起为"参考实现"，不再追新功能）

**版本对应**：本 skill v6.0 吸收 novel-writer-pure v4.0 的 Story OS 心智模型（见 [`references/v4_os_references.md`](references/v4_os_references.md)）。

---

## 这是什么

Story Engine Skill 是一个 MiMoCode skill，让 AI Agent 具备长篇网文写作能力。

它是 [novel-writer-pure](https://github.com/jiangying3222880/novel-writer-pure)（PySide6 桌面应用）的**简化版本**，将核心写作引擎提炼为纯 skill 形式，无需安装桌面应用，直接在 MiMoCode / Claude Code 中使用。

| 对比 | novel-writer-pure | story-engine-skill |
|------|-------------------|-------------------|
| 形态 | PySide6 桌面应用 | MiMoCode Skill（Markdown） |
| 数据库 | SQLite | 文件系统（markdown/json） |
| Agent | 8个专职Agent + Orchestrator | 单Agent + 子agent隔离 |
| UI | 完整GUI界面 | CLI对话 |
| 核心能力 | 完整（记忆/压力/Guide/编辑学习等） | 精简（记忆/压力/Guide/反AI味） |
| 适用场景 | 重度用户、完整写作流程 | 快速上手、轻量写作 |

### 从 Pure 继承的核心架构

- **单元中心**：单元是唯一真相源，章节只是视图/打包
- **Guide 系统**：建议+证据+权衡，而非硬规则
- **双时间线**：story_order（因果）≠ present_order（阅读）
- **4级记忆**：L1故事弧 / L2承诺+规则 / L3临时 / L4遗忘
- **叙事压力**：4-zone 自动计算 + Guide 产出
- **反AI味**：扫描→Guide输出（非阻断）

---

## 安装

将 `story-engine-skill/` 目录放到 MiMoCode 的 skills 目录：

```
~/.config/mimocode/skills/story-engine-skill/
├── SKILL.md              # 主文件（Agent 加载）
└── references/           # 详细参考（按需读取）
    ├── story-unit-theory.md    # 单元理论
    ├── data-model.md           # 数据模型
    ├── workflow-steps.md       # 工作流步骤
    ├── genre-guide.md          # 题材指南
    ├── v4_os_references.md     # Story OS 架构
    ├── agent-architecture.md   # 8 Agent 协同架构
    ├── anti-ai-rules.md        # 去 AI 味规则
    ├── bad-vs-good-examples.md # 坏句/好句对照
    ├── scene-templates.md      # 场景模板
    ├── self-review-checklist.md # 自检清单
    ├── long-form-workflow.md   # 网文连载工作流
    ├── subsystems.md           # 子系统文档
    └── voice-blind-test.md     # 角色声音盲读测试
```

---

## 使用

在 MiMoCode 中输入：

```
/story-engine-skill
```

或直接说：

- 「写小说」「开书」「写大纲」
- 「写第X章」「续写」「日更」
- 「改稿」「去AI味」
- 「拆章」「按单元写」

---

## 文件说明

| 文件 | 用途 | 谁读 |
|------|------|------|
| `SKILL.md` | Agent 行为规范（架构/原则/Guide/工作流） | Agent（每次触发） |
| `references/story-unit-theory.md` | 单元理论（Scene-Sequel/双时间线/衔接/断章） | Agent（写单元/拆章时） |
| `references/data-model.md` | 数据模型（单元/段落/章节/因果边） | Agent（建项目时） |
| `references/workflow-steps.md` | 19步详细工作流 | Agent（写作时） |
| `references/genre-guide.md` | 题材写法指南 | Agent（开新书时） |
| `references/v4_os_references.md` | Story OS 架构（事件→状态→信号→决策→提示） | Agent（理解心智模型） |
| `references/agent-architecture.md` | 8 Agent 协同架构详情 | Agent（理解系统设计） |
| `references/anti-ai-rules.md` | 去 AI 味规则（6大检测项） | Agent（Step5反AI味） |
| `references/bad-vs-good-examples.md` | 坏句/好句对照（10个精简版） | Agent（写作参考） |
| `references/scene-templates.md` | 4种场景模板参考 | Agent（场景设计） |
| `references/self-review-checklist.md` | 写完后7问自检清单 | Agent（Step9.5自检） |
| `references/long-form-workflow.md` | 网文连载完整工作流 | Agent（连载规划） |
| `references/subsystems.md` | 子系统详细文档 | Agent（深入理解） |
| `references/voice-blind-test.md` | 角色声音盲读测试 | Agent（Step10声音评估） |

---

## 版本记录

| 版本 | 变更 |
|------|------|
| v6.0 | 吸收 Story OS 心智模型、新增 v4_os_references.md、修复心智 6 问字段歧义 |
| v5.0 | Guide 系统（建议+证据+权衡）、SKILL.md 切分（787行→151行） |
| v4.0 | 单元中心架构、双向同步+变更传播 |
| v3.1 | 整合完整设计文档（双时间线/8种衔接/6种断章） |
| v3.0 | 新增故事单元模式 |
| v2.0 | 整合多技能优势，11步工作流 |
| v1.0 | 原始9步工作流（章节中心） |

---

## 相关项目

- [novel-writer-pure](https://github.com/jiangying3222880/novel-writer-pure) — 完整桌面应用（PySide6 + SQLite）
- [MiMoCode](https://github.com/xiaomi/mimocode) — AI 编程助手

---

## License

MIT
