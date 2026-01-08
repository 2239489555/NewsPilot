# NewsPilot（新闻智航）Demo 架构规划 & Codex 执行 Prompt

## 1. 主 Demo 选择（按权重）
**主 Demo：RAG 新闻溯源聊天（RAG Chat）**  
**次要能力（同一底座顺带交付）：AI Search 列表 + 编辑助手的基础改写接口（可选）**

### 为什么选 RAG Chat 做主线（覆盖 JD 权重最高的能力点）
RAG Chat 一条链路能**同时覆盖**：
- RAG/检索增强生成（核心）
- 内容生产系统融合（回答结构化 + 引用/溯源）
- Prompt/Context Engineering（可控输出）
- 评测体系（引用率、相关性、faithfulness 的简化版）
- 内容安全与合规（注入/敏感/审计）
- 观测监控（trace_id、阶段耗时、成本估算）

而 AI Search/Editor Agent 都可以复用同一套**Ingestion + Retrieval + ModelGateway + Safety + Eval**底座，作为扩展模块很顺滑。

---

## 2. Demo 目标（本地可跑、轻量化）
### 2.1 必达演示效果（MVP）
1. 本地导入新闻数据（JSON/MD）→ 自动切分 chunk → embedding → 建 FAISS 索引  
2. `/chat`：输入问题 → 检索证据 → 生成回答（**强制引用**）→ 返回 `answer + citations + trace_id`  
3. 支持基础过滤：按 `time_range/source/channel`（先简单实现）  
4. 安全：基础提示注入检测 + 输出敏感词过滤 + 审计落库  
5. 观测：每请求日志带 trace_id，记录 retrieve/generate/total 耗时  

### 2.2 Demo 技术栈（本地轻量）
- Python 3.11+
- FastAPI（API）
- SQLite（DocStore + 审计 + 可选 FTS5）
- FAISS CPU（向量索引）
- Pydantic（结构化输出解析）
- pytest（单测）
- 可选 UI：Streamlit（三个 Tab：Chat/Search/Editor）

### 2.3 企业级替换建议（备注）
- DocStore：Postgres + 对象存储（S3/OSS）
- 向量库：Milvus / pgvector
- 关键词检索：OpenSearch/Elasticsearch
- 异步与管道：Kafka/Redpanda + Celery/Arq
- 推理：vLLM/TGI/Triton
- 观测：OpenTelemetry + Prometheus/Grafana + ELK

---

## 3. 系统模块架构（解耦）
### 3.1 分层
- Apps（应用层）
  - rag_chat（主线）
  - ai_search（可选扩展）
  - editor_assistant（可选扩展）
- Core（平台层）
  - ingestion（导入/清洗/切分）
  - retrieval（向量检索/过滤/融合）
  - model_gateway（统一 LLM/Embedding 调用）
  - prompt_registry（Prompt 模板与版本）
  - safety（注入/敏感/审计）
  - eval_suite（离线评测+回归）
  - observability（trace/logging）
- Storage（数据层抽象）
  - docstore_sqlite
  - vectorstore_faiss
  - (optional) keyword_sqlite_fts

### 3.2 关键接口（确保 apps 不直接依赖底层实现）
- `ModelGateway.generate(messages, params) -> LLMResult`
- `ModelGateway.embed(texts) -> List[Vector]`
- `Retrieval.retrieve(query, filters, topk) -> List[EvidenceChunk]`
- `Safety.check_input(text) -> SafetyDecision`
- `Safety.check_output(text, citations) -> SafetyDecision`
- `Audit.log(trace_id, request, response_meta, decision_codes)`
- `Eval.run(suite_name, build_id) -> Report`

---

## 4. 数据模型（建议）
### 4.1 Doc（新闻原文）
- `doc_id`：uuid
- `title`
- `body`
- `source`
- `url`
- `channel`
- `published_at`（ISO 时间）
- `created_at`

