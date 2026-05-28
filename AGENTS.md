# AGENTS.md

本文件是给后续 AI Coding 工具看的项目协作指令。详细架构知识放在 `docs/`，不要把本文件写成知识库。

## 工作方式

- 修改代码前先阅读 `README.md` 和 `docs/architecture.md`。
- 新增模块前先确认职责属于 `backend-java` 还是 `ai-worker-python`。
- Java 只负责业务系统、任务流、权限、存储和调用 Worker。
- Python 只负责 AI 能力、检索、embedding、rerank 和提示词生成。
- MySQL 只存业务数据和索引元数据，不承担核心向量检索。
- Qdrant 存文件片段向量和 metadata。
- 所有跨服务接口必须先更新 `docs/api-contracts.md`。
- 所有数据库表结构变更必须同步更新 `docs/data-model.md`。
- 涉及提示词链路的改动必须同步更新 `docs/prompt-pipeline.md`。
- 不要在第一阶段引入复杂 Agent 框架，先保持可调试的流水线。

## 编码边界

- `backend-java` 不直接读取任意项目文件，文件扫描能力由 Python Worker 统一承接。
- `ai-worker-python` 不直接管理用户、权限、审计和任务状态。
- 服务之间使用明确 JSON 契约，避免传递自由文本作为唯一结果。
- 检索结果必须保留 `projectId`、`filePath`、`startLine`、`endLine` 和 `score`。
- AI 输出中不确定的信息必须标注为假设，不允许伪造文件和结论。

## 安全要求

- 读取项目文件必须限制在用户配置的项目根目录内。
- 默认忽略 `.git`、`node_modules`、`target`、`build`、`dist`、`.idea`、`.vscode`。
- 默认跳过大文件、二进制文件、密钥文件和环境变量文件。
- 检索到的项目内容进入模型前必须做 prompt injection 风险提示。
- 外部网络搜索不是 MVP 必选能力，启用前必须增加来源标记和审计记录。

## 当前阶段

当前阶段是 MVP 设计和骨架搭建阶段。优先完成：

1. Java 接收优化请求。
2. Java 调用 Python Worker。
3. Python 根据模糊提示词生成意图、关键词、搜索计划。
4. Python 搜索本地项目文件并返回相关片段。
5. Python 生成优化后的提示词。
6. Java 保存并返回结果。
