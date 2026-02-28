# AI Context Management System - 讨论记录

## 项目目标
解决 AI 编程中的上下文管理问题：当 AI session 结束后，AI 会忘记整个系统的情况，导致重复理解、上下文冗余。

## 核心设计理念

### 分层上下文架构
从项目根目录到单个文件，每个层级都有说明文件：
- 项目根目录 → 项目级说明
- 各级目录 → 目录级说明
- 代码文件 → 文件头部说明

### 关键原则
1. **精简高效** — 说明必须简洁，不能成为负担
2. **同步更新** — 代码变更时，相关层级的说明必须同步更新
3. **说明即代码，代码即说明** — 两者必须严格一一对应

---

## 设计决策记录

### 2025-01-29 讨论 #1：文件级说明设计

#### 目标受众
- AI 优先（略高于人），但人也要能方便阅读
- 格式要对 AI 解析友好，同时符合人的阅读习惯

#### 说明位置
- **确定**：放在文件开头
- **待定**：具体格式（docstring / 特殊注释等）由 skill 根据语言决定
- 生成时由 skill 规定统一方式即可

#### 应包含的信息（最终确定）
| 信息项 | 是否包含 | 说明 |
|--------|----------|------|
| 文件功能 @purpose | ✅ 是 | 一句话说明文件职责 |
| 对外接口 @provides | ✅ 是 | 函数签名 + 简短说明 |
| 内部依赖 @internal | ✅ 是 | 项目内模块 + 说明（代码import不带说明） |
| 外部依赖 | ❌ 否 | import语句已有，避免冗余 |
| 被谁依赖 | ❌ 否 | 太发散，难以维护 |
| 变更摘要 | ❌ 否 | 放 git commit 里，避免文件头部膨胀 |

#### 格式规范
- 使用 `# @ai-context-start` 和 `# @ai-context-end` 标记包裹
- AI 通过正则匹配提取，不限制固定行数
- 长度根据实际需要伸缩

#### 确定的模板（Python示例）
```python
# @ai-context-start
# @path: src/services/auth_service.py
# @purpose: 用户认证服务，处理登录、登出、token验证
#
# @provides:
#   - authenticate_user(username: str, password: str) -> User | None
#     验证用户凭据，成功返回User对象，失败返回None
#   - verify_token(token: str) -> bool
#     验证token有效性，过期或无效返回False
#   - logout(user_id: int) -> None
#     清除用户session，使token失效
#
# @internal:
#   - src.models.user.User: 用户数据模型
#   - src.utils.crypto.hash_password: 密码哈希处理
#
# @ai-context-end
```

#### 核心约束
- 文件头部是"当前状态的快照"，不是"历史的堆积"
- 必须与代码实现严格对应
- 说明是代码的说明，代码是说明的释义

---

---

### 2025-01-29 讨论 #2：目录级说明设计

#### 设计原则
- 目录级说明只做"索引"，详细信息让 AI 递归获取
- 用树形结构表示，区分 `[dir]` 和 `[file]`
- 只写"我依赖谁"，收敛不发散
- 使用完整路径，支持双向导航（往上回溯、往下递归）

#### 确定的模板
```markdown
# @ai-context: services/

## Path
src/services/

## Purpose
业务服务层，处理核心业务逻辑

## Structure
- [dir] payment/: 支付相关服务
- [dir] notification/: 通知服务
- [file] auth_service.py: 用户认证服务
- [file] user_service.py: 用户管理服务
- [file] order_service.py: 订单处理服务

## Internal Dependencies
- models/: 数据模型定义
- utils/: 工具函数
```

#### AI 导航行为
- **往上** — 通过 Path 知道父目录，读父目录的 `CLAUDE.md`
- **往下** — 看到 `[dir]` 递归进去，看到 `[file]` 读文件头部的 `@ai-context`
- **按需深入** — 不用一次性加载所有信息

---

### 2025-01-29 讨论 #3：项目级说明 + AI Instructions 防稀释

#### 问题
AI Instructions 放在项目文件里，随着对话变长可能被"淹没"在上下文中。

#### 解决方案
统一使用 `CLAUDE.md` 作为各级 context 文件名：
- Claude Code 自动加载根目录的 `CLAUDE.md`，规则不会被稀释
- 其他 AI 工具可手动让 AI 读 `CLAUDE.md`
- 文件名通用，一看就知道是给 AI 的

#### 文件结构
```
project-root/
├── CLAUDE.md           ← 项目级：AI Instructions + 项目 context
├── src/
│   ├── CLAUDE.md       ← 目录级 context
│   ├── services/
│   │   ├── CLAUDE.md   ← 目录级 context
│   │   └── auth_service.py  ← 文件头部 @ai-context
```

