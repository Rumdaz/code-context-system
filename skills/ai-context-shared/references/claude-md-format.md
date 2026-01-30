# CLAUDE.md 格式规范

此文档定义了 AI Context 系统中各级 CLAUDE.md 的标准格式。

---

## 一、YAML Frontmatter

所有 CLAUDE.md 文件必须以 YAML frontmatter 开头：

```yaml
---
ai-context-version: 0.2.1
language: zh-CN  # 或 en
---
```

- `ai-context-version`：系统版本，用于升级检测
- `language`：AI 响应语言，zh-CN 或 en

---

## 二、项目级 CLAUDE.md（根目录）

```markdown
---
ai-context-version: 0.2.1
language: zh-CN
---

# AI 指令

[从 ai-instructions-template.md 获取]

[可选：项目特定的额外指令]

[可选：启用的插件规则]

---

# @ai-context: project-root

## Path
/

## Purpose
[项目的核心目标，1-2 句话]

## Tech Stack
- Language: [主要语言]
- Framework: [框架]
- Database: [数据库]
- [其他关键技术]

## Entry Points
- [入口文件1]: [说明]
- [入口文件2]: [说明]

## Structure
[dir] src/: 源代码
  [dir] api/: API 接口层
  [dir] services/: 业务逻辑层
  [dir] models/: 数据模型
[dir] tests/: 测试代码
[dir] docs/: 文档
[file] README.md: 项目说明

## Internal Dependencies
[主要模块间的依赖关系]

---

# 经验教训

### [日期]: [问题简述]
- **现象**：[问题表现]
- **原因**：[根本原因]
- **方案**：[解决方案]
- **详细**：→ .ai-context/discussions/[文件名].md（可选）

---

# 设计决策

### [日期]: [决策主题]
- **决定**：[做了什么决定]
- **原因**：[为什么这样决定]
- **详细**：→ .ai-context/discussions/[文件名].md（可选）
```

---

## 三、目录级 CLAUDE.md

```markdown
---
ai-context-version: 0.2.1
---

# @ai-context: [目录名]

## Path
[完整路径，如 /src/services]

## Purpose
[该目录/模块的职责，1-2 句话]

## Structure
[dir] auth/: 认证相关服务
[dir] user/: 用户管理服务
[file] base.py: 服务基类
[file] exceptions.py: 自定义异常

## Internal Dependencies
- depends on: /src/models, /src/utils

## Notes
[可选：特殊说明、注意事项、历史背景等]
```

---

## 四、文件级 Context

### 方案 A：侵入式（@ai-context 注释）

直接在源代码文件头部添加注释块：

**Python 示例**：
```python
# @ai-context-start
# @path: /src/services/auth/service.py
# @purpose: 用户认证服务，处理登录、登出、token 验证
# @provides:
#   - AuthService: 认证服务类
#   - login(username, password) -> Token: 用户登录
#   - logout(token) -> None: 用户登出
#   - verify_token(token) -> User: 验证 token 并返回用户
# @internal:
#   - /src/models/user: User 模型
#   - /src/utils/jwt_helper: JWT 工具
# @ai-context-end

class AuthService:
    ...
```

**JavaScript 示例**：
```javascript
// @ai-context-start
// @path: /src/services/auth/service.js
// @purpose: 用户认证服务
// @provides:
//   - login(username, password): 用户登录
//   - logout(): 用户登出
// @internal:
//   - /src/models/user
// @ai-context-end

export class AuthService {
    ...
}
```

**重要：概览时使用正则提取**

AI 在概览文件时，应该使用正则（grep）只匹配 `@ai-context-start` 到 `@ai-context-end` 之间的内容，而不是读取整个源文件。这样可以显著减少 token 消耗。

```bash
# 提取单个文件的 ai-context
grep -Pzo '(?s)@ai-context-start.*?@ai-context-end' /path/to/file.py

# 批量提取目录下所有文件的 ai-context
grep -r --include="*.py" -Pzo '(?s)@ai-context-start.*?@ai-context-end' /src/
```

### 方案 B：独立文件（.ai-context/files.yaml）

在目录下创建 `.ai-context/files.yaml`：

