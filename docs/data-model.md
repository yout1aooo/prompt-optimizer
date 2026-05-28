# 数据模型

## MySQL 表设计草案

### projects

项目配置表。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | varchar(64) | 主键 |
| name | varchar(128) | 项目名称 |
| root_path | varchar(1024) | 项目根路径 |
| status | varchar(32) | 状态 |
| created_at | datetime | 创建时间 |
| updated_at | datetime | 更新时间 |

### prompt_tasks

提示词优化任务表。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | varchar(64) | 主键 |
| project_id | varchar(64) | 项目 ID |
| raw_prompt | text | 用户原始提示词 |
| mode | varchar(64) | 任务模式 |
| status | varchar(32) | 任务状态 |
| error_message | text | 错误信息 |
| created_at | datetime | 创建时间 |
| updated_at | datetime | 更新时间 |

状态建议：

```text
PENDING
RUNNING
SUCCEEDED
FAILED
```

### prompt_results

提示词优化结果表。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | varchar(64) | 主键 |
| task_id | varchar(64) | 任务 ID |
| optimized_prompt | longtext | 优化后的提示词 |
| intent_json | json | 意图分析结果 |
| search_plan_json | json | 搜索计划 |
| assumptions_json | json | 假设和不确定信息 |
| created_at | datetime | 创建时间 |

### indexed_files

项目文件索引元数据表。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | varchar(64) | 主键 |
| project_id | varchar(64) | 项目 ID |
| file_path | varchar(1024) | 相对路径 |
| language | varchar(64) | 语言类型 |
| content_hash | varchar(128) | 内容 hash |
| file_size | bigint | 文件大小 |
| last_modified_at | datetime | 文件更新时间 |
| indexed_at | datetime | 索引时间 |

### file_chunks

文件片段元数据表。正文可放 MySQL，也可只放 hash 和摘要，完整向量在 Qdrant。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | varchar(64) | 主键 |
| project_id | varchar(64) | 项目 ID |
| file_id | varchar(64) | 文件 ID |
| chunk_index | int | 片段序号 |
| start_line | int | 起始行 |
| end_line | int | 结束行 |
| content | mediumtext | 文本片段 |
| content_hash | varchar(128) | 片段 hash |
| qdrant_point_id | varchar(128) | Qdrant 点 ID |

### retrieval_hits

检索命中记录表。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | varchar(64) | 主键 |
| task_id | varchar(64) | 任务 ID |
| file_path | varchar(1024) | 文件路径 |
| start_line | int | 起始行 |
| end_line | int | 结束行 |
| score | decimal(8, 5) | 分数 |
| source | varchar(32) | `keyword` / `vector` / `hybrid` |
| reason | varchar(512) | 命中原因 |
| snippet | mediumtext | 命中片段 |

### user_feedback

用户反馈表。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | varchar(64) | 主键 |
| task_id | varchar(64) | 任务 ID |
| rating | int | 评分，1 到 5 |
| comment | text | 用户备注 |
| created_at | datetime | 创建时间 |

## Qdrant Collection 设计

建议 collection 命名：

```text
project_chunks
```

payload：

```json
{
  "projectId": "project_001",
  "filePath": "src/main/java/com/example/AuthController.java",
  "language": "java",
  "chunkIndex": 3,
  "startLine": 42,
  "endLine": 88,
  "contentHash": "sha256..."
}
```

过滤条件：

```json
{
  "must": [
    {
      "key": "projectId",
      "match": {
        "value": "project_001"
      }
    }
  ]
}
```