#### 项目根目录 CLAUDE.md 模板
```markdown
# AI Instructions

## 如何理解这个项目
1. 本项目使用分层 ai-context 系统管理上下文
2. 每个目录包含 `CLAUDE.md` 描述该目录的结构和职责
3. 每个代码文件头部包含 `@ai-context-start` 到 `@ai-context-end` 的元信息块

## 如何导航
1. 需要了解某个目录时，读取该目录的 `CLAUDE.md`
2. 需要了解某个文件时，读取文件头部的 `@ai-context` 块
3. 通过 Path 字段可以向上回溯父目录
4. 通过 Structure 和 Internal Dependencies 可以向下或横向导航

## 修改代码时的同步规则
1. 新增文件：必须添加 `@ai-context` 头部信息
2. 修改文件对外接口：必须同步更新该文件的 `@provides`
3. 新增/删除文件：必须更新所在目录的 `CLAUDE.md` 的 Structure
4. 新增内部依赖：必须更新该文件的 `@internal`
5. 修改完成后，检查是否影响父级目录的描述，如有必要一并更新

## 禁止事项
1. 不得在 ai-context 中添加变更历史（用 git 管理）
2. 不得记录"被谁依赖"（只记录"依赖谁"）
3. 不得省略 @path 字段
4. 不得让 ai-context 与实际代码不一致

---

# @ai-context: project-root

## Project
my-backend-service

## Description
电商平台后端服务，提供用户、订单、支付等核心功能的 API

## Tech Stack
- Language: Python 3.11
- Framework: FastAPI
- Database: PostgreSQL
- Cache: Redis

## Structure
- [dir] src/: 源代码
- [dir] tests/: 测试代码
- [dir] docs/: 文档
- [file] main.py: 应用入口

## Entry Points
- main.py: 应用启动入口
- src/api/: API 路由定义
```

#### 子目录 CLAUDE.md 模板
（同讨论 #2 的目录级模板，只是文件名改为 `CLAUDE.md`）

#### Skill 规划
1. **初始化 Skill** — 给项目初始化这套 ai-context 系统
2. **规范 Skill**（可选）— 开发过程中提醒 AI 遵守规则、同步更新 context

---

### 2025-01-29 讨论 #4：同步机制 + 插件系统

#### 同步机制
- **第一版方案**：通过 AI Instructions 强约束（方案 A）
- **未来迭代**：可开发 MCP 工具做强制校验（方案 B）

#### 插件系统设计
核心系统与可选规则分离，提高灵活性。

**架构**：
```
ai-context 系统
├── 核心规则（必须）
│   ├── 分层 context 结构
│   ├── 导航机制
│   └── 基本同步规则
│
└── 插件/扩展规则（可选）
    ├── TDD 模式
    ├── 代码审查模式
    ├── 文档优先模式
    └── ...用户自定义
```

**实现方式**：
- 插件内容**合并到 CLAUDE.md**，避免独立文件被稀释
- 初始化 Skill 根据用户选择，将插件内容写入 `CLAUDE.md` 的 `Enabled Plugins` 部分
- 后续增删插件直接编辑 `CLAUDE.md`

**插件在 CLAUDE.md 中的位置**：
```markdown
# AI Instructions

## Core Rules
（核心规则...）

## Enabled Plugins

### Plugin: TDD Mode
1. 新增功能前，必须先编写对应的单元测试
2. 测试代码放在 tests/ 目录，结构与 src/ 镜像
3. 只有当测试通过后，才能将代码合并到正式模块
4. 修改现有代码前，确保相关测试存在且通过

---

# @ai-context: project-root
（项目 context...）
```

---

---

### 2025-01-29 讨论 #5：版本管理 + Skill 拆分

#### 版本号设计
- 初始版本：`0.1.0`（表示早期阶段）
- 版本号位置：CLAUDE.md 开头的 YAML frontmatter

```markdown
---
ai-context-version: 0.1.0
---

# AI Instructions
...
```

#### 版本策略
- `0.1.0` → `0.1.1`：小修复，兼容
- `0.1.0` → `0.2.0`：新增功能，向后兼容
- `0.x.x` → `1.0.0`：稳定版本发布
- 主版本变更：破坏性变更，需要迁移脚本

#### Skill 拆分规划

| Skill | 职责 |
|-------|------|
| `ai-context-init` | 初始化新项目的 ai-context 系统 |
| `ai-context-migrate` | 把现有项目改造成符合规范的系统 |
| `ai-context-plugin` | 管理插件（添加/移除/列出可用插件） |
| `ai-context-upgrade` | 升级旧版本系统到新版本 |
| `ai-context-lint` | 检查并修复 ai-context 的规范外改动 |

#### ai-context-lint 检查项

**结构完整性**：
- 每个目录是否有 `CLAUDE.md`
- 每个代码文件是否有 `@ai-context` 块
- 版本号是否存在

**内容一致性**：
- `@provides` 是否与实际导出的函数一致
- `@internal` 是否与实际 import 一致
- `Structure` 是否与目录实际内容一致
- `@path` 是否正确

