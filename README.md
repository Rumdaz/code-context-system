# AI Context System

帮助 AI 快速理解项目上下文的管理系统。解决 AI 编程中的核心痛点：当 session 结束后，AI 会忘记整个项目的情况，导致重复理解、上下文冗余。

## 核心理念

**说明即代码，代码即说明** — 通过分层的 context 文件，让 AI 能够按需导航、渐进式理解项目结构。

## 系统架构

```
project-root/
├── CLAUDE.md                 ← 项目级：AI 指令 + 项目 context + 讨论记录
├── .ai-context/
│   └── discussions/          ← 细粒度讨论记录（可选）
├── src/
│   ├── CLAUDE.md             ← 目录级 context
│   ├── .ai-context/
│   │   └── files.yaml        ← 文件级 context（独立文件方案）
│   └── services/
│       ├── CLAUDE.md
│       └── auth_service.py   ← 文件头部 @ai-context（侵入式方案）
```

## 三层 Context

| 层级 | 文件 | 内容 |
|------|------|------|
| 项目级 | 根目录 `CLAUDE.md` | 版本、语言、AI 指令、项目信息、讨论记录 |
| 目录级 | 各目录 `CLAUDE.md` | Path、Purpose、Structure、Internal Dependencies |
| 文件级 | `@ai-context` 或 `.ai-context/files.yaml` | @path、@purpose、@provides、@internal |

## 文件级 Context 方案

### 方案 A：独立文件（推荐）

零侵入，不修改源代码。在目录下创建 `.ai-context/files.yaml`：

```yaml
auth_service.py:
  purpose: 用户认证服务
  provides:
    - login(username, password) -> Token
    - verify_token(token) -> User
  internal:
    - /src/models/user
```

### 方案 B：侵入式

在源文件头部添加注释块：

```python
# @ai-context-start
# @path: /src/services/auth_service.py
# @purpose: 用户认证服务
# @provides:
#   - login(username, password) -> Token
#   - verify_token(token) -> User
# @internal:
#   - /src/models/user
# @ai-context-end
```

## 可用 Skills

| Skill | 描述 |
|-------|------|
| `ai-context-init` | 为新项目初始化 AI Context 系统 |
| `ai-context-migrate` | 将已有项目迁移到 AI Context 系统 |
| `ai-context-upgrade` | 升级旧版本到最新版本 |
| `ai-context-shared` | 共享模板（内部使用） |

### 待开发

- `ai-context-lint` — 检查 context 与代码的同步状态
- `ai-context-plugin` — 插件管理（TDD Mode、Code Review Mode 等）

## 使用方式

### 新项目

```
使用 ai-context-init 初始化项目
```

AI 会通过讨论式初始化，与你协商项目结构后生成 context 文件。

### 已有项目

```
使用 ai-context-migrate 迁移项目
```

AI 会分析现有代码结构，与你讨论确认后生成 context 文件。

## 核心原则

1. **只记录「我依赖谁」** — 不记录「谁依赖我」，避免发散
2. **变更历史交给 git** — context 只反映当前状态
3. **按需递归导航** — AI 不一次性加载所有信息
4. **讨论式协作** — 重要决策记录在讨论记录中

## 版本

当前版本：**v0.2.0**

## License

MIT

