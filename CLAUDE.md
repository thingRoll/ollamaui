# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an enterprise-grade AI orchestration platform based on Ollama designed for energy sector applications. The architecture integrates:

1. **Visual Model Builder** - GUI for constructing Ollama models with Modelfile configurations
2. **API Gateway** - LiteLLM-based multi-model orchestration with OpenAI API compatibility
3. **Energy RAG Engine** - Specialized retrieval-augmented generation for structured energy data
4. **Recursive Memory System** - Long-term conversation history with intelligent relevance ranking
5. **Infrastructure** - Docker Compose deployment with Qdrant vector DB, PostgreSQL, and Python workers

Reference the main research document: `AI Ollama 工具开发研究.md`

## Core Architecture Layers

### Layer 1: Ollama Integration
- **Purpose**: Local LLM inference engine
- **Key Concepts**:
  - Modelfile abstraction for model configuration (FROM, SYSTEM, PARAMETER directives)
  - Parameter tuning (temperature, num_ctx, stop sequences) directly impacts energy analysis accuracy
  - GPU resource allocation via NVIDIA Container Toolkit
- **When adding features**: Consider how Modelfile constructs map to UI components; validate parameters don't exceed hardware limits

### Layer 2: LiteLLM API Gateway
- **Purpose**: Unified OpenAI-compatible interface for heterogeneous backends (Ollama, Azure, Groq, etc.)
- **Key Concepts**:
  - Database-driven dynamic configuration (STORE_MODEL_IN_DB=true in PostgreSQL)
  - Virtual keys and multi-tenant isolation with per-team rate limits and budgets
  - Protocol translation: OpenAI format → Ollama/Claude/proprietary formats
  - Virtual port mapping via path-based routing (e.g., `/energy-team/v1/`, `/admin-tools/v1/`)
- **When adding features**: All new models go through LiteLLM; ensure proper routing configuration in database schema

### Layer 3: Specialized RAG for Energy Data
- **Purpose**: Transform unstructured energy data into predictive insights
- **Key Concepts**:
  - Semantic serialization: CSV rows → natural language narratives + structured metadata payloads
  - Vector database (Qdrant) with dual-mode retrieval: semantic search + metadata filtering
  - Code interpreter integration: LLM generates Python code (linear regression, ARIMA, Prophet) executed in isolated sandbox
  - Hybrid retrieval prevents "hallucination" in time-series predictions
- **When adding features**: Energy-specific RAG isn't generic text RAG; always preserve numerical data as payload metadata

### Layer 4: Recursive Memory System
- **Purpose**: Intelligent conversation history with automatic relevance ranking
- **Key Concepts**:
  - Async ingestion pipeline: API intercept → Redis queue → embedding worker → Qdrant storage
  - Two-stage retrieval: coarse recall (top 20 via vector ANN) → fine reranking (top 5 via Cross-Encoder)
  - BAAI/bge-reranker-v2-m3 cross-encoder maps semantic relevance to 0-100% confidence scores
  - Dynamic system prompt injection: ranked history snippets provided to current model
  - Extended API responses: x_rag_context field exposes top 5 references to frontend
- **When adding features**: Reranking is critical for accuracy; don't use simple cosine similarity for final scoring

### Layer 5: Infrastructure & Deployment
- **Purpose**: Production containerization and orchestration
- **Key Components**:
  - Docker Compose for single-command deployment
  - Services: ollama-server, qdrant (vector DB), litellm (api-gateway), postgres (config store), rag-worker (async ingestion), visual-ui (React frontend), code-sandbox (isolated execution)
  - Persistent volumes for models and data
- **When deploying**: GPU passthrough requires NVIDIA Container Toolkit; context window size (num_ctx) directly correlates with VRAM usage

## Development Workflow

### Adding a New Model Integration
1. Define model config in React visual builder (output: Modelfile)
2. Create LiteLLM configuration entry in PostgreSQL via admin API
3. Configure routing path and virtual key
4. Test via OpenAI SDK against gateway (e.g., `http://gateway:4000/v1/chat/completions`)
5. Validate in rag-worker that model-specific chat templates are applied correctly