**格式规范**：
- 是否有禁止的字段（如"被谁依赖"、变更历史）
- 标记是否完整（`@ai-context-start` / `@ai-context-end`）

**运行模式**：
- `--check`：只检查，报告问题
- `--fix`：自动修复能修复的问题

---

## 设计完成总结

### 系统版本
**AI Context System v0.2.0**

### 系统架构

```
project-root/
├── CLAUDE.md                 ← AI Instructions + 插件 + 项目 context（含版本号）
├── src/
│   ├── CLAUDE.md             ← 目录级 context
│   ├── services/
│   │   ├── CLAUDE.md         ← 目录级 context
│   │   └── auth_service.py   ← 文件头部 @ai-context
│   └── models/
│       ├── CLAUDE.md
│       └── user.py
└── tests/
    └── CLAUDE.md
```

### 三层 Context 设计

| 层级 | 文件 | 内容 |
|------|------|------|
| 项目级 | 根目录 `CLAUDE.md` | 版本号 + AI Instructions + 插件 + 项目信息 + 顶层结构 |
| 目录级 | 各目录 `CLAUDE.md` | Path + Purpose + Structure + Internal Dependencies |
| 文件级 | 代码文件头部 `@ai-context` | @path + @purpose + @provides + @internal |

### 核心原则
1. 说明即代码，代码即说明
2. 只记录"我依赖谁"，不记录"谁依赖我"
3. 变更历史交给 git，context 只反映当前状态
4. AI 按需递归导航，不一次性加载所有信息

### 待开发 Skill
1. `ai-context-init` — 初始化新项目
2. `ai-context-migrate` — 改造现有项目
3. `ai-context-plugin` — 插件管理
4. `ai-context-upgrade` — 版本升级
5. `ai-context-lint` — 检查与修复

### 待开发插件模板
- TDD Mode
- Code Review Mode
- 更多用户自定义...

---

### 2025-01-29 讨论 #6：Init Skill 优化 + 讨论记录机制

基于实际测试反馈，对系统进行优化。

#### 反馈问题

1. **语言选择** — AI 输出混合了中英文，需要让用户选择偏好语言
2. **插件分离** — init 时选插件不合理，应由 `ai-context-plugin` skill 单独管理
3. **讨论式初始化** — 用户可能还不清楚项目结构，应该和 AI 讨论后再决定
4. **讨论进度存储** — 需要保存和 AI 的讨论历史，跨 session 延续

#### 解决方案

##### 1. 语言配置（已确认）
在 YAML frontmatter 中增加 language 字段：
```markdown
---
ai-context-version: 0.2.0
language: zh-CN
---
```

**影响范围**：全部内容，包括：
- AI Instructions
- 项目 context 描述
- 子目录 CLAUDE.md
- 代码文件头部的 @ai-context 说明
- AI 讨论记录

**默认值**：跟随初始化时的交流语言

##### 2. 插件分离（已确认）
- `ai-context-init` 只负责初始化核心系统，不选插件
- `ai-context-plugin` 负责插件的添加/移除/列出
- init 完成后提示用户可用 `ai-context-plugin` 添加插件

##### 3. 讨论式初始化（已确认）
**核心原则**：不强制用户填表，自适应用户情况
- **用户有想法** → 用户主导，AI 辅助补充和确认
- **用户只有灵感** → AI 主导决定，解释给用户听，用户后续确认或修改

**流程**：
1. 选择语言偏好
2. 轻量询问（项目名称、大致方向）
3. 根据用户情况讨论（用户主导 or AI 主导）
4. 达成共识后生成文件
5. 记录讨论结论

##### 4. 讨论记录区域（已确认）
**存储位置**：
- **粗粒度**：放在 CLAUDE.md 的 `# AI 讨论记录` 区域（必须）
- **细粒度**：放在 `.ai-context/discussions/` 目录，CLAUDE.md 中放索引（可选，AI 觉得有必要时）

**记录内容**：
- 重要决策、结论
- 待定事项
- 决策背景

**维护方式**：
- AI 主动提议更新 → 用户确认
- 用户也可主动要求记录

**模板**：
```markdown
---
ai-context-version: 0.2.0
language: zh-CN
---

# AI 指令
...

---

# @ai-context: project-root
...

---

# AI 讨论记录

## [日期]: [讨论主题]
**结论**：
- 结论1
- 结论2

**待定**：
- 待定事项1

**背景**：
简要说明为什么做出这个决定

**详细讨论**：（可选）
→ 见 .ai-context/discussions/YYYY-MM-DD-topic.md
```

#### 更新后的系统架构