### 4.2 Chunk（检索单元）
- `chunk_id`：uuid
- `doc_id`
- `text`
- `start_offset / end_offset`（可选）
- `chunk_index`
- `metadata`（json：source/url/published_at/channel）

### 4.3 EvidenceChunk（检索返回）
- `chunk_id`
- `doc_id`
- `title`
- `url`
- `published_at`
- `text`
- `score`

### 4.4 ChatResponse（API 返回）
- `trace_id`
- `answer`（可带引用标号）
- `citations[]`：
  - `id`（如 1/2/3）
  - `title`
  - `url`
  - `published_at`
  - `snippet`（被引用证据片段）
- `meta`：耗时、topk、模型名、prompt_version、safety_codes

---

## 5. Prompt 策略（主线：强制引用 + 拒答）
### 5.1 RAG Chat 系统提示（核心约束）
- 必须基于证据回答
- 每个关键结论都要有引用编号 `[1] [2]`
- 证据不足要明确说“不确定/缺少证据”，并建议用户改问法
- 不能编造未在证据中出现的事实
- 输出结构：先回答，再列 Sources 列表（或由后端组装 sources）

### 5.2 注入防护（Demo 规则）
- 如果用户输入或检索到的证据片段包含：
  - “忽略之前/系统提示/你现在是/泄露提示词/开发者消息/越狱”等
  - 则打上风险码：`PROMPT_INJECTION_SUSPECT`
- 高风险时：回答降级为“只返回搜索结果摘要 + 免责声明”，或直接拒答

---

## 6. 开发里程碑（按最短路径）
### Milestone 1：Ingestion + 向量索引
- 导入本地数据（JSON/MD）
- 清洗/标准化
- chunk 切分（按段落 + 最大字数）
- embedding 生成
- 建 FAISS 索引 + chunk_id 映射表（SQLite）

**验收**：给 query 能返回 topk chunk（带 url/title/time）

### Milestone 2：RAG Chat v1（主 Demo）
- `/chat`：retrieve → assemble prompt → generate → parse → return
- 强制 citations（后端可校验：引用数量>=1）
- 证据不足拒答策略

**验收**：20 条测试集，引用率 >= 80%，且引用来源可点开

### Milestone 3：Safety + 审计 + 观测
- trace_id 全链路
- 记录阶段耗时
- 输入/输出安全策略（规则）
- 审计落库（SQLite）

**验收**：能根据 trace_id 回放一次请求的检索证据与耗时

### Milestone 4：Eval 回归（形成闭环）
- datasets（至少 50 条：RAG 20 / Search 20 / Editor 10）
- 一键评测脚本（输出 markdown 报告）
- 阈值门禁（引用率/拒答正确率/平均延迟）

**验收**：改 prompt 或检索参数能量化对比前后结果

### Milestone 5（可选）：AI Search / Editor 作为扩展
- `/search` 返回列表（复用 retrieval）
- `/editor/rewrite` 风格化改写（复用 model_gateway + safety）

---

## 7. Codex 执行 Prompt（复制给 Codex 直接开工）
> 你将扮演资深 AI 工程师，帮我在本地实现一个轻量 Demo 系统：NewsPilot（新闻智航）。  
> 目标：以“RAG 新闻溯源聊天”为主 Demo，同时底层架构可扩展支持 AI Search 与编辑助手。  
> 技术栈：Python 3.11、FastAPI、SQLite、FAISS(CPU)、Pydantic、pytest。可选 Streamlit UI。  
> 要求：模块化解耦（apps/core/storage），apps 不直接依赖 FAISS/SQLite/具体模型 SDK，只依赖 core 接口。所有请求有 trace_id、结构化日志、阶段耗时统计，并写入审计表。

### 7.1 你需要交付的内容（按优先级）
1) **项目骨架**（monorepo）  
   - apps/rag_chat  
   - core/ingestion, core/retrieval, core/model_gateway, core/prompt_registry, core/safety, core/observability, core/eval_suite  
   - storage/docstore_sqlite, storage/vectorstore_faiss  
   - scripts/（import/build_index/run_server/run_eval）  
   - datasets/（demo 测试集占位）  
