# CLAUDE.md 格式规范 v0.3

此文档定义了 AI Context System v0.3 中各级 CLAUDE.md 的标准格式。

**v0.3 核心变化**：经验教训和设计决策不再集中在根目录，而是分层存储在对应模块的 CLAUDE.md 中。根目录只保留真正项目级的内容。

---

## 一、YAML Frontmatter

所有 CLAUDE.md 文件必须以 YAML frontmatter 开头：

**根目录**：
```yaml
---
ai-context-version: 0.3.0
language: zh-CN  # 或 en
---
```

**子目录**：
```yaml
---
ai-context-version: 0.3.0
---
```

---

## 二、项目级 CLAUDE.md（根目录）

根目录 CLAUDE.md 保持精简，只包含项目全局信息。

```markdown
---
ai-context-version: 0.3.0
language: zh-CN
---

# AI 指令

## 核心原则
1. **先阅读，后行动** — 修改任何文件前，必须先阅读该文件及其所在目录的 CLAUDE.md
2. **保持 Context 同步** — 修改代码后，同步更新相关的 CLAUDE.md 和 @ai-context
3. **遵循项目规范** — 代码风格、命名规则、目录结构必须与现有代码保持一致

## 阅读链路（所有 Agent 必须遵守）
修改任何文件前，按以下顺序阅读：
1. **目标目录的 CLAUDE.md** — 理解模块职责、该模块的经验教训和设计决策
2. **目标文件的 @ai-context 头部** — 理解文件接口和依赖关系
3. **如有 discussions 链接** — 评估是否需要阅读详细讨论

遇到问题时，先搜索对应模块 CLAUDE.md 的「经验教训」，看是否有类似案例。

## 跨 Session 规则
1. **新 session 开始时**，先阅读本文件了解项目全貌
2. **进入某个模块工作前**，阅读该模块的 CLAUDE.md
3. **做出重要决策时**，记录到对应层级的「设计决策」section
4. **解决了复杂问题时**，记录到对应层级的「经验教训」section

## 知识归属原则
经验教训和设计决策记录在**最相关的层级**：
- 只影响单个模块的 → 记录在该模块的 CLAUDE.md
- 跨模块或项目全局的 → 记录在根目录 CLAUDE.md
- 详细讨论过程 → 记录在 .ai-context/discussions/，CLAUDE.md 中放链接

## 文件操作规则
- 创建新文件前：阅读目标目录的 CLAUDE.md，理解该目录的职责
- 修改文件前：阅读文件头部的 @ai-context（如有）
- 删除文件前：确认没有其他模块依赖该文件（检查 @internal 引用）
- 新建 Python 文件时：在文件顶部添加 @ai-context 注释块

## 测试规范

### 目录结构
测试采用 {模式名} 模式：{一句话说明}
- 源码路径 `{SRC_PATH_PATTERN}` → 测试路径 `{TEST_PATH_PATTERN}`

### 测试框架
{TEST_FRAMEWORK}

### 运行方式
{TEST_COMMAND}

### 测试分类
- **类型 A（AI 独立完成）**：纯逻辑测试，不依赖外部服务。正常编写并运行。
- **类型 B（AI 写骨架，人来运行）**：依赖外部服务或真实环境的测试。标注 `@test-type: manual-run`，不要自己运行。
- **类型 C（人来设计）**：涉及主观判断的验收测试，AI 不主动创建。

### 可读性要求
- 测试命名描述**行为和预期结果**，不描述实现细节
- 每个测试遵循 Arrange / Act / Assert 三段式
- 测试数据有语义，避免无意义字符串

### 模块特殊说明
{MODULE_TEST_NOTES}

## 项目特定规则

{PROJECT_SPECIFIC_RULES}

---

# @ai-context: project-root

## Path
/

## Purpose
{PROJECT_DESCRIPTION}

## Tech Stack
{TECH_STACK}

## Entry Points
{ENTRY_POINTS}

## Structure
{STRUCTURE}

## Internal Dependencies
{DEPENDENCIES}

---

# 经验教训

（仅记录项目全局的经验教训，模块级的记录在对应目录的 CLAUDE.md 中）

---

# 设计决策

### {DATE}: 项目初始化
- **决定**：{TECH_DECISIONS}
- **原因**：{REASONS}
```

---

## 三、目录级 CLAUDE.md

每个主要目录都有自己的 CLAUDE.md，包含模块信息 + 该模块的经验教训和设计决策。