```
project-root/
├── CLAUDE.md                 ← 版本 + 语言 + AI Instructions + 项目 context + 粗粒度讨论记录
├── .ai-context/
│   └── discussions/          ← 细粒度讨论记录（可选）
│       └── 2025-01-29-init.md
├── src/
│   ├── CLAUDE.md             ← 目录级 context
│   └── ...
└── tests/
    └── CLAUDE.md
```

#### 更新后的 Skill 职责

| Skill | 职责 |
|-------|------|
| `ai-context-init` | 讨论式初始化（不含插件选择） |
| `ai-context-migrate` | 改造现有项目 |
| `ai-context-plugin` | 插件管理（添加/移除/列出） |
| `ai-context-upgrade` | 版本升级 |
| `ai-context-lint` | 检查与修复 |

---

### 2025-01-30 讨论 #7：Migrate Skill 设计 + 文件级 Context 方案

#### 核心问题：init 和 migrate 是否合并？

**对比分析**：

| 方面 | init | migrate |
|------|------|---------|
| 场景 | 新项目，从零开始 | 已有项目，代码已存在 |
| 核心动作 | 规划结构 | 分析现有代码 |
| 用户输入 | 描述想法 | 解释现状和历史 |

**决定**：分开，但共享基础模板

**理由**：
- migrate 的「分析现有代码」是独立且复杂的能力
- 合并后 skill 会很长，AI 执行时需要判断分支，增加出错概率
- 共享部分通过 `ai-context-shared` skill 解决

#### 新增 Skill：ai-context-shared

存放共享模板，供其他 skill 引用：
- `references/ai-instructions-template.md` — AI 指令模板
- `references/claude-md-format.md` — CLAUDE.md 格式规范
- `references/plugins.md` — 插件定义

此 skill 不直接被用户调用。

#### Migrate 的分析深度

**问题**：很多项目是「屎山代码」，命名和结构不清晰，AI 自动分析可能理解错误。

**决定**：全程讨论式，用户必须参与

- **浅层分析也需要确认**：目录职责、废弃目录、入口点等
- **深度分析可选**：用户可指定某些目录深入分析
- **分析讨论记录保存**：方便后续 AI 理解项目历史

**流程**：
1. 扫描目录结构 → 展示给用户
2. AI 提出疑问 / 用户标注
3. 根据讨论结果生成骨架 CLAUDE.md
4. 用户可选：针对特定目录深入分析
5. 记录讨论到讨论记录
6. 完成后提示用户可运行 lint 检查

#### 文件级 Context：两种方案

**问题**：侵入式注释（@ai-context）会修改源代码，对企业级项目不友好
- Code Review 困难：审核者需区分业务代码和 AI context 变更
- Git 历史污染：大量文件同时加注释
- 团队接受度：可能被视为「无关代码」

**决定**：支持两种方案，默认推荐独立文件

##### 方案 A：独立文件（推荐，零侵入）

在目录下创建 `.ai-context/files.yaml`：

```yaml
# /src/services/.ai-context/files.yaml

service.py:
  purpose: 用户认证服务
  provides:
    - login(username, password) -> Token
    - verify_token(token) -> User
  internal:
    - /src/models/user

models.py:
  purpose: 认证相关数据模型
  provides:
    - Token: Token 数据类
    - LoginRequest: 登录请求 DTO
```

**优点**：
- 零侵入，不修改源代码
- Git 友好，context 变更和代码变更分离
- 集中管理，一个文件描述整个目录
- 格式统一，不受编程语言影响

**缺点**：
- 分离风险：代码改了可能忘记更新 context 文件
- 需要 lint 工具检测同步状态

##### 方案 B：侵入式（可选）

在源文件头部添加 `@ai-context-start` ... `@ai-context-end` 块。

**优点**：
- context 和代码紧邻，同步性强
- 一次读取获得全部信息

**缺点**：
- 侵入源码，企业 Code Review 不友好
- Git 历史污染

**重要补充：侵入式方案的正则提取**

概览场景下，AI 应使用正则（grep）只匹配 `@ai-context-start` 到 `@ai-context-end` 之间的内容，不读取整个源文件。这样可以显著减少 token 消耗。

```bash
grep -Pzo '(?s)@ai-context-start.*?@ai-context-end' /path/to/file.py
```

#### AI 性能对比

| 场景 | 侵入式（正则提取） | 独立文件 |
|------|--------|----------|
| 概览单个文件 | grep 提取 context 块 | 读 files.yaml 中对应条目 |
| 批量概览目录 | grep 遍历多个文件 | 读一个 files.yaml（略优） |
| 深入阅读 | 读完整源码（context 已含） | 两次读取（略劣） |

**结论**：性能差异不大，选择主要看「是否接受侵入源码」

#### 更新后的目录结构