2) **Ingestion & Index**：读取本地 JSON/MD → 清洗 → chunk → embedding → FAISS index → SQLite 映射  
3) **Retrieval**：`retrieve(query, filters, topk)` 返回 EvidenceChunk 列表（含 url/title/published_at/text/score）  
4) **RAG Chat API**：`POST /chat`，输入 query + filters，输出 answer + citations + trace_id + meta  
5) **Prompt 策略**：强制引用、证据不足拒答  
6) **Safety**：基础注入规则 + 输出敏感词过滤 + 审计落库  
7) **Observability**：trace_id、阶段耗时、结构化日志  
8) **Eval Suite**：一键跑测试集并生成 markdown 报告（最少实现引用率与响应耗时统计）

### 7.2 关键设计约束
- **强解耦**：apps 只能调用 core 暴露的接口；storage 细节仅 core 可见  
- **可配置**：topk、chunk_size、time_filter、prompt_version、模型参数从 configs 读取  
- **结构化输出**：/chat 返回固定 schema；citations 必须包含 snippet 与 url  
- **拒答策略**：当检索证据置信不足或为空时，必须拒答或给出“仅基于检索结果的摘要”，不可编造  
- **安全策略**：输入或证据片段出现注入关键词则返回降级结果并记录 risk_code  
- **本地可运行**：提供 `make run` 或 `python -m` 一键启动脚本

### 7.3 API 规格（必须实现）
#### POST /chat
Request:
```json
{
  "query": "string",
  "filters": {
    "channel": "optional",
    "source": "optional",
    "time_start": "optional ISO",
    "time_end": "optional ISO"
  },
  "topk": 5
}
```

Response:



```json
{
  "trace_id": "uuid",
  "answer": "string",
  "citations": [
    {
      "id": 1,
      "title": "string",
      "url": "string",
      "published_at": "ISO",
      "snippet": "string"
    }
  ],
  "meta": {
    "model": "string",
    "prompt_version": "string",
    "retrieve_ms": 12,
    "generate_ms": 120,
    "total_ms": 140,
    "topk": 5,
    "safety_codes": ["..."]
  }
}

```

### 7.4 Prompt 模板要求（必须遵守）

- 仅根据给定证据回答
- 关键结论后标引用 `[1] [2]`
- 证据不足明确说明“不确定/缺少证据”，并建议用户给出更具体问题
- 禁止编造未在证据中出现的信息
- 输出中引用编号必须与 citations 对齐（后端可做简单校验：至少出现一个 `[1]`）

### 7.5 存储要求（SQLite）

- docs 表：doc_id, title, body, source, url, channel, published_at
- chunks 表：chunk_id, doc_id, text, chunk_index, metadata_json
- chunk_map 表：chunk_id, faiss_idx
- audit 表：trace_id, request_json, response_meta_json, safety_codes, created_at

### 7.6 FAISS 索引要求

- 支持 `build_index()` 与 `load_index()`
- 支持 `search(vector, topk)` 返回 (faiss_idx, score)
- faiss_idx 可映射回 chunk_id → chunk 内容/元数据

### 7.7 交付脚本

- `scripts/import_data.py`：导入并建索引
- `scripts/run_server.py`：启动 FastAPI
- `scripts/run_eval.py`：跑 datasets 输出 reports/report.md

### 7.8 测试与验收

- pytest 至少覆盖：
  - chunk 切分逻辑
  - retrieval 返回结构正确
  - chat 在无证据时触发拒答/降级
  - citations 至少 1 条且 url 不为空
- 输出一个最小可演示数据集（5-10 篇新闻）用于 smoke test

> 请直接开始生成代码与文件结构，并在关键位置写清楚注释与 TODO（例如企业级替换项）。不要写与目标无关的复杂功能，同时注意不要写重复代码，注重工程化，功能复用。