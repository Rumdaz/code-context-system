---
name: ai-context-init
description: 为项目初始化 AI Context 管理体系 v0.3。创建分层 CLAUDE.md、配置 Agent 团队（Context Keeper + 自定义角色）、生成通用编排 skill。支持新项目和已有项目。当用户说"初始化 ai-context"、"setup ai-context"、"搭建 AI 协作体系"、"载入项目"时触发。
---

# AI Context Init v0.3

为项目初始化完整的 AI 协作体系：分层 Context + Agent 团队 + 编排 Skill。

## 前置步骤

请先阅读以下 references 了解格式规范：
- `references/claude-md-format.md` — CLAUDE.md 格式规范（含分层经验教训/设计决策）
- `references/context-keeper-template.md` — Context Keeper agent 模板（固定角色）
- `references/test-architect-template.md` — Test Architect agent 模板（TDD 可选角色）
- `references/agent-team-run-template.md` — 通用编排 skill 模板
- `references/test-conventions-template.md` — 测试规范模板（分类、目录、可读性）

## 核心理念

**文档即代码，代码即文档** — 两者必须完全统一。

1. 知识跟着代码走 — 经验教训和设计决策记录在对应模块的 CLAUDE.md 里，不全堆在根目录
2. 先阅读后行动 — 修改任何文件前，必须沿着 context 链路阅读相关说明
3. Context Keeper 是体系的守护者 — 它是唯一的固定 agent 角色，确保文档与代码持续同步

## 工作流程

### 第一步：检测项目状态

扫描项目目录，判断：

**已有项目的信号**（命中任一即为已有项目）：
- 存在代码文件（`.py`、`.js`、`.ts`、`.go`、`.java`、`.rs` 等）
- 存在 `package.json`、`pyproject.toml`、`go.mod`、`Cargo.toml` 等包管理文件
- 存在 `src/`、`app/`、`lib/` 等常见源码目录

**已有 AI Context 的信号**：
- 存在 `CLAUDE.md` → 提示用户已有 context，询问是否覆盖/升级/跳过

根据检测结果告知用户：

```
检测结果：
- 项目类型：{已有项目 / 新项目}
- 已有 AI Context：{是(v0.2.1) / 否}
- 主要语言：{Python / TypeScript / ...}
- 包管理：{uv / npm / ...}
```

### 第二步：讨论项目信息

**核心原则：不让用户填表，自适应对话。**

#### 情况 A：已有项目

1. 扫描目录结构，展示给用户
2. AI 提出对结构的理解，用户确认或纠正
3. 重点讨论：
   - 哪些目录是核心业务代码，哪些是工具/配置
   - 入口点在哪
   - 有无废弃目录或历史包袱
   - 项目特定的规范偏好（commit 格式、代码风格、称呼等）

#### 情况 B：新项目

1. 轻量询问项目名称和方向
2. 根据用户情况自适应：
   - 用户有明确想法 → 用户主导，AI 辅助补充
   - 用户只有灵感 → AI 推荐方案，用户确认
3. 讨论要点：技术栈、目录结构、入口点、规范偏好

#### 通用讨论要点

- **语言偏好** — 默认跟随对话语言，可确认
- **项目特定规则** — 如 commit 格式、称呼偏好、代码风格等（这些会写入 CLAUDE.md 的 AI 指令部分）
- **测试约定** — 参照 `references/test-conventions-template.md` 讨论以下内容：
  1. **测试框架** — pytest / jest / go test / 其他
  2. **目录模式** — 顶层 tests/ mirror 结构 or 测试与源码同级（选一种，必须确认）
  3. **命名规则** — 源文件到测试文件的映射关系（如 `src/x/y.py` → `tests/x/test_y.py`）
  4. **模块特殊说明** — 哪些模块涉及外部服务（这些模块的测试大多属于类型 B，需标注 `@test-type: manual-run`）
- **达成共识后进入下一步**