```
project-root/
├── CLAUDE.md                     ← 项目级
├── .ai-context/
│   └── discussions/              ← 细粒度讨论记录
├── src/
│   ├── CLAUDE.md                 ← 目录级
│   ├── .ai-context/
│   │   └── files.yaml            ← 文件级（独立文件方案）
│   └── services/
│       ├── CLAUDE.md
│       ├── .ai-context/
│       │   └── files.yaml
│       └── auth_service.py       ← 文件级（侵入式方案，可选）
```

---

### 2025-01-30 讨论 #8：Git Commit 前置检查（v0.2.1）

#### 问题

测试中发现 CLAUDE.md 对 AI 的约束太「软」，AI 容易忘记或偷懒，不遵守 context 同步规则。

#### 目标

在 git commit 前加硬性检查，确保 AI 在提交前完成 ai-context 的同步。

#### 方案调研

**Git 原生 hook**：
- 只能执行脚本（shell、python）
- 无法调用 skill
- `.git/hooks/` 不被 git 追踪，需要额外安装步骤

**Claude Code hook 机制**：
- 支持 `PreToolUse`、`PostToolUse` 等事件
- **不支持原生的 `PreCommit` 事件**（待实现特性）
- 可以用 `PreToolUse` + `Bash` matcher 拦截 git commit 命令
- 支持 `type: "command"`（脚本）和 `type: "prompt"`（LLM）

#### 决定

使用 Claude Code 的 `PreToolUse` hook + `type: "prompt"`

**理由**：
- 可以调用 skill（ai-context-lint）
- AI 能理解上下文，灵活处理
- 避免「脚本 deny → AI 修复 → 再次 deny」的死循环问题
- 性能开销可接受（只判断是否包含 git commit）

#### 配置方案

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "检查命令是否包含 git commit。如果不是，直接放行。如果是，先执行 ai-context-lint 检查本次提交涉及的文件是否符合 ai-context 规范。检查通过则放行，不通过则阻止并说明原因。"
          }
        ]
      }
    ]
  }
}
```

**效果**：
- 非 commit 命令 → 快速放行
- commit 命令 → 触发 lint 检查 → 通过才放行
- AI 修复后再 commit → lint 通过 → 正常提交

---

### 2025-01-30 讨论 #9：Memory 结构重构（v0.2.1）

#### 问题

测试中发现 AI 把 git commit 信息或无关内容写到「AI 讨论记录」区域，没有记录真正有价值的技术讨论。

#### 用户真实需求

「经验教训」— 记录踩过的坑、问题排查过程、解决方案，帮助后续 AI 避免重复踩坑。

用户提供的理想格式示例：
```markdown
## 背景
项目重启后，首次 API 请求会卡住约 60 秒

## 问题排查
通过添加调试钩子定位问题：
- MCP 工具连接正常（约 2.6 秒）
- AsyncClient 创建正常（约 26ms）
- **首次 API 调用超时约 60 秒**，然后自动重试成功

## 根本原因
OpenRouter 代理服务器首次连接需要预热

## 解决方案
在应用启动时发送预热请求
```

#### 决定

将原「AI 讨论记录」拆分为两个 section：

1. **经验教训**（放在前面，优先级更高）
   - 记录：踩过的坑、问题排查、解决方案
   - 格式：现象 → 原因 → 方案 → 详细链接（可选）
   - 目的：避免重复踩坑

2. **设计决策**（放在后面）
   - 记录：技术选型、架构决定、设计讨论
   - 格式：决定 → 原因 → 详细链接（可选）
   - 目的：理解为什么这样设计

#### 精简原则

两个 section 都要**精简**：
- 粗粒度：放在 CLAUDE.md，一眼能扫完
- 细粒度：链接到 `.ai-context/discussions/` 目录

#### 跨 Session 规则

新增 AI 指令，要求：
1. 新 session 开始时，先阅读「经验教训」和「设计决策」
2. 遇到问题时，先搜索「经验教训」看是否有类似案例
3. 做出重要决策时，记录到「设计决策」
4. 解决了复杂问题时，记录到「经验教训」

---

### 2025-01-30 讨论 #10：ai-context-lint Skill 设计（v0.2.1）

#### 目的

为 Git Commit hook 提供检查能力，确保 AI 在提交前完成 context 同步。

#### 设计要点

**检查范围**：
- `--staged`：只检查 git staged 文件（hook 场景）
- `--path <path>`：检查指定路径
- 无参数：检查整个项目

**检查深度**：
- `--simple`（默认）：结构检查，速度快
- `--full`：内容同步检查，更彻底

#### 简单检查（--simple）

**目录级**：
- 目录是否有 CLAUDE.md
- CLAUDE.md 是否有必要字段（Path、Purpose、Structure）
- Structure 中列出的文件/目录是否存在

**文件级**：
- 代码文件是否有对应的 context（@ai-context 或 files.yaml）
- @ai-context 标记是否完整

**删除检测**（--staged 模式）：
- 删除的文件是否已从 files.yaml 或 Structure 中移除

#### 完整检查（--full）

在简单检查基础上增加：
- Structure 是否与目录实际内容一致
- @path 是否与文件实际路径一致
- @provides 是否与代码实际导出一致
- @internal 中引用的模块是否存在

#### Hook 集成

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "检查命令是否包含 git commit。如果不是，直接放行。如果是，先执行 ai-context-lint --staged --simple 检查本次提交涉及的文件是否符合 ai-context 规范。检查通过则放行，不通过则阻止并说明原因。"
          }
        ]
      }
    ]
  }
}
```

