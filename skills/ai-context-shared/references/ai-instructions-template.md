# AI Instructions 模板

此模板用于生成根目录 CLAUDE.md 中的 AI 指令部分。

---

## 模板内容

```markdown
# AI 指令

## 核心原则
1. **先阅读，后行动** — 修改任何文件前，必须先阅读该文件及其所在目录的 CLAUDE.md
2. **保持 Context 同步** — 修改代码后，同步更新相关的 CLAUDE.md 和 @ai-context
3. **遵循项目规范** — 代码风格、命名规则、目录结构必须与现有代码保持一致

## 文件操作规则
- 创建新文件前：阅读目标目录的 CLAUDE.md，理解该目录的职责
- 修改文件前：阅读文件头部的 @ai-context（如有）或 .ai-context/files.yaml
- 删除文件前：确认没有其他模块依赖该文件（检查 @internal 引用）

## Context 层级
1. **项目级**：根目录 CLAUDE.md — 整体架构和规范
2. **目录级**：各目录 CLAUDE.md — 模块职责和内部结构
3. **文件级**：@ai-context 注释或 .ai-context/files.yaml — 具体文件的接口说明

## 讨论记录
- 重要的设计讨论记录在「AI 讨论记录」section
- 跨会话时，先阅读讨论记录了解历史决策
```

---

## 使用说明

生成 CLAUDE.md 时，将上述模板内容放在文件开头（YAML frontmatter 之后）。

可根据项目特点增加额外的指令，如：
- 特定的代码规范要求
- 测试覆盖率要求
- 提交信息格式
- 分支管理策略