### 第三步：讨论 Agent 团队配置

**Context Keeper 是固定角色，不需要讨论。** 其他角色根据项目特点建议。

#### AI 建议团队的依据

根据项目类型和复杂度推荐角色：

| 项目特征 | 可能需要的角色 |
|----------|---------------|
| 有复杂技术选型 | Planner（调研 + 方案设计） |
| 需要写代码 | Developer（代码实现） |
| 希望贯彻 TDD | Test Architect（在开发前编写测试规范）— 参照 `references/test-architect-template.md` |
| 涉及 AI/LLM | Agent Architect（Prompt + Agent 设计） |
| 有前端界面 | UI Developer / Designer |
| 有数据处理 | Data Analyst |
| 简单脚本项目 | 可能只需 Developer + Context Keeper |

#### 讨论要点

对每个建议的角色讨论：
1. **是否需要** — 用户可能觉得某些角色没必要
2. **职责范围** — 每个角色具体负责什么
3. **模型选择** — opus（复杂推理）/ sonnet（常规任务）/ haiku（简单任务）
4. **工具分配** — 只读角色不给写入工具，实现角色不给 WebSearch 等

#### 输出确认

讨论后展示团队配置供确认：

```
Agent 团队配置：

| 角色 | 模型 | 工具 | 职责 |
|------|------|------|------|
| context-keeper (固定) | sonnet | Read, Write, Edit, Glob, Grep | AI Context 维护 |
| {角色} | {模型} | {工具} | {职责} |
| ... | ... | ... | ... |

确认后开始生成文件。
```

### 第四步：生成文件

确认后生成以下文件。**已有项目的文件保护规则**见下方。

#### 已有文件保护规则

对于已有项目，生成前必须检测已有文件并区别处理：

| 文件类型 | 已存在时的处理 |
|----------|---------------|
| 根目录 CLAUDE.md | 对比现有内容，提示缺失的 section（如测试规范），询问用户：追加 / 覆盖 / 跳过 |
| 子目录 CLAUDE.md | 同上，保留已有的经验教训和设计决策 |
| Agent 定义文件 | **不覆盖**。对比现有定义和模板，列出缺失的规范（如阅读链路、测试要求），询问用户：追加 / 跳过 |
| 编排 Skill | 对比现有版本，询问用户：升级 / 跳过 |
| 测试文件 | **保留**。在对应目录 CLAUDE.md 标注「历史测试尚未按 v0.3 规范重构，新增测试需遵循新规范」|

**核心原则**：已有项目用户可能花了大量时间调整配置，init 绝不能静默覆盖。

#### 4.1 根目录 CLAUDE.md

参照 `references/claude-md-format.md` 生成，包含：
- YAML frontmatter（版本、语言）
- AI 指令（核心原则 + 阅读链路 + 项目特定规则 + **测试规范**）
- 项目 context（@ai-context: project-root）
- 经验教训 section（仅项目级内容，初始为空）
- 设计决策 section（记录初始化决策）

**测试规范必须写入 AI 指令**，包括：测试目录结构、命名规则、框架、分类标准（A/B/C）。参照 `references/test-conventions-template.md` 第二节。

#### 4.2 子目录 CLAUDE.md

为主要目录生成骨架 CLAUDE.md，包含：
- Path、Purpose、Structure
- 经验教训 section（该模块相关，初始为空）
- 设计决策 section（该模块相关，初始为空）

**注意**：每个目录级 CLAUDE.md 都有自己的经验教训和设计决策 section，这是 v0.3 的核心变化。

#### 4.3 .ai-context/discussions/ 目录

创建空目录，用于后续存放详细讨论记录。

#### 4.4 Agent 定义文件

在 `.claude/agents/` 下生成：

**context-keeper.md**（固定，参照 `references/context-keeper-template.md`）

**其他角色**（根据讨论结果生成），每个文件格式：

