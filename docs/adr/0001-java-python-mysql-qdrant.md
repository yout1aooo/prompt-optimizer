# ADR 0001: 采用 Java + Python + MySQL + Qdrant

## 状态

Accepted

## 日期

2026-05-28

## 背景

项目目标是构建一个自动提示词优化器。它需要同时具备：

- 稳定的业务系统能力。
- 快速迭代的 AI/RAG 能力。
- 结构化业务数据存储。
- 语义向量检索能力。

单独使用 Java 会让 AI 实验速度变慢。单独使用 Python 会让业务系统、权限、审计和长期维护压力变大。单独使用 MySQL 不适合作为核心向量数据库。

## 决策

采用以下组合：

```text
Java Spring Boot：业务后端
Python FastAPI：AI Worker
MySQL：业务主库
Qdrant：向量数据库
```

## 理由

### Java Spring Boot

优点：

- 工程化成熟。
- 适合任务、权限、审计、数据库和 API。
- 适合长期维护。

缺点：

- AI 生态更新慢于 Python。
- 做 RAG 实验不够轻便。

### Python FastAPI

优点：

- AI、embedding、RAG、rerank 生态丰富。
- 适合快速实验。
- FastAPI 易于提供服务化接口。

缺点：

- 业务系统工程约束需要额外设计。
- 与 Java 通信会增加部署复杂度。

### MySQL

优点：

- 适合业务数据。
- Java 生态集成成熟。
- 学习和部署成本低。

缺点：

- 不作为核心向量数据库。
- 不适合承担复杂语义召回。

### Qdrant

优点：

- 专用向量数据库。
- Docker 部署简单。
- Python 和 Java 都能接入。
- 支持 payload 过滤，适合按项目隔离检索。

缺点：

- 多维护一个服务。
- 需要设计索引同步和清理策略。

## 结果

项目第一阶段按双服务设计：

```text
Java Backend -> Python Worker
Java Backend -> MySQL
Python Worker -> Qdrant
Python Worker -> Project Files
```

第一阶段可以先不强制使用 Qdrant，先完成关键词检索闭环。第二阶段再增加向量索引和语义召回。
