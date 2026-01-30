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

## 下一步
1. ~~更新 `ai-context-init` Skill~~（已完成）
2. ~~创建 `ai-context-upgrade` Skill~~（已完成）
3. ~~创建 `ai-context-shared` Skill~~（已完成）
4. ~~创建 `ai-context-migrate` Skill~~（已完成）
5. 创建 `ai-context-lint` Skill
6. 创建 `ai-context-plugin` Skill
