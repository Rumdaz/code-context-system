---
name: ai-context-init
description: 为新项目初始化 AI Context 管理系统 v0.2.0。当用户想要设置 ai-context、说"初始化 ai-context"、"setup ai-context"，或想为新项目创建 AI 友好的上下文管理时使用此 skill。采用讨论式初始化，与用户协商后再决定项目结构。
---

# AI Context Init

为新项目初始化 AI Context 管理系统 v0.2.0。

## 前置步骤

请先阅读共享模板以了解格式规范：
- `skills/ai-context-shared/references/ai-instructions-template.md` — AI 指令模板
- `skills/ai-context-shared/references/claude-md-format.md` — CLAUDE.md 格式规范

## 概述

此 skill 通过**讨论式初始化**为新项目设置 AI Context System，创建：
- 根目录 `CLAUDE.md`（版本、语言、AI 指令、项目 context、讨论记录）
- 各子目录的 `CLAUDE.md`
- Git 仓库（可选）
- 版本跟踪以支持未来升级

## 工作流程

### 第一步：选择语言

询问用户偏好的输出语言：
- 中文 (zh-CN)
- English (en)
- 其他

**注意**：如果用户用中文发起对话，默认使用中文；英文同理。可直接确认而非询问。

语言设置影响所有 ai-context 内容：AI 指令、项目描述、目录说明、代码文件头部的 @ai-context、讨论记录。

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
ai-context-version: 0.2.0
language: {LANGUAGE}
---

# AI 指令

## 核心规则

### 如何理解这个项目
1. 本项目使用 AI Context System 管理上下文
2. 每个目录包含 `CLAUDE.md` 描述其结构和职责
3. 每个代码文件头部包含 `@ai-context-start` 到 `@ai-context-end` 的元信息块

### 如何导航
1. 了解某个目录：读取该目录的 `CLAUDE.md`
2. 了解某个文件：读取文件头部的 `@ai-context` 块
3. 向上回溯：通过 Path 字段找到父目录
4. 向下/横向：通过 Structure 和 Internal Dependencies 导航

### 修改代码时的同步规则
1. 新增文件：必须添加 `@ai-context` 头部信息
2. 修改对外接口：必须同步更新该文件的 `@provides`
3. 新增/删除文件：必须更新所在目录 `CLAUDE.md` 的 Structure
4. 新增内部依赖：必须更新该文件的 `@internal`
5. 检查是否需要更新父级目录的描述

### 禁止事项
1. 不得在 ai-context 中添加变更历史（用 git）
2. 不得记录"被谁依赖"（只记录"依赖谁"）
3. 不得省略 @path 字段
4. 不得让 ai-context 与代码不一致

## 已启用插件

（暂无，使用 `ai-context-plugin` 管理插件）

---

# @ai-context: project-root

## Project
{PROJECT_NAME}

## Description
{PROJECT_DESCRIPTION}

## Tech Stack
{TECH_STACK}

## Structure
{STRUCTURE}

## Entry Points
{ENTRY_POINTS}

---

# AI 讨论记录

## {DATE}: 项目初始化

**结论**：
{DISCUSSION_CONCLUSIONS}

**待定**：
{PENDING_ITEMS}

**背景**：
{DECISION_CONTEXT}
```

#### 子目录 CLAUDE.md 模板

```markdown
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
3. 如果初始化了 Git，询问是否进行首次提交
4. 提示用户：
   - 后续可用 `ai-context-plugin` 添加插件
   - 新建代码文件时记得添加 `@ai-context` 头部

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

## 细粒度讨论记录（可选）

如果初始化过程中有较长的讨论，可将详细内容保存到 `.ai-context/discussions/` 目录：

```
.ai-context/
└── discussions/
    └── 2025-01-29-project-init.md
```

在 CLAUDE.md 的讨论记录中添加索引：
```markdown
**详细讨论**：
→ 见 .ai-context/discussions/2025-01-29-project-init.md
```

## 重要说明

1. **讨论优先** — 不急于生成，先和用户讨论清楚
2. **自适应** — 用户有想法则用户主导，用户只有灵感则 AI 主导
3. **记录决策** — 讨论结论和待定事项写入 AI 讨论记录
4. **语言一致** — 所有内容跟随用户选择的语言
5. **不选插件** — 插件管理交给 `ai-context-plugin`
6. **路径完整** — 所有 @path 使用从项目根目录开始的完整路径
7. **Git 可选** — 检查并询问是否初始化 Git