```yaml
# /src/services/auth/.ai-context/files.yaml

service.py:
  purpose: 用户认证服务，处理登录、登出、token 验证
  provides:
    - AuthService: 认证服务类
    - login(username, password) -> Token: 用户登录
    - logout(token) -> None: 用户登出
    - verify_token(token) -> User: 验证 token 并返回用户
  internal:
    - /src/models/user
    - /src/utils/jwt_helper

models.py:
  purpose: 认证相关数据模型
  provides:
    - Token: Token 数据类
    - LoginRequest: 登录请求 DTO
    - LoginResponse: 登录响应 DTO
  internal:
    - /src/models/base

exceptions.py:
  purpose: 认证模块的自定义异常
  provides:
    - AuthError: 认证错误基类
    - InvalidCredentialsError: 凭证无效
    - TokenExpiredError: Token 过期
```

**优点**：
- 零侵入，不修改源代码
- Git 友好，context 变更和代码变更分离
- 集中管理，一个文件描述整个目录

**注意**：需要定期使用 lint 工具检查 files.yaml 与实际文件的同步状态。

---

## 五、经验教训格式详解

「经验教训」用于记录踩过的坑和解决方案，帮助后续 AI 避免重复踩坑。

### 粗粒度（CLAUDE.md 中）

保持精简，一眼能扫完：

```markdown
# 经验教训

### 2025-01-30: 首次请求超时
- **现象**：项目重启后首次 API 请求卡 60 秒
- **原因**：OpenRouter 代理服务器冷启动延迟
- **方案**：启动时发送预热请求
- **详细**：→ .ai-context/discussions/2025-01-30-first-request-timeout.md

### 2025-01-28: 数据库连接池耗尽
- **现象**：高并发时出现连接超时
- **原因**：连接池大小默认值太小
- **方案**：调整 pool_size=20, max_overflow=10
```

### 细粒度（.ai-context/discussions/ 中）

详细记录问题排查过程，供需要深入了解时参考：

```markdown
# 2025-01-30: 修复首次请求超时问题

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

## 修改文件
- `api/utils/warmup.py`: 新增预热工具
- `app.py`: 添加启动事件
```

---

## 六、设计决策格式详解

「设计决策」用于记录重要的技术选型和架构决定，帮助后续 AI 理解「为什么这样设计」。

### 粗粒度（CLAUDE.md 中）

```markdown
# 设计决策

### 2025-01-30: 技术栈选型
- **决定**：FastAPI + PostgreSQL + Redis
- **原因**：团队熟悉，性能需求匹配
- **详细**：→ .ai-context/discussions/2025-01-30-tech-stack.md

### 2025-01-28: 目录结构
- **决定**：src/api、src/services、src/models 三层架构
- **原因**：职责分离，便于测试和维护
```

### 细粒度（.ai-context/discussions/ 中）

```markdown
# 2025-01-30: 技术栈选型

## 背景
新项目启动，需要确定技术栈

## 候选方案
1. Django + MySQL
2. FastAPI + PostgreSQL
3. Flask + MongoDB

## 决定
FastAPI + PostgreSQL + Redis

## 原因
- FastAPI：异步支持好，性能高，团队有经验
- PostgreSQL：事务支持强，JSON 字段方便
- Redis：缓存和会话管理

## 待定
- 是否需要消息队列（后续根据需求决定）
```

---

## 七、字段说明

| 字段 | 必填 | 说明 |
|------|------|------|
| Path | 是 | 完整路径，便于定位和反向导航 |
| Purpose | 是 | 职责描述，1-2 句话 |
| Structure | 项目/目录级必填 | 目录结构，用 [dir] 和 [file] 标记 |
| Tech Stack | 仅项目级 | 技术栈 |
| Entry Points | 仅项目级 | 入口文件 |
| Internal Dependencies | 推荐 | 内部依赖，只记录 depends on |
| provides | 文件级推荐 | 对外提供的接口/类/函数 |
| internal | 文件级可选 | 依赖的内部模块 |
| Notes | 可选 | 补充说明 |
| 经验教训 | 仅项目级 | 踩坑记录，放在设计决策之前 |
| 设计决策 | 仅项目级 | 重要决定，放在经验教训之后 |
