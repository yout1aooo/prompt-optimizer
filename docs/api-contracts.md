# 接口契约

## Java Backend API

### 创建项目

```http
POST /api/projects
Content-Type: application/json
```

请求：

```json
{
  "name": "demo-project",
  "rootPath": "D:/projects/demo"
}
```

响应：

```json
{
  "id": "project_001",
  "name": "demo-project",
  "rootPath": "D:/projects/demo",
  "createdAt": "2026-05-28T18:00:00+08:00"
}
```

### 提交优化任务

```http
POST /api/prompt-tasks
Content-Type: application/json
```

请求：

```json
{
  "projectId": "project_001",
  "rawPrompt": "帮我看看登录那块怎么优化",
  "mode": "code_assist"
}
```

响应：

```json
{
  "taskId": "task_001",
  "status": "SUCCEEDED",
  "result": {
    "optimizedPrompt": "请分析当前项目中的登录认证流程...",
    "keywords": ["login", "auth", "session", "token", "jwt"],
    "relatedFiles": [
      {
        "filePath": "src/main/java/com/example/AuthController.java",
        "startLine": 12,
        "endLine": 80,
        "score": 0.91,
        "reason": "文件名和内容均命中 auth/login 相关关键词"
      }
    ]
  }
}
```

## Python Worker API

### 健康检查

```http
GET /health
```

响应：

```json
{
  "status": "UP"
}
```

### 优化提示词

```http
POST /optimize
Content-Type: application/json
```

请求：

```json
{
  "requestId": "req_001",
  "projectId": "project_001",
  "projectPath": "D:/projects/demo",
  "rawPrompt": "帮我看看登录那块怎么优化",
  "mode": "code_assist",
  "options": {
    "maxFiles": 20,
    "maxChunks": 12,
    "useVectorSearch": false
  }
}
```

响应：

```json
{
  "requestId": "req_001",
  "intent": {
    "taskType": "code_optimization",
    "goal": "分析并优化登录认证模块",
    "targetEntities": ["登录", "认证"],
    "actions": ["分析", "优化"],
    "confidence": 0.78
  },
  "searchPlan": {
    "exactKeywords": ["login", "auth", "session", "token", "jwt"],
    "semanticQueries": ["登录认证流程", "用户会话管理", "令牌校验逻辑"],
    "filePatterns": ["*auth*", "*login*", "*session*", "*token*"]
  },
  "retrievalHits": [
    {
      "filePath": "src/main/java/com/example/AuthController.java",
      "startLine": 12,
      "endLine": 80,
      "score": 0.91,
      "source": "keyword",
      "reason": "文件名和内容均命中 auth/login 相关关键词",
      "snippet": "..."
    }
  ],
  "optimizedPrompt": {
    "title": "分析并优化登录认证模块",
    "content": "请基于以下项目上下文分析登录认证流程...",
    "assumptions": ["当前只基于本地文件检索结果判断，未访问外部系统"]
  }
}
```

## 错误响应

统一格式：

```json
{
  "errorCode": "PROJECT_PATH_NOT_ALLOWED",
  "message": "项目路径不在允许访问范围内",
  "requestId": "req_001"
}
```

常见错误码：

| 错误码 | 含义 |
| --- | --- |
| `PROJECT_NOT_FOUND` | 项目不存在 |
| `PROJECT_PATH_NOT_ALLOWED` | 项目路径不允许访问 |
| `WORKER_UNAVAILABLE` | Python Worker 不可用 |
| `PROMPT_ANALYSIS_FAILED` | 意图分析失败 |
| `FILE_RETRIEVAL_FAILED` | 文件检索失败 |
| `MODEL_PROVIDER_FAILED` | 模型服务调用失败 |
