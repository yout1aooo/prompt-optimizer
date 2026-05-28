# MVP 路线图

## 目标

用最小成本完成一个能演示价值的闭环：

```text
模糊提示词 -> 项目上下文检索 -> 优化后的提示词
```

## Phase 0：项目骨架

交付物：

- `backend-java` Spring Boot 工程。
- `ai-worker-python` FastAPI 工程。
- `docker-compose.yml`，包含 MySQL 和 Qdrant。
- 两个服务的健康检查接口。

建议接口：

```text
GET /api/health
GET /health
```

## Phase 1：同步优化接口

交付物：

- Java 提供 `POST /api/prompt-tasks`。
- Java 调用 Python `POST /optimize`。
- Python 返回结构化结果。
- Java 保存任务和结果。

验收标准：

- 用户输入一句模糊提示词。
- 返回优化后的提示词。
- 返回相关关键词。
- 返回检索到的文件片段。

## Phase 2：文件检索

交付物：

- Python Worker 支持扫描指定项目目录。
- 默认忽略大目录和二进制文件。
- 支持文件名、路径、内容关键词命中。
- 返回文件路径、行号和片段。

优先实现：

```text
rg keyword projectPath
```

后续再封装 Lucene。

## Phase 3：提示词编译

交付物：

- 根据 `IntentFrame`、`SearchPlan` 和 `RetrievalHit` 生成最终提示词。
- 输出包含目标、上下文、步骤、约束和结果格式。

优化后的提示词模板必须包含：

- 任务目标。
- 已发现的相关文件。
- 需要重点分析的问题。
- 输出格式。
- 不确定性声明。

## Phase 4：Qdrant 语义检索

交付物：

- 文件 chunk。
- embedding 生成。
- 写入 Qdrant。
- 按 `projectId` 过滤检索。
- 与关键词检索结果合并。

验收标准：

- 不输入精确关键词时，也能召回相关文件片段。
- 返回结果包含向量相似度分数。

## Phase 5：用户反馈和质量评估

交付物：

- 用户可对优化结果点赞、点踩、备注。
- 保存反馈。
- 根据反馈改进模板和检索权重。

## 不做清单

MVP 不做以下能力：

- 自动创建 PR。
- 自动修改用户项目代码。
- 浏览器插件。
- 多模型路由。
- 多租户权限。
- 复杂知识图谱。
