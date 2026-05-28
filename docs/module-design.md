# 模块设计

## Backend Java 模块

```text
backend-java/
├─ controller/
│  ├─ ProjectController
│  └─ PromptTaskController
├─ service/
│  ├─ ProjectService
│  ├─ PromptTaskService
│  ├─ PromptResultService
│  └─ WorkerClient
├─ repository/
│  ├─ ProjectRepository
│  ├─ PromptTaskRepository
│  └─ PromptResultRepository
├─ domain/
│  ├─ Project
│  ├─ PromptTask
│  ├─ PromptResult
│  └─ RetrievalHit
└─ config/
   ├─ WorkerProperties
   └─ WebClientConfig
```

### ProjectController

负责项目配置管理。

第一阶段只需要：

- 创建项目。
- 查询项目。
- 配置项目根路径。

### PromptTaskController

负责提示词优化任务入口。

第一阶段只需要：

- 提交优化任务。
- 查询任务结果。

### WorkerClient

负责调用 Python Worker。

要求：

- 设置超时时间。
- 记录请求 ID。
- 捕获 Worker 错误。
- 不吞掉错误详情。

## Python Worker 模块

```text
ai-worker-python/
├─ app/
│  ├─ main.py
│  ├─ api/
│  │  └─ optimize.py
│  ├─ core/
│  │  ├─ intent_analyzer.py
│  │  ├─ keyword_expander.py
│  │  ├─ search_planner.py
│  │  ├─ file_retriever.py
│  │  ├─ chunker.py
│  │  ├─ embedding_service.py
│  │  ├─ reranker.py
│  │  └─ prompt_compiler.py
│  ├─ schemas/
│  │  ├─ intent.py
│  │  ├─ search.py
│  │  └─ optimize.py
│  └─ settings.py
└─ tests/
```

### IntentAnalyzer

输入原始提示词，输出结构化意图。

输出示例：

```json
{
  "taskType": "code_review",
  "goal": "分析并优化登录认证模块",
  "targetEntities": ["登录", "认证"],
  "actions": ["分析", "优化"],
  "missingInfo": ["具体项目路径", "优化方向"],
  "confidence": 0.78
}
```

### KeywordExpander

根据意图扩展关键词。

示例：

```text
登录 -> login, auth, authentication, signin, session, token, jwt, user
```

### SearchPlanner

生成搜索计划。

包括：

- 精确关键词。
- 语义查询。
- 文件模式。
- 忽略目录。
- 最大文件大小。

### FileRetriever

执行本地项目文件检索。

第一阶段可调用 `rg`，后续可替换为 Lucene。

### PromptCompiler

把意图、检索结果和输出要求组合成最终优化提示词。

要求：

- 保留来源文件。
- 明确任务步骤。
- 明确输出格式。
- 明确不确定信息。
