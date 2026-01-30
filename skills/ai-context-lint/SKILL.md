---
name: ai-context-lint
description: 检查项目的 AI Context 是否完整、是否与代码同步。当用户说"检查 ai-context"、"lint ai-context"、"验证 context"，或被 git commit hook 触发时使用此 skill。支持简单检查（结构）和完整检查（内容同步）。
---

# AI Context Lint

检查项目的 AI Context 是否完整、是否与代码同步。

## 前置步骤

请先阅读共享模板以了解格式规范：
- `skills/ai-context-shared/references/claude-md-format.md` — CLAUDE.md 格式规范

## 使用方式

### 检查范围

**1. 检查 git staged 文件（hook 场景）**
```
ai-context-lint --staged
```

**2. 检查指定路径**
```
ai-context-lint --path src/services/
ai-context-lint --path src/services/auth_service.py
```

**3. 检查整个项目**
```
ai-context-lint
```

### 检查深度

**1. 简单检查（默认）**
```
ai-context-lint --simple
```
只检查结构完整性，速度快。

**2. 完整检查**
```
ai-context-lint --full
```
深入检查内容同步性，更彻底但更慢。

### 组合使用

```
ai-context-lint --staged --simple   # hook 场景：快速检查 staged 文件
ai-context-lint --path src/ --full  # 深入检查 src 目录
```

## 检查项

### 简单检查（--simple）

快速验证结构完整性：

**目录级**：
- [ ] 目录是否有 CLAUDE.md
- [ ] CLAUDE.md 是否有必要字段（Path、Purpose、Structure）
- [ ] Structure 中列出的文件/目录是否存在

**文件级**：
- [ ] 代码文件是否有对应的 context（二选一）：
  - 侵入式：文件头部有 `@ai-context-start` ... `@ai-context-end`
  - 独立文件：在 `.ai-context/files.yaml` 中有记录
- [ ] @ai-context 标记是否完整（有 start 必须有 end）

**删除检测**（--staged 模式）：
- [ ] 删除的文件是否已从 files.yaml 或 Structure 中移除

### 完整检查（--full）

在简单检查基础上，增加内容同步性验证：

**目录级**：
- [ ] Structure 是否与目录实际内容一致（无遗漏、无多余）
- [ ] Internal Dependencies 中引用的路径是否存在

**文件级**：
- [ ] @path 是否与文件实际路径一致
- [ ] @provides 是否与代码实际导出一致（需要解析代码）
- [ ] @internal 中引用的模块是否存在

## 工作流程

### 第一步：确定检查范围

```
如果 --staged：
    运行 git diff --cached --name-only 获取 staged 文件列表
    过滤出代码文件和 context 文件
如果 --path：
    使用指定路径
否则：
    使用项目根目录
```

### 第二步：确定检查深度

```
如果 --full：
    执行完整检查
否则：
    执行简单检查（默认）
```

### 第三步：执行检查

遍历检查范围内的文件/目录，执行对应的检查项。

### 第四步：输出结果

**通过**：
```
✅ AI Context 检查通过

检查范围：3 个文件
检查深度：简单检查
```

**不通过**：
```
❌ AI Context 检查未通过

发现 2 个问题：

1. src/services/new_service.py
   缺少 ai-context（无 @ai-context 块，也不在 files.yaml 中）

2. src/services/CLAUDE.md
   Structure 中缺少 new_service.py

建议：
- 为 new_service.py 添加 @ai-context 或更新 files.yaml
- 更新 src/services/CLAUDE.md 的 Structure
```

## Hook 集成

此 skill 设计用于被 Claude Code 的 PreToolUse hook 调用。

当 AI 执行 `git commit` 时，hook 会触发 lint 检查：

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

## 检查逻辑详解

### 判断文件是否需要 context

**需要 context 的文件**：
- 源代码文件（.py、.js、.ts、.go、.java 等）
- 不在忽略列表中

**不需要 context 的文件**：
- 配置文件（.json、.yaml、.toml、.ini 等）
- 文档文件（.md、.txt、.rst 等）
- 资源文件（图片、字体等）
- 测试文件（可配置是否需要）
- 第三方/生成的文件（node_modules、__pycache__、.git 等）

### 判断目录是否需要 CLAUDE.md

**需要 CLAUDE.md 的目录**：
- 包含源代码文件的目录
- 项目根目录

**不需要 CLAUDE.md 的目录**：
- 纯资源目录（images、assets 等）
- 第三方目录（node_modules、vendor 等）
- 隐藏目录（.git、.vscode 等，除了 .ai-context）

### 忽略配置

可以在项目根目录创建 `.ai-context/lint-ignore` 文件，列出要忽略的路径：

```
# 忽略测试文件
tests/

# 忽略特定文件
src/generated_code.py

# 忽略特定模式
*.test.js
```

## 重要说明

1. **默认简单检查** — 平衡速度和覆盖度
2. **hook 用 --staged --simple** — 只检查本次提交，快速反馈
3. **完整检查需要解析代码** — 会根据语言调用不同的解析逻辑
4. **检查不通过时给出明确建议** — 帮助 AI 知道如何修复
5. **支持忽略配置** — 灵活处理特殊情况