### Adding Energy Data Source
1. Parse CSV/Excel schema to extract Timestamp, Metric, Location columns
2. ETL pipeline: semantic serialization → metadata payload extraction
3. Ingest into Qdrant with payload filters
4. Test retrieval via hybrid query: metadata filter + vector similarity
5. Verify code interpreter receives properly formatted data

### Adding API Feature
1. Extend LiteLLM configuration table if new routing logic needed
2. Update api-gateway service config
3. Implement corresponding frontend UI in React
4. Test multi-tenant isolation: verify sk-* keys properly restrict access
5. Validate rate limit and budget enforcement via LiteLLM's budgeting layer

## Key Technologies

| Component | Technology | Version Notes |
|-----------|-----------|----------------|
| Model Runtime | Ollama | Latest; GPU via NVIDIA Container Toolkit |
| API Gateway | LiteLLM | With PostgreSQL backend for dynamic config |
| Vector DB | Qdrant | Supports on-disk indexing; use for large-scale payload filtering |
| Config Store | PostgreSQL | lite_llm_manage_model table for dynamic routing |
| Async Queue | Redis | For decoupled ingestion pipeline |
| Embedding Model | mxbai-embed-large (or similar) | 1536 dimensions; runs on same GPU as inference |
| Reranker | BAAI/bge-reranker-v2-m3 | For precise relevance scoring |
| Prediction Libraries | scikit-learn, statsmodels, Prophet | In code-sandbox for time-series forecasting |
| Frontend | React | Displays chat, model builder, memory references |
| Reverse Proxy | Nginx | Serves React build; proxies API calls |

## Important Design Decisions

1. **Why Qdrant over ChromaDB?** Qdrant's optimized HNSW index and on-disk storage handle large energy datasets better; its payload filtering is essential for time-range queries.

2. **Why Code Interpreter?** LLMs cannot reliably extrapolate numerical trends. The code interpreter layer lets the model generate Python code (ARIMA, Prophet) that runs in isolation, then the model synthesizes results into natural language.

3. **Why Two-Stage Retrieval?** Cosine similarity alone lacks semantic nuance. Cross-Encoder reranking maps raw similarity to human-interpretable 0-100% confidence.

4. **Why Database-Driven Gateway Config?** Allows dynamic model registration without restarting services—critical for "not-yet-uploaded energy data" → "custom model" workflows.

5. **Why Virtual Keys & Multi-Tenancy?** Enterprise isolation: different teams (energy-team, admin-tools) get independent rate limits ($50/mo vs $5/mo) and model access lists.

## Common Debugging Scenarios

- **Model generation fails**: Check Ollama logs for VRAM exhaustion; validate num_ctx doesn't exceed hardware limits (see calc formula in research doc)
- **Memory retrieval returns irrelevant snippets**: Increase reranker threshold or collect more training data for cross-encoder fine-tuning
- **Energy predictions show NaN values**: Code interpreter likely failed; check sandbox logs for missing dependencies (Prophet, sklearn)
- **Gateway routing errors**: Verify PostgreSQL lite_llm_manage_model entries match model field in OpenAI requests
- **RAG metadata lost**: Ensure ETL pipeline correctly extracts Timestamp/Location to payload; test hybrid query with metadata filters

## File Structure (When Implemented)

```
ollamaui/
├── CLAUDE.md (this file)
├── docker-compose.yaml (container orchestration)
├── backend/
│   ├── gateway/ (LiteLLM config & custom middleware)
│   ├── rag_worker/ (async embedding & ingestion)
│   ├── code_sandbox/ (isolated Python execution)
│   └── models/ (database schemas, migrations)
├── frontend/ (React visual builder & chat UI)
├── data/ (energy datasets, RAG corpus)
└── AI Ollama 工具开发研究.md (architectural reference)
```

## Next Steps for Implementation

1. **Phase 1**: Docker Compose setup + Ollama + basic LiteLLM gateway
2. **Phase 2**: React frontend for model builder (Modelfile → UI nodes)
3. **Phase 3**: PostgreSQL + dynamic gateway config
4. **Phase 4**: Qdrant + energy RAG ingestion pipeline
5. **Phase 5**: Code interpreter sandbox + time-series prediction
6. **Phase 6**: Memory system (Redis queue + cross-encoder reranking)
