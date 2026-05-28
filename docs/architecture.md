# 架构分析

## 背景

用户在 AI Coding 中经常只输入一句模糊提示词，例如：

```text
帮我看看登录那块怎么优化
```

这类输入缺少目标、范围、上下文、约束和交付格式。普通提示词优化器只能做语言润色，无法知道项目里真实存在什么文件、模块和业务规则。

本项目要解决的问题是：先理解意图，再检索项目证据，最后生成可以直接交给大模型执行的优化提示词。

## 总体架构

```text
用户 / 前端
   |
   v
Java Spring Boot Backend
   |
   | REST JSON
   v
Python FastAPI AI Worker
   |
   | 文件扫描 / 关键词检索 / embedding / rerank
   v
项目文件系统 + Qdrant

Java Backend -> MySQL
```

## 职责划分

### Java Backend

Java 后端负责稳定的产品系统能力：

- 用户和权限。
- 项目配置。
- 优化任务生命周期。
- MySQL 数据读写。
- 调用 Python Worker。
- 返回结果给前端。
- 历史记录、反馈和审计。

Java 不负责复杂 AI 推理，不直接做 embedding，不直接管理向量库。

### Python AI Worker

Python Worker 负责变化快、实验多的 AI 能力：

- 意图分析。
- 关键词扩展。
- 搜索计划生成。
- 项目文件扫描。
- 文本切片。
- embedding。
- Qdrant 写入和查询。
- 结果重排。
- 提示词编译。
- 输出质量评估。

Python 不负责用户系统、权限、审计和业务主数据。

### MySQL

MySQL 是业务主库，负责存储：

- 项目信息。
- 优化任务。
- 优化结果。
- 文件索引元数据。
- 检索命中记录。
- 用户反馈。
- 审计日志。

MySQL 不作为核心向量数据库。

### Qdrant

Qdrant 是向量数据库，负责存储和召回文件片段向量。

每个向量点的 payload 至少包含：

- `projectId`
- `filePath`
- `language`
- `chunkIndex`
- `startLine`
- `endLine`
- `contentHash`

## 核心链路

```text
1. 用户提交模糊提示词
2. Java 创建 PromptTask
3. Java 调用 Python /optimize
4. Python 生成 IntentFrame
5. Python 生成 SearchPlan
6. Python 搜索项目文件
7. Python 抽取相关片段
8. Python 可选查询 Qdrant
9. Python rerank 结果
10. Python 编译 OptimizedPrompt
11. Java 保存 PromptResult
12. Java 返回结果
```

## 为什么采用 Java + Python

Java 适合做长期运行的后端系统，生态成熟，利于权限、任务、审计和企业集成。

Python 适合做 AI 实验，接入模型、embedding、RAG、rerank 的速度更快。

双栈会增加部署复杂度，但可以换来更好的工程稳定性和 AI 迭代速度。

## 为什么采用 MySQL + Qdrant

MySQL 是业务主库，适合存结构化业务数据。Qdrant 是专用向量数据库，适合做语义召回。

这种组合避免把业务表和向量检索绑死在一个数据库里，也避免 MySQL 在向量检索能力上的限制。

## 第一阶段范围

第一阶段只实现同步调用链路：

```text
Java REST API -> Python Worker -> 文件关键词检索 -> 优化提示词
```

暂不做：

- 复杂 Agent。
- 自动修改代码。
- 多用户权限体系。
- 复杂前端。
- 外部互联网搜索。
- 分布式任务队列。

## 第二阶段范围

第二阶段增加：

- Qdrant 向量索引。
- embedding 缓存。
- 混合检索。
- rerank。
- 用户反馈。
- 后台索引任务。

## 主要风险

- 双服务通信增加调试成本。
- 项目文件过大会导致扫描慢。
- 模型可能被项目文件中的恶意文本干扰。
- 检索结果如果没有来源，会降低可信度。
- 过早引入 Agent 会让系统难以调试。

## 架构原则

- 先流水线，后 Agent。
- 先关键词检索，后向量检索。
- 先单项目，后多项目。
- 先同步接口，后异步任务。
- 所有 AI 结论必须保留来源。