```markdown
---
ai-context-version: 0.3.0
---

# @ai-context: {DIR_NAME}

## Path
{FULL_PATH}

## Purpose
{PURPOSE}

## Structure
[dir] sub_dir/: 子目录说明
[file] some_file.py: 文件说明

## Internal Dependencies
- depends on: {DEPENDENCIES}

## Notes
{OPTIONAL_NOTES}

## 测试说明
{MODULE_TEST_NOTES — 可选，如果该模块有特殊测试要求则填写}
（例如：本模块涉及 LLM 调用，大部分测试属于类型 B。纯逻辑部分可写类型 A 测试。）

---

# 经验教训

（该模块相关的经验教训，初始为空）

---

# 设计决策

（该模块相关的设计决策，初始为空）
```

### 经验教训归属判断

| 问题类型 | 记录位置 |
|----------|----------|
| "这个模块的某个 API 有坑" | 该模块的 CLAUDE.md |
| "两个模块交互时的兼容问题" | 上层公共目录或根目录 |
| "Docker 构建/部署相关" | 根目录 |
| "第三方服务集成的坑" | 集成代码所在模块的 CLAUDE.md |

---

## 四、文件级 Context（@ai-context 注释）

在源代码文件头部添加注释块，使用 `@ai-context-start` 和 `@ai-context-end` 包裹。

### Python

```python
# @ai-context-start
# @path: /src/services/auth_service.py
# @purpose: 用户认证服务，处理登录、登出、token 验证
#
# @provides:
#   - AuthService: 认证服务类
#   - login(username, password) -> Token: 用户登录
#   - verify_token(token) -> User: 验证 token
#
# @internal:
#   - /src/models/user: User 模型
#   - /src/utils/jwt_helper: JWT 工具
#
# @notes:
#   - 重要注意事项（可选）
#
# @ai-context-end
```

### JavaScript / TypeScript

```javascript
// @ai-context-start
// @path: /src/services/authService.ts
// @purpose: 用户认证服务
//
// @provides:
//   - login(username, password): Promise<Token>
//   - verifyToken(token): Promise<User>
//
// @internal:
//   - /src/models/user
//
// @ai-context-end
```

### Go

```go
// @ai-context-start
// @path: /internal/auth/service.go
// @purpose: 用户认证服务
//
// @provides:
//   - AuthService.Login(username, password) (Token, error)
//   - AuthService.VerifyToken(token) (User, error)
//
// @internal:
//   - /internal/models: User 模型
//
// @ai-context-end
```

### 字段说明

| 字段 | 必填 | 说明 |
|------|------|------|
| @path | 是 | 从项目根目录开始的完整路径 |
| @purpose | 是 | 一句话说明文件职责 |
| @provides | 推荐 | 对外提供的类/函数/接口 |
| @internal | 可选 | 依赖的项目内部模块（不含标准库和第三方库） |
| @notes | 可选 | 重要注意事项 |

---

## 五、经验教训格式

### 粗粒度（CLAUDE.md 中）

```markdown
### YYYY-MM-DD: 简短标题

- **现象**：问题表现
- **原因**：根本原因
- **方案**：解决方案
- **详细**：→ .ai-context/discussions/YYYY-MM-DD-topic.md（可选）
```

### 细粒度（.ai-context/discussions/ 中）

```markdown
# YYYY-MM-DD: 标题

## 背景
问题的背景和上下文

## 问题排查
排查过程和发现

## 根本原因
原因分析

## 解决方案
具体的解决方案

## 修改文件
- file1.py: 变更说明
- file2.py: 变更说明
```

---

## 六、设计决策格式

### 粗粒度（CLAUDE.md 中）

```markdown
### YYYY-MM-DD: 简短标题

- **决定**：做了什么决定
- **原因**：为什么这样决定
- **注意**：需要注意的事项（可选）
- **详细**：→ .ai-context/discussions/YYYY-MM-DD-topic.md（可选）
```

---

## 七、目录结构总览

```
project-root/
├── CLAUDE.md                     ← 项目级（精简：AI 指令 + 项目 context + 全局经验/决策）
├── .ai-context/
│   └── discussions/              ← 细粒度讨论记录
├── .claude/
│   ├── agents/                   ← Agent 定义
│   │   ├── context-keeper.md     ← 固定角色
│   │   └── {其他角色}.md
│   └── skills/
│       └── agent-team-run/       ← 通用编排 skill
│           └── SKILL.md
├── src/
│   ├── CLAUDE.md                 ← 目录级（含模块经验/决策）
│   └── services/
│       ├── CLAUDE.md             ← 目录级（含模块经验/决策）
│       └── auth_service.py       ← 文件头部 @ai-context
```
