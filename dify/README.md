# Dify 配置（可复现）

本仓库的 20 题评测在本地 Dify 实例上完成。这里记录实际使用的知识库、模型、分段与检索配置，便于复现；仓库不随附可导入的 Dify 应用 DSL（本地实例的应用配置没有保存为导出文件）。

## 模型

| 用途 | 模型 | 说明 |
| --- | --- | --- |
| 对话 | `deepseek-flash` | provider：`langgenius/deepseek/deepseek` |
| Embedding | `BAAI/bge-m3` | 通过 OpenAI-API-compatible 供应商接入（本地配置使用硅基流动 API） |

向量存储使用 Qdrant。

## 实际入库文档（9 份）

| # | 文档 | 分段（max_tokens / overlap） |
| --- | --- | --- |
| 1 | 01-机器人+应用行动实施方案.md | 500 / 50 |
| 2 | 02-信通院具身智能发展报告2026-核心观点.md | 500 / 50 |
| 3 | 03-北京具身智能行动计划2025-2027.md | 500 / 50 |
| 4 | 04-宇树产品线与行业方案.md | 500 / 50 |
| 5 | 05-优必选产品线与场景.md | 500 / 50 |
| 6 | 上海市具身智能产业发展实施方案-公报.pdf | 4000 / 50 |
| 7 | 宇树SDK2-Python-README.md | 500 / 50 |
| 8 | 宇树SDK2-README.md | 500 / 50 |
| 9 | 宇树ROS-README.md | 500 / 50 |

说明：仓库 `docs/` 保留 7 篇结构化摘要；本地 Dify 评测时实际入库的是上表 9 份，额外包含 3 份宇树 README 与上海方案 PDF（仓库未导入 07 人形机器人国标摘要）。两份清单的差异不影响评测题的题意，但复现时应按上表入库。

上表中的 3 份宇树 README 来源：
- [unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python)
- [unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2)
- [unitree_ros](https://github.com/unitreerobotics/unitree_ros)

## 分段与索引

- 索引方式：高质量
- 预处理规则：去除多余空格（未开启去除 URL/邮箱）
- 8 篇 Markdown：`max_tokens=500`，`chunk_overlap=50`
- 1 篇 PDF：`max_tokens=4000`，`chunk_overlap=50`

## 检索配置（最终采用）

| 参数 | 值 |
| --- | --- |
| 检索方式 | Dify 权重设置（`reranking_mode: weighted_score`） |
| Top K | 5 |
| 语义权重 | 0.7 |
| 关键词权重 | 0.3 |
| Rerank | 关闭 |
| Score 阈值 | 关闭 |

本地 Dify 数据库中的完整 `retrieval_model` 见 [dataset-retrieval-config.json](dataset-retrieval-config.json)。第二轮的评测结果即使用这组配置；基线（Top K=3）与第三轮（关键词权重 0.5）的对比见 [../eval/results.md](../eval/results.md)。

## 复现步骤

1. 本地启动 Dify 与 Qdrant（Dify 官方 Docker Compose 即可）。
2. 添加对话模型 DeepSeek（`deepseek-flash`）；添加 OpenAI-API-compatible 供应商，配置 `BAAI/bge-m3` embedding（例如硅基流动 `https://api.siliconflow.cn/v1`，以你自己的可用服务为准）。
3. 创建知识库，按上表导入 9 份文档；索引方式选“高质量”，分段设置见上。
4. 创建一个对话应用（Chatbot），关联该知识库；检索设置选 Top K=5、语义/关键词 0.7/0.3、Rerank 关闭。
5. 用 [../eval/questions.md](../eval/questions.md) 逐题提问，按 [../eval/rubric.md](../eval/rubric.md) 记录对／部分对／错。

如果需要可导入的 Dify 应用 DSL，可在本地新建应用、关联知识库后，在 Dify 界面使用“导出 DSL”功能；仓库目前提供的是可复现的配置说明与评测结果。
