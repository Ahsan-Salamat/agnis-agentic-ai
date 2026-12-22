# Development roadmap

| Milestone | Status | Acceptance criteria |
|---|---|---|
| v0.1 Conversation | Verified | Multi-turn context and API communication |
| v0.2 Agent runtime | Verified | Validated single and multiple tool calls |
| v0.3 Text RAG | Verified | Semantic retrieval, citations and missing-information handling |
| PDF ingestion | Implemented locally, verification pending | Correct page citations and cached embedding reuse |
| v0.4 Vector storage | Planned | PostgreSQL/pgvector, document metadata and retrieval evaluation |
| v0.5 Memory | Planned | Durable sessions and selective context retrieval |
| v0.6 Orchestration | Planned | LangGraph where checkpoints and stateful workflows justify it |
| v0.7 Integrations | Planned | MCP and n8n with scoped permissions |
| v0.8 Advanced agents | Planned | Planning, approval gates and measurable delegation benefits |
| v0.9 Reliability | Planned | Regression tests, tracing, security and execution budgets |
| v1.0 Portfolio MVP | Planned | FastAPI, web interface, Docker and authenticated deployment |

## Immediate priorities
Verify PDF ingestion, create labeled retrieval tests, measure Recall@k, and track embedding usage separately. Add persistent storage only after establishing a reliable baseline.

## Principles
Keep deterministic validation and authorization outside the model. Introduce frameworks only when their benefits justify the complexity. Never commit credentials or private documents.
