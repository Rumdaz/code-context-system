---
name: ai-context-shared
description: AI Context 系统的共享模板和格式定义。此 skill 不直接被用户调用，而是供其他 ai-context-* skill 引用。
version: 0.2.0
internal: true
---

# AI Context Shared Templates

此 skill 包含 AI Context 系统的共享资源，供以下 skill 引用：
- ai-context-init
- ai-context-migrate
- ai-context-upgrade
- ai-context-lint

## 包含的 References

### ai-instructions-template.md
AI 指令模板，定义了 AI 在项目中应该遵循的规则和行为准则。

### claude-md-format.md
CLAUDE.md 文件的格式规范，包括：
- YAML frontmatter 结构
- 项目级、目录级的 section 定义
- 文件级 @ai-context 的格式（侵入式方案）
- .ai-context/files.yaml 的格式（独立文件方案）

### plugins.md
可选插件的定义，包括 TDD Mode、Code Review Mode 等。

## 使用方式

其他 skill 在 SKILL.md 中引用：

```
请先阅读 ai-context-shared skill 的 references：
- skills/ai-context-shared/references/ai-instructions-template.md
- skills/ai-context-shared/references/claude-md-format.md
```
