# AI Context System v0.2.0 可用插件

## Plugin: TDD Mode

测试驱动开发模式。

```markdown
### Plugin: TDD Mode

#### 规则
1. 实现新功能前，必须先编写对应的单元测试
2. 测试代码放在 tests/ 目录，结构与 src/ 镜像
3. 只有当测试通过后，才能将代码合并到正式模块
4. 修改现有代码前，确保相关测试存在且通过

#### AI 行为约束
- 被要求实现新功能时，先询问或编写测试用例
- 编写完实现代码后，必须运行测试验证
- 测试失败时，不得声称任务完成
```

## Plugin: Code Review Mode

代码审查模式。

```markdown
### Plugin: Code Review Mode

#### 规则
1. 提交前，审查所有变更文件：
   - 代码风格一致性
   - 潜在 bug 或边界情况
   - 性能影响
   - 安全隐患
2. 在 commit message 中记录审查发现
3. 有疑虑时标记给人工审查

#### AI 行为约束
- 任何 git commit 前，先自我审查变更
- 列出审查中发现的潜在问题
- 如有疑虑，询问用户确认
```

## Plugin: Documentation First Mode

文档优先模式。

```markdown
### Plugin: Documentation First Mode

#### 规则
1. 实现前，先编写或更新相关文档
2. API 变更需要先更新 API 文档
3. 新功能需要用户侧文档
4. 保持 README.md 与项目能力同步

#### AI 行为约束
- 添加功能时，先询问文档需求
- 在代码变更前或同时更新文档
- 实现后验证文档准确性
```

## 如何添加自定义插件

用户可以在根目录 `CLAUDE.md` 的 `## 已启用插件` 下添加自定义插件：

```markdown
## 已启用插件

### Plugin: 我的自定义插件

#### 规则
1. 自定义规则 1
2. 自定义规则 2

#### AI 行为约束
- 自定义行为指令
```

**注意**：插件管理由 `ai-context-plugin` skill 负责，使用该 skill 可以方便地添加、移除或列出插件。