#### 确认

用户确认：简单检查足够支持 hook 场景的需求。

---

### 2025-02-02 Bug Fix #1：AI 指令模板过于简陋

#### 问题

用户测试 `ai-context-init` 时发现，生成的 CLAUDE.md 中 AI 指令部分太简陋，缺少讨论 #3 中定义的完整内容。

#### 缺失的内容

| 讨论 #3 定义 | 原模板状态 |
|-------------|-----------|
| 如何理解这个项目 | ❌ 缺失 |
| 如何导航 | ❌ 缺失 |
| 修改代码时的同步规则（5条） | ⚠️ 简化为3条 |
| 禁止事项（4条） | ❌ 缺失 |
| 自定义规则（如称呼偏好） | ❌ 缺失 |

#### 修复内容

1. 更新 `ai-instructions-template.md`，补充完整的 AI 指令内容
2. 更新 `ai-context-init/SKILL.md` 中的模板
3. 新增「自定义规则」section，支持用户个性化规则（如称呼偏好）
4. 在讨论要点中增加「自定义规则」询问

#### 修复后的 AI 指令结构

1. 如何理解这个项目
2. 如何导航
3. 修改代码时的同步规则（5条）
4. 禁止事项（4条）
5. 跨 Session 规则
6. 自定义规则（可选，如称呼偏好）
7. Context 层级
8. 已启用插件

---

### 2025-02-02 讨论 #11：Lint 增加 AI 指令完整性检查

#### 问题

修复 Bug #1 后，用户提问：lint 是否会检查 AI 指令部分的完整性？

#### 背景

原 lint skill 只检查：
- 目录级：Path、Purpose、Structure
- 文件级：@ai-context 块是否存在

不检查根目录 CLAUDE.md 的 AI 指令是否完整。

#### 两个选择

1. **不改** — lint 只管代码同步，AI 指令由 init/migrate 保证正确
2. **增加检查** — lint 在 `--full` 模式下也验证 AI 指令结构

#### 决定

**选择方案 2**：在 `--full` 模式下增加对根目录 CLAUDE.md 的 AI 指令结构检查。

#### 修改内容

更新 `ai-context-lint/SKILL.md`，在 `--full` 检查项中增加：

**项目级（根目录 CLAUDE.md）**：
- AI 指令是否包含必要 section：
  - 如何理解这个项目
  - 如何导航
  - 修改代码时的同步规则
  - 禁止事项
  - 跨 Session 规则
  - Context 层级
- 经验教训 section 是否存在
- 设计决策 section 是否存在

#### 理由

- init/migrate 可能出 bug，lint 可以作为二次验证
- `--full` 模式本来就是彻底检查，增加这个检查合理
- `--simple` 模式保持快速，不受影响

---

## 下一步（v0.2.x 已归档）
1. ~~更新 `ai-context-init` Skill~~（已完成）
2. ~~创建 `ai-context-upgrade` Skill~~（已完成）
3. ~~创建 `ai-context-shared` Skill~~（已完成）
4. ~~创建 `ai-context-migrate` Skill~~（已完成）
5. ~~创建 `ai-context-lint` Skill~~（已完成 - v0.2.1）
6. ~~创建 `ai-context-plugin` Skill~~（已废弃 — v0.3 中去掉插件概念）
7. ~~实现 Git Commit 前置检查 hook~~（已完成 - v0.2.1，v0.3 中已废弃 hook 方案）

---

### 2026-02-24 讨论 #12：v0.3 架构重设计

#### 背景

v0.2.1 在 simugo-tools-v2 项目中实战运行约一个月，积累了大量使用经验。同时 Claude Code 新增了 Agent Teams、自定义 Agents、Worktree 隔离等原生能力，需要重新审视 AI Context System 的设计。

#### 实战发现的问题

1. **Skill 过多且冗余** — init、migrate、upgrade、lint、shared、plugin 六个 skill，实际上只有 init 在常用。Context 同步靠的不是 lint 工具，而是 Context Keeper 角色
2. **根目录 CLAUDE.md 膨胀** — simugo 的根 CLAUDE.md 达到 669 行，经验教训和设计决策持续增长，新 session 消化成本高
3. **Hook 方案不可行** — PreToolUse 拦截 git commit 触发 lint 的方案在实践中放弃
4. **侵入式 @ai-context 胜出** — 实战中完全没有使用 files.yaml 独立文件方案
5. **Agent 团队成为核心** — 4 角色 Agent 团队（Planner/Agent Architect/Developer/Context Keeper）成了日常开发的主要工作方式

