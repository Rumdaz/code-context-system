---
name: ai-context-init
description: 为新项目初始化 AI Context 管理系统 v0.2.1。当用户想要设置 ai-context、说"初始化 ai-context"、"setup ai-context"，或想为新项目创建 AI 友好的上下文管理时使用此 skill。采用讨论式初始化，与用户协商后再决定项目结构。
---

# AI Context Init

为新项目初始化 AI Context 管理系统 v0.2.1。

## 前置步骤

请先阅读共享模板以了解格式规范：
- `skills/ai-context-shared/references/ai-instructions-template.md` — AI 指令模板
- `skills/ai-context-shared/references/claude-md-format.md` — CLAUDE.md 格式规范

## 概述

此 skill 通过**讨论式初始化**为新项目设置 AI Context System，创建：
- 根目录 `CLAUDE.md`（版本、语言、AI 指令、项目 context、经验教训、设计决策）
- 各子目录的 `CLAUDE.md`
- `.ai-context/discussions/` 目录（细粒度记录）
- Git 仓库（可选）
- 版本跟踪以支持未来升级

## 工作流程

### 第一步：选择语言

询问用户偏好的输出语言：
- 中文 (zh-CN)
- English (en)
- 其他

**注意**：如果用户用中文发起对话，默认使用中文；英文同理。可直接确认而非询问。

语言设置影响所有 ai-context 内容：AI 指令、项目描述、目录说明、代码文件头部的 @ai-context、经验教训、设计决策。

### 第二步：了解项目基本信息

轻量询问：
1. **项目名称** — 项目标识符
2. **项目方向** — 大致想做什么（一两句话即可，不需要详细）

### 第三步：讨论式规划（核心）

**不要让用户填表！** 根据用户情况自适应：

#### 情况 A：用户有明确想法
用户主导，AI 辅助：
- 听用户描述技术栈、架构偏好
- 补充遗漏的部分
- 确认理解是否正确

#### 情况 B：用户只有灵感
AI 主导，用户确认：
- AI 根据项目方向推荐技术栈（说明理由）
- AI 建议目录结构
- AI 解释每个选择的考量
- 用户可以接受、修改或提问

#### 讨论要点
- 技术栈（语言、框架、数据库等）
- 目录结构
- 入口点
- 有什么待定事项（可以后续决定的）

#### 达成共识
讨论后总结确认，例如：
- "我们决定用 Python + FastAPI + PostgreSQL"
- "目录结构：src/api、src/services、src/models、tests"
- "待定：是否需要消息队列，后续再决定"

### 第四步：检查并初始化 Git

1. 检查项目目录是否已有 `.git`
2. 如果没有，询问用户是否需要初始化 Git 仓库
3. 用户确认后执行 `git init`

### 第五步：生成文件

确认后生成以下文件：

#### 根目录 CLAUDE.md 模板

```markdown
---
ai-context-version: 0.2.1
language: {LANGUAGE}
---

# AI 指令

## 核心原则
1. **先阅读，后行动** — 修改任何文件前，必须先阅读该文件及其所在目录的 CLAUDE.md
2. **保持 Context 同步** — 修改代码后，同步更新相关的 CLAUDE.md 和 @ai-context
3. **遵循项目规范** — 代码风格、命名规则、目录结构必须与现有代码保持一致

## 跨 Session 规则
1. **新 session 开始时**，先阅读本文件的「经验教训」和「设计决策」section
2. **遇到问题时**，先搜索「经验教训」看是否有类似案例
3. **做出重要决策时**，记录到「设计决策」section
4. **解决了复杂问题时**，记录到「经验教训」section

## 文件操作规则
- 创建新文件前：阅读目标目录的 CLAUDE.md，理解该目录的职责
- 修改文件前：阅读文件头部的 @ai-context（如有）或 .ai-context/files.yaml
- 删除文件前：确认没有其他模块依赖该文件（检查 @internal 引用）

## Context 层级
1. **项目级**：根目录 CLAUDE.md — 整体架构、规范、经验教训、设计决策
2. **目录级**：各目录 CLAUDE.md — 模块职责和内部结构
3. **文件级**：@ai-context 注释或 .ai-context/files.yaml — 具体文件的接口说明

## 已启用插件

（暂无，使用 `ai-context-plugin` 管理插件）

---

# @ai-context: project-root

## Path
/

## Purpose
{PROJECT_DESCRIPTION}

## Tech Stack
{TECH_STACK}

## Structure
{STRUCTURE}

## Entry Points
{ENTRY_POINTS}

---

# 经验教训

（暂无，遇到问题并解决后记录在此）

---

# 设计决策

### {DATE}: 项目初始化
- **决定**：{TECH_DECISIONS}
- **原因**：{DECISION_REASONS}
- **详细**：→ .ai-context/discussions/{DATE}-project-init.md（如有详细讨论）

### {DATE}: 待定事项
- **待定**：{PENDING_ITEMS}
- **原因**：后续根据实际需求决定
```

