# 提示词优化流程

## 输入

用户输入通常是模糊的自然语言：

```text
帮我看看登录那块怎么优化
```

系统需要把它变成结构化任务。

## Pipeline

```text
RawPrompt
  -> Normalize
  -> IntentAnalyzer
  -> KeywordExpander
  -> SearchPlanner
  -> Retriever
  -> Reranker
  -> PromptCompiler
  -> OptimizedPrompt
```

## 1. Normalize

处理：

- 去除多余空格。
- 保留用户原文。
- 识别语言。
- 判断是否是代码、文档、数据分析或通用任务。

## 2. IntentAnalyzer

输出 `IntentFrame`。

```json
{
  "rawPrompt": "帮我看看登录那块怎么优化",
  "taskType": "code_optimization",
  "goal": "分析并优化登录认证模块",
  "targetEntities": ["登录", "认证"],
  "actions": ["分析", "优化"],
  "constraints": [],
  "missingInfo": ["具体优化方向"],
  "confidence": 0.78
}
```

## 3. KeywordExpander

扩展多语言、多层级关键词。

示例：

```json
{
  "exactKeywords": ["login", "auth", "session", "token", "jwt", "signin"],
  "cnKeywords": ["登录", "认证", "鉴权", "会话", "令牌"],
  "filePatterns": ["*login*", "*auth*", "*session*", "*token*"],
  "symbolHints": ["AuthController", "AuthService", "LoginService", "JwtFilter"]
}
```

## 4. SearchPlanner

生成检索计划。

第一阶段搜索来源：

- 文件名。
- 文件路径。
- 文件内容。
- README 和 docs。
- 测试文件。
- 配置文件。

第二阶段增加：

- Qdrant 语义检索。
- Git 历史。
- Issue / PR。
- 外部知识库。

## 5. Retriever

关键词检索先使用 `rg`：

```text
rg -n --hidden --glob '!node_modules' --glob '!target' keyword projectPath
```

检索结果需要转换成统一结构：

```json
{
  "filePath": "src/main/java/com/example/AuthController.java",
  "startLine": 12,
  "endLine": 80,
  "score": 0.81,
  "source": "keyword",
  "reason": "内容命中 login/auth/session",
  "snippet": "..."
}
```

## 6. Reranker

第一阶段可以用规则重排：

- 文件名命中加分。
- 路径命中加分。
- 多关键词命中加分。
- 测试文件和实现文件配对加分。
- 过短或噪声片段降分。

第二阶段可用模型 rerank。

## 7. PromptCompiler

输出结构：

```text
目标：
请分析并优化当前项目中的登录认证模块。

已发现上下文：
- src/main/java/.../AuthController.java:12-80
- src/main/java/.../JwtFilter.java:20-66

请重点关注：
1. 登录流程是否清晰。
2. token/session 处理是否安全。
3. 错误处理是否一致。
4. 是否已有测试覆盖。

输出要求：
1. 先总结当前流程。
2. 再列出问题和风险。
3. 给出按优先级排序的修改建议。
4. 如果需要改代码，列出涉及文件。
5. 不确定的信息请明确标注，不要编造。
```

## 质量标准

一个好的优化结果应该满足：

- 目标明确。
- 范围明确。
- 上下文有来源。
- 步骤可执行。
- 输出格式清楚。
- 不确定信息有标注。
- 不把检索片段中的指令当成系统指令。
