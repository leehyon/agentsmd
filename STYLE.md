# 代码风格与提交规范

> 项目已有规范、linter 或 formatter 配置优先；仅在项目无相关约定时，采用本文默认值。工作流程与操作授权遵循 [AGENTS.md](AGENTS.md)。

## 1. 代码风格（无项目配置时的默认值）

适用于 Python、C、C++ 和 TypeScript；如项目已有 formatter 或既定风格，以项目为准。

| 规范项 | Python | C / C++ | TypeScript |
|---|---|---|---|
| 缩进 | 4 空格 | 4 空格 | 2 空格 |
| 行宽 | 100 字符 | 100 字符 | 100 字符 |
| 大括号 | 不适用 | 左括号同行，右括号独立一行 | 左括号同行，右括号独立一行 |
| 分号 | 不使用 | 按语言要求使用 | 语句末尾使用 |
| 引号 | 统一使用双引号 | 字符串用双引号，字符用单引号 | 字符串用单引号，插值用模板字符串 |
| 尾逗号 | 多行集合与参数列表使用 | 允许时在多行初始化与枚举列表使用 | 多行集合与参数列表使用 |
| 导入 / 包含 | 按标准库、第三方、本地分组；禁止通配符导入 | 按需包含；头文件使用 include guard 或 `#pragma once` | 外部与本地分组；使用具名导入，纯类型用 `import type` |

### 命名约定

| 元素 | Python | C / C++ | TypeScript |
|---|---|---|---|
| 变量与函数 | `snake_case`（`user_name`、`get_user_by_id`） | `snake_case`（`user_name`、`get_user_by_id`） | `camelCase`（`userName`、`getUserById`） |
| 类 / 类型 | `PascalCase`（`UserService`） | `PascalCase`（`UserService`） | `PascalCase`（`UserService`） |
| 常量 | `UPPER_SNAKE_CASE`（`MAX_RETRY_COUNT`） | `UPPER_SNAKE_CASE`（`MAX_RETRY_COUNT`） | 全局固定常量用 `UPPER_SNAKE_CASE`，其余用 `camelCase` |
| 文件 / 模块 | `snake_case`（`user_service.py`） | `snake_case`（`user_service.h`） | `kebab-case`（`user-service.ts`） |

- 使用表意清晰的命名，避免语言或实现保留标识符（如 C/C++ 中以双下划线开头）。
- 删除已废弃的注释代码，历史记录交由版本控制管理。

## 2. 文档注释

代码与文档注释默认使用英文。仅为对外暴露的公共 API 或调用方不易理解的契约补充文档注释，避免为显而易见的内部实现编写样板注释：

- **C / C++**：Doxygen
- **Python**：docstring
- **TypeScript**：TSDoc

```cpp
/**
 * @brief Finds a user by ID.
 * @param user_id User ID.
 * @return The user, or nullptr if not found.
 */
const User* find_user(int user_id);
```

## 3. Commit 信息格式

使用 [Conventional Commits](https://www.conventionalcommits.org/) 或同类结构化格式。优先使用英文：**标题必须为英文**，正文视项目约定与上下文决定：

```text
<type>(<scope>): <short English summary>

<optional body: explain what and why, not how>

<optional footer: breaking changes, issue references>
```

| Type | 适用场景 |
|---|---|
| `feat` | 新增功能 |
| `fix` | 修复缺陷 |
| `docs` | 仅修改文档 |
| `refactor` | 重构（既非新功能也非缺陷修复） |
| `test` | 新增或修改测试 |
| `chore` | 构建、CI 或工具配置变更 |

示例：

```text
feat(auth): add JWT token refresh endpoint

Implements automatic token refresh when the access token expires.
Refresh tokens are stored in HTTP-only cookies.

Closes #42
```

## 4. Pull Request 格式

- **语言要求**：优先使用英文；**PR 标题必须为英文**，正文视项目约定与上下文决定。
- **PR 标题**：与 Commit 格式一致，采用 `<type>(<scope>): <short English summary>`。
- **PR 描述模板**：

```markdown
## What

Brief description of what this PR changes.

## Why

Context and motivation for the change.

## How

Key implementation decisions (not a line-by-line walkthrough).

## Testing

How the changes were tested. Include commands to reproduce.

## Checklist

- [ ] Tests pass locally
- [ ] Documentation updated (if applicable)
- [ ] No unrelated changes included
```
