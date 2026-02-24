# 测试规范模板 v0.3

此文档定义 AI Context System 中测试用例的分类标准、目录规范和可读性要求。

**核心定位**：测试是人类理解 AI 代码的窗口。测试的可读性比覆盖率更重要。

---

## 一、测试分类

所有测试必须明确属于以下三类之一。Agent 在写测试前必须判断分类，并严格遵守边界。

### 类型 A：AI 可独立完成

不依赖外部服务、不需要启动进程，mock 有明确意义的测试。

**典型场景**：
- 纯函数 / 工具函数的输入输出
- 数据转换、格式化、解析逻辑
- 状态机、流程控制逻辑
- 配置校验、参数验证
- 错误处理路径

**Agent 行为**：编写测试 → 运行测试 → 确认通过

### 类型 B：AI 写骨架，人来运行

依赖外部服务、需要真实环境、mock 会失去测试意义的测试。

**典型场景**：
- LLM / Agent prompt 效果验证
- 需要启动服务的 API 集成测试
- 数据库读写的端到端流程
- 第三方 API 的真实调用验证
- 需要特定硬件/环境的测试

**Agent 行为**：
1. 编写完整的测试代码（包括断言）
2. 在测试文件头部标注 `# @test-type: manual-run`
3. 在测试函数的 docstring 中说明：运行前提条件、需要启动的服务、预期的人工判断点
4. **不要自己运行**

**标注格式**：

```python
# @test-type: manual-run
# @requires: 启动 FastAPI 服务 (uvicorn main:app)
# @requires: 配置 OPENAI_API_KEY 环境变量

class TestAgentPromptQuality:
    """
    人工运行测试：验证 Agent prompt 的输出质量。

    运行前提：
    1. 启动服务：uvicorn main:app --port 8000
    2. 设置环境变量：export OPENAI_API_KEY=xxx

    人工判断点：
    - test_response_relevance: 需要人工评估回复是否切题
    - test_tone_consistency: 需要人工评估语气是否一致
    """
```

### 类型 C：人来设计和执行

涉及主观判断、用户体验、或需要领域专业知识的验证。

**典型场景**：
- 验收测试 / UAT
- LLM 输出质量的主观评估
- 用户体验 / 交互流程验证
- 性能基准测试的标准制定

**Agent 行为**：不主动创建。如果在开发过程中识别出需要类型 C 测试的场景，在对应目录的 CLAUDE.md 经验教训中记录建议。

---

## 二、目录规范

测试目录结构必须在 init 阶段确认，并写入根目录 CLAUDE.md 的 AI 指令中。

### 常见模式（init 时选择一种）

**模式 A：顶层 tests 目录，mirror 源码结构**

```
project-root/
├── src/
│   ├── services/
│   │   └── auth_service.py
│   └── utils/
│       └── jwt_helper.py
└── tests/
    ├── conftest.py
    ├── services/
    │   └── test_auth_service.py
    └── utils/
        └── test_jwt_helper.py
```

**模式 B：测试与源码同级**

```
project-root/
└── src/
    ├── services/
    │   ├── auth_service.py
    │   ├── auth_service_test.py      # Go 风格
    │   └── __tests__/                # JS 风格
    │       └── auth_service.test.ts
    └── utils/
        └── jwt_helper.py
```

### 强制规则

无论选择哪种模式，以下规则不可违反：

1. **测试文件位置必须可从源文件路径推导出来** — 看到 `src/services/auth_service.py`，必须能立即知道测试在哪
2. **不允许在随机位置创建测试文件** — 违反目录规范的测试文件应被 Context Keeper 标记
3. **测试文件命名必须包含源文件名** — `test_auth_service.py`、`auth_service_test.go`、`auth_service.test.ts`

### 写入 CLAUDE.md 的格式

在根目录 CLAUDE.md 的「AI 指令 → 项目特定规则」中加入：

```markdown
## 测试规范

### 目录结构
测试采用 {模式名} 模式：{一句话说明}
- 源码路径 `src/x/y.py` → 测试路径 `tests/x/test_y.py`

### 测试框架
{pytest / jest / go test / ...}

### 运行方式
{pytest tests/ / npm test / go test ./... / ...}
```

---

## 三、可读性标准

### 测试命名

测试函数名必须描述**行为和预期结果**，而不是实现细节。

```python
# ❌ 差：描述实现
def test_validate_function():
def test_auth_service_method():
def test_process():

# ✅ 好：描述行为
def test_expired_token_returns_unauthorized():
def test_empty_username_raises_validation_error():
def test_successful_login_returns_jwt_token():
```

### 测试结构

每个测试必须有清晰的三段式结构，用注释或空行分隔：

```python
def test_expired_token_returns_unauthorized():
    # Arrange — 准备测试数据
    token = create_token(expired=True)

    # Act — 执行被测行为
    result = auth_service.verify_token(token)

    # Assert — 验证预期结果
    assert result.status == 401
    assert "expired" in result.message
```

### describe / context 组织（适用于 JS/TS）

测试文件整体应读起来像一份行为说明书：

```typescript
describe('AuthService', () => {
  describe('login', () => {
    it('returns JWT token on valid credentials', () => { ... })
    it('throws UnauthorizedError on wrong password', () => { ... })
    it('locks account after 5 failed attempts', () => { ... })
  })

  describe('verifyToken', () => {
    it('returns user info for valid token', () => { ... })
    it('returns unauthorized for expired token', () => { ... })
  })
})
```

### 测试数据

- 测试数据的值应有语义，避免无意义的随机字符串
- 使用 fixture 或 factory 模式管理复杂测试数据
- mock 对象的行为要在测试中可见，不要藏在外部文件里

```python
# ❌ 差：无语义的测试数据
user = User(name="aaa", email="bbb@ccc.com")

# ✅ 好：有语义的测试数据
user = User(name="张三", email="zhangsan@example.com")
expired_user = User(name="已过期用户", email="expired@example.com", status="inactive")
```

---

## 四、与 Agent 体系的集成

### Agent 定义中的测试约束

在每个有 Write/Edit/Bash 权限的 agent 定义中，加入测试规范：

```markdown
## 测试要求

1. 新增功能必须附带测试
2. 写测试前先判断测试分类（A/B/C），在对应区域创建
3. 测试文件必须放在项目约定的测试目录中（见根 CLAUDE.md 的测试规范）
4. 类型 B 测试不要运行，标注 @test-type: manual-run
5. 测试命名必须描述行为和预期结果
```

### Context Keeper 的测试检查

Context Keeper 在流程最后应增加以下检查：

```
测试完整性检查：
- [ ] 新增/修改的代码是否有对应测试
- [ ] 测试文件是否在正确的目录位置
- [ ] 测试分类标注是否正确（特别是类型 B 是否标了 manual-run）
- [ ] 测试命名是否描述了行为而非实现
```

### 目录级 CLAUDE.md 中的测试信息

如果某个模块有特殊的测试注意事项，记录在该目录的 CLAUDE.md 中：

```markdown
## 测试说明

本模块涉及 LLM 调用，大部分测试属于类型 B（AI 写骨架，人来运行）。
纯逻辑部分（prompt 模板拼接、参数校验）可以写类型 A 测试。

不要尝试 mock LLM 的返回值来测试 prompt 效果——这种 mock 没有意义。
```