```markdown
---
name: {agent-name}
description: {一句话描述}
tools: {工具列表}
model: {模型}
---

# {角色名} — {副标题}

## 角色定位
{描述}

## 核心职责
{编号列表}

## 负责的文件范围
{文件路径模式}

## 工作规范

### 阅读链路（必须遵守）
修改任何文件前，必须按以下顺序阅读：
1. 目标文件所在目录的 CLAUDE.md（理解模块职责、经验教训、设计决策）
2. 目标文件的 @ai-context 头部（理解文件接口和依赖）
3. 如有 discussions 链接，评估是否需要阅读详情

### 测试要求（有 Write/Edit/Bash 权限的角色必须包含）
1. 新增功能必须附带测试
2. 写测试前先判断分类：A（AI 可独立完成）/ B（AI 写骨架，人来运行）/ C（人来设计）
3. 测试文件必须放在项目约定的测试目录中（见根 CLAUDE.md 测试规范）
4. 类型 B 测试标注 @test-type: manual-run，不要自己运行
5. 测试命名必须描述行为和预期结果，不描述实现细节

### {角色特定规范}
{根据讨论内容生成}

## 输出格式
{该角色的结构化输出格式}
```

#### 4.5 编排 Skill

在 `.claude/skills/agent-team-run/` 下生成 SKILL.md，参照 `references/agent-team-run-template.md`。

#### 4.6 Git 初始化（可选）

- 检查是否已有 `.git`
- 如果没有，询问用户是否初始化
- 确认后执行 `git init`

### 第五步：输出使用指南

生成完成后，展示使用指南：

```
## 初始化完成

### 生成的文件
- CLAUDE.md — 项目级 AI Context
- {子目录}/CLAUDE.md — 目录级 AI Context（x 个）
- .ai-context/discussions/ — 讨论记录目录
- .claude/agents/context-keeper.md — Context Keeper（固定角色）
- .claude/agents/{其他角色}.md — {描述}（x 个）
- .claude/skills/agent-team-run/SKILL.md — 团队编排 skill

### 使用方式

#### 启动团队执行任务
告诉 AI"使用 agent-team-run 执行：{任务描述}"

#### TDD 流程（如配置了 Test Architect）
1. Test Architect 根据需求编写失败测试
2. **用户审阅测试**（这是人类掌控的关键节点）
3. Developer 实现代码直到测试通过
4. Context Keeper 更新文档

Bug 修复也类似：Test Architect 写复现测试 → Developer 修复 → Context Keeper 同步

#### 单独使用某个角色
使用 Task tool 直接启动：
  subagent_type: "{agent-name}"
  prompt: "{任务描述}"

#### 维护 AI Context
开发完成后，使用 Context Keeper 同步文档：
  subagent_type: "context-keeper"
  prompt: "同步本次变更：{变更摘要}"

### 注意事项
- 经验教训和设计决策记录在对应模块的 CLAUDE.md 里，不要全堆在根目录
- 每个 agent 修改代码前必须先阅读对应目录的 CLAUDE.md
- Context Keeper 是每次开发流程的最后一环，确保知识不丢失
- TDD 流程中，Test Architect 写的测试是给人审阅的需求规范，可读性是第一优先级
```

## 重要说明

1. **讨论优先** — 不急于生成，先和用户讨论清楚
2. **Context Keeper 固定** — 这是体系运转的基石，不可省略
3. **其他角色灵活** — 完全根据项目需求定制，没有预设的"标准团队"
4. **知识分层** — 经验教训和设计决策必须记录在对应层级，这是 v0.3 的核心
5. **阅读链路** — 每个 agent 定义中都必须包含阅读链路规范
6. **不选插件** — 插件概念已废弃，项目特定规则直接写入 CLAUDE.md 的 AI 指令部分
7. **测试规范** — 测试约定在 init 讨论阶段确认，写入 CLAUDE.md 的 AI 指令中。测试是人类理解 AI 代码的窗口，可读性比覆盖率更重要
