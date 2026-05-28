# AI Coding 指南

## 给后续 AI 的第一句话

如果后续使用 AI Coding 工具继续开发，可以先发送：

```text
请先阅读 README.md、CLAUDE.md、docs/architecture.md、docs/api-contracts.md 和 docs/mvp-roadmap.md，然后按照 todo.md 的第一阶段任务搭建项目骨架。
```

## 推荐开发顺序

1. 创建 `backend-java` Spring Boot 工程。
2. 创建 `ai-worker-python` FastAPI 工程。
3. 添加 `docker-compose.yml`，启动 MySQL 和 Qdrant。
4. Java 实现项目和任务基础 API。
5. Python 实现 `/health` 和 `/optimize`。
6. Java 通过 HTTP 调用 Python。
7. Python 实现关键词扩展和本地文件检索。
8. Python 实现提示词编译。
9. Java 保存结果到 MySQL。
10. 增加基础测试。

## 推荐首批代码任务

### 任务 1：搭建 Spring Boot

要求：

- Java 21。
- Spring Boot 3.x。
- Web。
- Validation。
- MySQL Driver。
- MyBatis Plus 或 Spring Data JPA 二选一。
- 提供 `GET /api/health`。

### 任务 2：搭建 FastAPI

要求：

- Python 3.12。
- FastAPI。
- Pydantic。
- 提供 `GET /health`。
- 提供 `POST /optimize`。

### 任务 3：实现 WorkerClient

要求：

- Java 使用 WebClient 或 RestClient 调用 Python。
- 超时时间可配置。
- 请求和响应结构独立定义 DTO。
- 失败时返回明确错误。

### 任务 4：实现 Python 检索 MVP

要求：

- 根据 rawPrompt 扩展关键词。
- 调用 `rg` 搜索项目目录。
- 忽略常见大目录。
- 返回最多 20 个命中文件片段。

### 任务 5：实现提示词模板

要求：

- 输出目标。
- 输出相关文件。
- 输出分析步骤。
- 输出结果格式。
- 输出假设和不确定信息。

## AI 开发注意事项

- 不要一次性生成过大的系统。
- 每次只实现一个闭环。
- DTO 字段要和 `docs/api-contracts.md` 保持一致。
- 修改数据库结构要同步 `docs/data-model.md`。
- 修改 AI pipeline 要同步 `docs/prompt-pipeline.md`。
- 不要让 Java 和 Python 重复实现同一套复杂逻辑。
- 检索和提示词生成优先写可读代码，不要过早抽象。

## 验收用例

输入：

```text
帮我看看登录那块怎么优化
```

期望输出：

- 识别任务是代码优化。
- 扩展出 login/auth/session/token/jwt 等关键词。
- 返回项目中相关文件。
- 生成一个可以直接交给 AI Coding 工具执行的优化提示词。