#### 设计决策

##### 1. 单一 Skill 统一入口

**决定**：将所有 skill 合并为一个 `ai-context-init`，既支持新项目也支持已有项目载入

**原因**：
- 实际使用只需要初始化一次，后续维护靠 Context Keeper
- migrate 和 init 的区别仅是"是否有现有代码需要分析"
- lint、upgrade、plugin 的能力在实战中证明不必要

##### 2. 知识分层存储（解决根目录膨胀）

**决定**：经验教训和设计决策不再集中在根目录，而是分层存储在对应模块的 CLAUDE.md 中

**原因**：
- 符合"文档即代码"原则 — 知识应该跟着它描述的代码走
- 解决根目录膨胀 — 根 CLAUDE.md 只保留项目全局信息
- 提高针对性 — AI 修改某模块时，只需读该模块的 CLAUDE.md 就能获得相关经验

**判断规则**：只影响单个模块的 → 该模块 CLAUDE.md；跨模块/全局的 → 根目录

##### 3. Context Keeper 为唯一固定角色

**决定**：Context Keeper 是每个项目必须有的固定角色，其他角色根据项目讨论灵活配置

**原因**：Context Keeper 是整个体系能运转的基石，没有它 context 就没人维护。而其他角色（Planner、Developer 等）取决于项目特点

##### 4. init 同时搭建 Agent 团队

**决定**：init skill 的职责扩展为搭建完整 AI 协作体系（Context 层 + Agent 层 + 编排层），不只是生成 CLAUDE.md

**原因**：从实战看，CLAUDE.md 只是基础设施的一部分，真正让体系运转的是 Agent 团队 + 编排 skill 的组合

##### 5. 通用编排 Skill（agent-team-run）

**决定**：编排 skill 不预设固定工作流，而是动态读取 agent 定义、根据角色特征和任务复杂度自动编排

**原因**：原版硬编码了 simugo 的 4 种工作流和具体角色名，不够通用。通用版通过 tools 字段自动分类角色（只读/实现/维护），按"只读先 → 实现中 → Context Keeper 最后"的原则动态编排

##### 6. 阅读链路强约束

**决定**：每个 agent 定义中都必须包含"阅读链路"规范，强制 agent 修改文件前先读对应目录的 CLAUDE.md

**原因**：知识分层后，经验教训散布在各模块，如果 agent 不遵守阅读链路就会错过关键信息

##### 7. 废弃的功能

- **Hook 方案** — 实践证明 PreToolUse hook 拦截 git commit 不可行
- **ai-context-lint** — Context 同步靠 Context Keeper 角色保证，不需要工具检查
- **ai-context-plugin** — 项目特定规则直接写入 CLAUDE.md 的 AI 指令部分
- **ai-context-shared** — 模板直接内联到 init skill 的 references 中
- **files.yaml 方案** — 实战中侵入式方案完全胜出，去掉独立文件方案

#### v0.3 文件产出

```
skills-v0.3/
└── ai-context-init/
    ├── SKILL.md                              ← 唯一的 skill
    └── references/
        ├── claude-md-format.md               ← CLAUDE.md 格式规范
        ├── context-keeper-template.md        ← Context Keeper 模板
        └── agent-team-run-template.md        ← 通用编排 skill 模板
```

#### 下一步

1. 在新项目上实测 v0.3 init skill
2. 根据实测反馈迭代
3. 考虑是否适配 Claude Code Agent Teams 原生功能（当前方案基于 subagent，可并行评估）

---

### 2026-02-24 讨论 #13：测试规范

#### 背景

随着 AI 写的代码越来越多，人类逐渐失去对项目的掌控。测试用例是人类理解"AI 在干什么"的关键窗口。但 v0.3 对测试的规范几乎为空白，存在两个核心问题：

1. **AI 在随机目录创建测试文件** — 无法从源文件路径推导出测试位置
2. **测试可读性差** — 命名含糊、结构混乱，人看不懂 AI 在测什么

#### 讨论过程

##### 测试 agent 的问题

讨论过是否需要专门的测试 agent。结论是**不需要**——独立的测试 agent 缺少写代码时的上下文，容易写出形式上覆盖但抓不住意图的测试。测试应由写代码的 agent 自己写，用规范约束怎么写、写在哪。

##### 测试分类体系

AI 分不清哪些测试能自己跑、哪些需要人来做（比如 LLM prompt 效果验证、需要启动服务的集成测试）。如果不加约束，AI 要么硬跑然后失败，要么 mock 了没意义的东西假装通过。

解决方案：三级分类体系——

