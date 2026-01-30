---
name: ai-context-migrate
description: 将已有项目迁移到 AI Context 管理系统 v0.2.1。当用户说"迁移到 ai-context"、"migrate to ai-context"、"给现有项目添加 ai-context"，或想为已有代码库添加 AI 友好的上下文管理时使用此 skill。采用讨论式分析，与用户协商后再生成 context 文件。
---

# AI Context Migrate

将已有项目迁移到 AI Context 管理系统 v0.2.1。

## 前置步骤

请先阅读共享模板以了解格式规范：
- `skills/ai-context-shared/references/ai-instructions-template.md` — AI 指令模板
- `skills/ai-context-shared/references/claude-md-format.md` — CLAUDE.md 格式规范

## 与 init 的区别

| 方面 | init | migrate |
|------|------|---------|
| 场景 | 新项目，从零开始 | 已有项目，代码已存在 |
| 核心动作 | 规划结构 | 分析现有代码 |
| 用户输入 | 描述想法 | 解释现状和历史 |

## 工作流程

### 第一步：选择语言

同 init，确认 AI 响应语言（zh-CN / en）。

### 第二步：扫描项目结构

1. 读取项目根目录结构
2. 识别关键文件：
   - 配置文件（package.json, pyproject.toml, go.mod 等）
   - README.md
   - 入口文件
3. 生成目录树概览展示给用户

### 第三步：讨论式分析（核心）

**全程需要用户参与**，因为：
- 代码可能是「屎山」，命名和结构不清晰
- 有些目录可能是历史遗留，已废弃
- 只有用户知道哪些是核心、哪些是包袱

#### 3.1 展示概览并提问

展示扫描结果，针对疑点提问：

```
我扫描了项目结构，有几个问题想确认：

1. 这几个目录看起来职责相似：
   - src/utils/
   - src/helpers/
   - lib/common/
   它们的区别是什么？有些是历史遗留吗？

2. 这个 /legacy 目录还在使用吗？

3. 入口文件是 main.py 还是 app.py？还是两个都是？

4. 我看到有 tests/ 和 test/，哪个是正在用的？
```

#### 3.2 用户回答后整理

根据用户回答，整理出：
- 核心目录（需要详细描述）
- 辅助目录（简要描述）
- 废弃/忽略目录（不生成 context）
- 技术栈确认
- 入口点确认

#### 3.3 可选：深度分析

用户可以指定某些目录需要深入分析：

```
用户：src/services/ 这个目录比较复杂，帮我详细分析一下

AI：好的，我来读取 src/services/ 下的文件...
[读取关键文件内容]

分析结果：
- auth_service.py: 处理用户认证，依赖 models/user
- payment_service.py: 支付处理，依赖外部 Stripe API
- notification_service.py: 通知服务，看起来有些代码重复...

有几个问题：
1. auth_service.py 和 user_service.py 都有用户相关逻辑，是否有重叠？
2. notification_service.py 里有很多注释掉的代码，还需要吗？
```

**深度分析的讨论记录要保存**，方便后续 AI 理解项目历史。

### 第四步：确认迁移方案

总结讨论结果，确认迁移方案：

```
基于我们的讨论，迁移方案如下：

## 将生成的 CLAUDE.md
- /CLAUDE.md（项目根）
- /src/CLAUDE.md
- /src/api/CLAUDE.md
- /src/services/CLAUDE.md
- /src/models/CLAUDE.md
- /tests/CLAUDE.md

## 将忽略的目录
- /legacy（已废弃）
- /scripts/deprecated/

## 文件级 Context 方案
- 默认使用：独立文件（.ai-context/files.yaml）
- 或可选：侵入式（@ai-context 注释）

确认后我开始生成文件。
```

### 第五步：选择文件级 Context 方案

询问用户偏好：

**方案 A：独立文件（推荐，零侵入）**
- 在需要的目录创建 `.ai-context/files.yaml`
- 不修改任何源代码
- 适合企业项目、Code Review 严格的场景

**方案 B：侵入式注释**
- 在源文件头部添加 `@ai-context-start` ... `@ai-context-end` 块
- context 和代码紧邻，同步性强
- 适合个人项目、小团队

**注意**：用户也可以选择暂时不做文件级，只做目录级。

### 第六步：生成文件

按确认的方案生成：

