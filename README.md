# AI Context System

帮助 AI 快速理解项目上下文的管理系统。解决 AI 编程中的核心痛点：当 session 结束后，AI 会忘记整个项目的情况，导致重复理解、上下文冗余。

## 核心理念

**文档即代码，代码即文档** — 两者必须完全统一。通过分层的 context 文件和 Agent 团队协作，让 AI 能够按需导航、渐进式理解项目，并确保知识持续同步。

## 系统架构

```
project-root/
├── CLAUDE.md                     ← 项目级：AI 指令 + 项目 context + 全局经验/决策
├── .ai-context/
│   └── discussions/              ← 细粒度讨论记录
├── .claude/
│   ├── agents/                   ← Agent 定义
│   │   ├── context-keeper.md     ← 固定角色：知识同步守护者
│   │   └── {自定义角色}.md
│   └── skills/
│       └── agent-team-run/       ← 通用编排 skill
│           └── SKILL.md
├── src/
│   ├── CLAUDE.md                 ← 目录级 context（含模块经验/决策）
│   └── services/
│       ├── CLAUDE.md             ← 目录级 context（含模块经验/决策）
│       └── auth_service.py       ← 文件头部 @ai-context 注释
```

## 三层 Context + 分布式知识

| 层级 | 文件 | 内容 |
|------|------|------|
| 项目级 | 根目录 `CLAUDE.md` | AI 指令、项目 context、**全局**经验教训/设计决策 |
| 目录级 | 各目录 `CLAUDE.md` | Path、Purpose、Structure、**模块级**经验教训/设计决策 |
| 文件级 | `@ai-context` 注释 | @path、@purpose、@provides、@internal |

**v0.3 核心变化**：经验教训和设计决策不再集中在根目录，而是分层存储在对应模块的 CLAUDE.md 中。根目录只保留真正项目级的内容。

## Agent 团队

| 角色 | 类型 | 说明 |
|------|------|------|
| Context Keeper | 固定 | 每次开发流程的最后一环，确保文档与代码同步 |
| 自定义角色 | 可选 | 根据项目特点在 init 时讨论确定（如 Planner、Developer 等） |

### 阅读链路（所有 Agent 必须遵守）

修改任何文件前，按以下顺序阅读：

1. 目标目录的 CLAUDE.md — 理解模块职责、经验教训、设计决策
2. 目标文件的 @ai-context 头部 — 理解文件接口和依赖
3. 如有 discussions 链接 — 评估是否需要阅读详情

## 可用 Skill

| Skill | 描述 |
|-------|------|
| `ai-context-init` | 为项目初始化完整的 AI 协作体系（Context + Agent 团队 + 编排 Skill） |

### 使用方式

```
使用 ai-context-init 初始化项目
```

AI 会通过讨论式初始化：检测项目状态 → 讨论项目信息 → 配置 Agent 团队 → 生成所有文件 → 输出使用指南。

新项目和已有项目都使用同一个 init skill。

## 核心原则

1. **文档即代码，代码即文档** — 两者必须完全统一
2. **知识跟着代码走** — 经验教训和设计决策记录在对应模块的 CLAUDE.md 里
3. **先阅读，后行动** — 修改文件前必须沿着阅读链路读取相关说明
4. **Context Keeper 守护** — 每次开发流程的最后一环，确保知识不丢失
5. **按需递归导航** — AI 不一次性加载所有信息

## 版本

当前版本：**v0.3.0**

### 版本历史

- v0.3.0 — 单 skill 架构 + 分布式知识存储 + Agent 团队协作
- v0.2.1 — 多 skill 架构（init/migrate/upgrade/shared）
- v0.1.0 — 初始概念验证

## License

MIT