#### 子目录 CLAUDE.md 模板

```markdown
---
ai-context-version: 0.2.1
---

# @ai-context: {DIR_NAME}/

## Path
{FULL_PATH}

## Purpose
{PURPOSE}

## Structure
{STRUCTURE}

## Internal Dependencies
{DEPENDENCIES}
```

### 第六步：确认并写入

1. 展示将创建的文件列表
2. 用户确认后写入磁盘
3. 创建 `.ai-context/discussions/` 目录
4. 如果初始化了 Git，询问是否进行首次提交
5. 提示用户：
   - 后续可用 `ai-context-plugin` 添加插件
   - 新建代码文件时记得添加 `@ai-context` 头部
   - 遇到问题解决后记录到「经验教训」
   - 做出重要决策后记录到「设计决策」

## 文件级 Context 模板

新建代码文件时，在文件开头添加（语言跟随项目设置）：

**Python:**
```python
# @ai-context-start
# @path: {FULL_PATH}
# @purpose: {ONE_LINE_DESCRIPTION}
#
# @provides:
#   - {function_name}({params}) -> {return_type}
#     {description}
#
# @internal:
#   - {module.path}: {why_needed}
#
# @ai-context-end
```

**JavaScript/TypeScript:**
```javascript
// @ai-context-start
// @path: {FULL_PATH}
// @purpose: {ONE_LINE_DESCRIPTION}
//
// @provides:
//   - {function_name}({params}): {return_type}
//     {description}
//
// @internal:
//   - {module.path}: {why_needed}
//
// @ai-context-end
```

**Go:**
```go
// @ai-context-start
// @path: {FULL_PATH}
// @purpose: {ONE_LINE_DESCRIPTION}
//
// @provides:
//   - {FunctionName}({params}) {return_type}
//     {description}
//
// @internal:
//   - {package.path}: {why_needed}
//
// @ai-context-end
```

## 细粒度记录（.ai-context/discussions/）

如果初始化过程中有较长的讨论，将详细内容保存到 `.ai-context/discussions/` 目录：

```
.ai-context/
└── discussions/
    └── 2025-01-29-project-init.md
```

在 CLAUDE.md 的设计决策中添加链接：
```markdown
- **详细**：→ .ai-context/discussions/2025-01-29-project-init.md
```

## 重要说明

1. **讨论优先** — 不急于生成，先和用户讨论清楚
2. **自适应** — 用户有想法则用户主导，用户只有灵感则 AI 主导
3. **经验教训优先** — 放在设计决策之前，方便快速扫描踩过的坑
4. **记录精简** — 粗粒度记录保持简洁，详细内容链接到 discussions 目录
5. **语言一致** — 所有内容跟随用户选择的语言
6. **不选插件** — 插件管理交给 `ai-context-plugin`
7. **路径完整** — 所有 @path 使用从项目根目录开始的完整路径
8. **Git 可选** — 检查并询问是否初始化 Git