1. **根目录 CLAUDE.md**
   - YAML frontmatter（版本、语言）
   - AI 指令（从 shared 模板获取）
   - 项目 context（基于分析结果）
   - 经验教训（初始为空或记录已知问题）
   - 设计决策（记录迁移分析过程）

2. **子目录 CLAUDE.md**
   - 按讨论确认的目录生成
   - 职责描述基于分析和讨论

3. **`.ai-context/discussions/` 目录**
   - 创建目录结构
   - 保存详细的迁移分析讨论

4. **文件级 Context（如果选择）**
   - 方案 A：创建 `.ai-context/files.yaml`
   - 方案 B：提示用户将逐步添加侵入式注释（或批量添加）

### 第七步：完成提示

迁移完成后提示：

```
迁移完成！已创建：
- 6 个 CLAUDE.md 文件
- 3 个 .ai-context/files.yaml 文件
- 1 个 .ai-context/discussions/ 目录

后续建议：
1. 运行 `ai-context-lint` 检查完整性
2. 使用 `ai-context-plugin` 添加所需插件（如 TDD Mode）
3. 在开发过程中保持 context 同步更新
4. 遇到问题解决后记录到「经验教训」
5. 做出重要决策后记录到「设计决策」
```

## 文件级 Context 详细说明

### 方案 A：独立文件（.ai-context/files.yaml）

```yaml
# /src/services/.ai-context/files.yaml

auth_service.py:
  purpose: 用户认证服务
  provides:
    - AuthService: 认证服务类
    - login(username, password) -> Token: 用户登录
    - verify_token(token) -> User: 验证 token
  internal:
    - /src/models/user
    - /src/utils/jwt_helper

payment_service.py:
  purpose: 支付处理服务
  provides:
    - PaymentService: 支付服务类
    - create_charge(amount, token) -> Charge: 创建支付
  internal:
    - /src/models/order
  external:
    - Stripe API
```

### 方案 B：侵入式（@ai-context 注释）

在源文件头部添加：

```python
# @ai-context-start
# @path: /src/services/auth_service.py
# @purpose: 用户认证服务
# @provides:
#   - AuthService: 认证服务类
#   - login(username, password) -> Token: 用户登录
#   - verify_token(token) -> User: 验证 token
# @internal:
#   - /src/models/user: User 模型
#   - /src/utils/jwt_helper: JWT 工具
# @ai-context-end

class AuthService:
    ...
```

**重要：概览时使用正则提取**

使用侵入式方案时，AI 概览文件应使用正则（grep）只提取 `@ai-context-start` 到 `@ai-context-end` 之间的内容，不读取整个源文件：

```bash
# 提取单个文件的 ai-context
grep -Pzo '(?s)@ai-context-start.*?@ai-context-end' /path/to/file.py

# 批量提取目录下所有文件的 ai-context
grep -r --include="*.py" -Pzo '(?s)@ai-context-start.*?@ai-context-end' /src/
```

这样可以显著减少 token 消耗，只在需要深入阅读时才读取完整文件。

## 记录保存

### 粗粒度（CLAUDE.md）

使用「经验教训」和「设计决策」两个 section：

```markdown
# 经验教训

（迁移时如果发现已知问题，记录在此）

---

# 设计决策

### 2025-01-30: 项目迁移分析
- **决定**：生成 6 个目录级 CLAUDE.md，使用独立文件方案
- **原因**：企业项目，需要零侵入
- **详细**：→ .ai-context/discussions/2025-01-30-migrate-analysis.md

### 2025-01-30: 目录整理
- **决定**：utils/ 和 helpers/ 保持现状，暂不合并
- **原因**：涉及面太广，风险较大
```

### 细粒度（.ai-context/discussions/）

较长的分析讨论保存到独立文件：

```
.ai-context/
├── discussions/
│   └── 2025-01-30-migrate-analysis.md
└── files.yaml
```

## 重要说明

1. **讨论优先** — 不急于生成，先分析和讨论
2. **用户参与** — 浅层和深层分析都需要用户确认
3. **经验教训优先** — 放在设计决策之前，方便快速扫描
4. **记录精简** — 粗粒度保持简洁，详细内容链接到 discussions 目录
5. **零侵入可选** — 默认推荐独立文件方案，避免修改源码
6. **渐进式** — 可以先做目录级，文件级后续补充
7. **lint 提示** — 完成后提示用户可运行 lint 检查