| 类型 | 说明 | Agent 行为 |
|------|------|-----------|
| A - AI 独立完成 | 纯逻辑、不依赖外部服务 | 编写 + 运行 |
| B - AI 写骨架，人来运行 | 依赖外部服务/真实环境 | 编写 + 标注 `@test-type: manual-run`，不运行 |
| C - 人来设计 | 主观判断、验收测试 | 不创建，建议记录在 CLAUDE.md |

#### 设计决策

1. **测试由开发 agent 自己写**，不设独立测试 agent — 避免上下文脱节
2. **三级分类体系（A/B/C）** — Agent 写测试前必须先判断分类，遵守边界
3. **测试目录规范在 init 阶段确认** — 写入 CLAUDE.md AI 指令，所有 agent 遵守
4. **可读性标准** — 命名描述行为不描述实现、Arrange/Act/Assert 三段式、语义化测试数据
5. **Context Keeper 增加测试检查** — 检查测试位置、分类标注、命名质量
6. **目录级 CLAUDE.md 可标注模块测试特殊说明** — 比如"本模块涉及 LLM 调用，大部分测试属于类型 B"

#### 生成文件

- `skills-v0.3/ai-context-init/references/test-conventions-template.md` — 新增
- `skills-v0.3/ai-context-init/SKILL.md` — 更新（加入测试讨论环节）
- `skills-v0.3/ai-context-init/references/claude-md-format.md` — 更新（加入测试 section）
- `skills-v0.3/ai-context-init/references/context-keeper-template.md` — 更新（加入测试检查）

#### 补充：已有文件保护规则

针对已有项目重新跑 init 时，agent 定义等文件不能静默覆盖的问题，在 SKILL.md 第四步加入了文件保护规则：
- Agent 定义文件不覆盖，对比后列出缺失规范，用户选择追加或跳过
- CLAUDE.md 保留已有经验教训和设计决策，只提示缺失 section
- 已有测试文件保留，在目录 CLAUDE.md 标注「历史测试尚未按新规范重构」

---

### 2026-02-28 讨论 #14：TDD 流程与 Test Architect 角色

#### 背景

讨论 #13 确定了测试规范，但核心流程是"开发 agent 写完代码后自己补测试"。用户希望贯彻 TDD——先写测试定义行为，再让开发 agent 实现至测试通过。这需要测试编写和代码实现由不同角色负责。

#### 讨论过程

##### Test Architect 角色的引入

讨论 #13 中否决了独立测试 agent（理由是上下文脱节），但 TDD 场景不同：
- "写完代码后补测试"——测试 agent 缺实现上下文，会写形式化的无意义测试 → 不需要独立 agent
- "写代码前定义测试"——测试 agent 需要的是**需求上下文**，不需要知道实现 → 适合独立 agent

TDD 中测试和实现的分离恰恰是设计意图——测试从使用者视角写，不和实现耦合。

##### API 接口测试的可行性

用户的项目接口都有认证保护，担心测试效果。分析后确定分层策略：
- 逻辑层：TestClient + 依赖注入绕过认证（类型 A），覆盖路由/校验/权限/响应格式
- 集成层：需要启动服务 + curl（类型 B），标注 manual-run

这意味着大部分接口行为可以在不启动服务的情况下测试，覆盖率在 50-65%（纯 AI 可独立完成），加上类型 B 由人运行后可到 75-85%。

##### TDD 流程设计

```
新功能：[Planner] → Test Architect → 用户审阅 → Developer → Context Keeper
Bug 修复：Test Architect(复现测试) → Developer(修复) → Context Keeper
功能变更：Test Architect(更新测试) → 用户审阅 → Developer(改代码) → Context Keeper
```

关键节点：Test Architect 完成后**必须暂停等待用户审阅**——测试即需求规范，用户通过审阅测试来掌控 AI 在做什么。

#### 设计决策

1. **新增 Test Architect 可选角色** — 在 init 讨论阶段，如果用户希望贯彻 TDD 则建议启用
2. **TDD 和非 TDD 共存** — Test Architect 是可选角色，不启用时测试仍由开发 agent 写（讨论 #13 的模式）
3. **用户审阅是必须的暂停点** — agent-team-run 在 Test Architect 完成后必须暂停
4. **API 测试分层策略** — TestClient + 依赖注入作为类型 A，真实服务测试作为类型 B
5. **Developer 不随意改测试** — 如果认为测试不合理，暂停报告，由用户决定

#### 生成文件

- `skills-v0.3/ai-context-init/references/test-architect-template.md` — 新增
- `skills-v0.3/ai-context-init/SKILL.md` — 更新（角色建议表加入 Test Architect，使用指南加入 TDD 流程）
- `skills-v0.3/ai-context-init/references/agent-team-run-template.md` — 更新（角色分类加入测试角色，TDD 编排流程）
- `skills-v0.3/ai-context-init/references/test-conventions-template.md` — 更新（API 测试分层策略，TDD 流程说明）
