# Prompt Optimizer

Prompt Optimizer 是一个自动提示词优化器项目。目标是把用户输入的模糊提示词，结合项目代码、文档、文件和历史上下文，生成一个可执行、可追溯、带约束的高质量提示词。

## 项目定位

本项目不是简单的提示词润色工具，而是一个面向 AI Coding 和项目理解的提示词编译系统。

核心能力：

- 理解用户模糊意图。
- 自动扩展关键词和相关概念。
- 搜索项目文件、文档、配置、测试和历史数据。
- 抽取与任务相关的上下文片段。
- 生成结构化的优化提示词。
- 给出引用来源，避免凭空编造。

## 推荐技术栈

| 层级 | 技术 |
| --- | --- |
| Java 后端 | Java 21, Spring Boot |
| Python AI Worker | Python 3.12, FastAPI |
| 业务数据库 | MySQL 8.x |
| 向量数据库 | Qdrant |
| 文件检索 | ripgrep, 后期可接 Lucene |
| 文档解析 | Apache Tika 或 Python 解析库 |
| 前端 | Vue / React，MVP 可暂缓 |
| 部署 | Docker Compose |

## 目录规划

```text
prompt-optimizer/
├─ backend-java/              # Spring Boot 主服务
├─ ai-worker-python/          # FastAPI AI 能力服务
├─ web/                       # 前端界面，后续添加
├─ docs/                      # 架构和开发文档
├─ storage/                   # 本地索引、缓存、临时文件
├─ docker-compose.yml         # 本地开发环境
├─ CLAUDE.md                  # 给 AI Coding 工具看的协作指令
└─ todo.md                    # 项目任务列表
```

## 第一阶段目标

MVP 只做一个闭环：

```text
用户输入模糊提示词
  -> Java 接收请求并创建任务
  -> Python 分析意图和扩展关键词
  -> Python 搜索项目文件
  -> Python 生成优化提示词
  -> Java 保存结果并返回
```

第一阶段不追求完整 Agent，不追求复杂前端，不追求全自动修改代码。先把“模糊提示词变成带项目上下文的清晰提示词”跑通。

## 关键文档

- [架构分析](docs/architecture.md)
- [MVP 路线图](docs/mvp-roadmap.md)
- [模块设计](docs/module-design.md)
- [接口契约](docs/api-contracts.md)
- [数据模型](docs/data-model.md)
- [提示词优化流程](docs/prompt-pipeline.md)
- [AI Coding 指南](docs/ai-coding-guide.md)
- [安全注意事项](docs/security-notes.md)
- [技术决策记录](docs/adr/0001-java-python-mysql-qdrant.md)
