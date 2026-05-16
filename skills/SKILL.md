```text
---
name: ai-search-rag-product
description: Build and package enterprise AI search/RAG product prototypes with Qwen-Agent, Elasticsearch, embedding retrieval, MCP external search, Gradio UI, resume positioning, and GitHub presentation.
license: Complete terms in LICENSE.txt
---

# AI Search RAG Product Skill

This skill helps build, package, and present enterprise AI search / RAG product prototypes. It is suitable for AI product manager, AI intern, and applied AI demo projects.

Use this skill when the user wants to:

- Build an enterprise knowledge base AI search assistant
- Design a RAG product prototype
- Extend Qwen-Agent retrieval with Elasticsearch
- Add embedding-based semantic search
- Add MCP external search tools
- Build a Gradio-based AI search UI
- Package the project for resume or GitHub
- Turn a learning project into a productized portfolio project

## 1. Product Thinking

Start from business context before implementation.

Typical enterprise AI search scenarios:

- Customer service assistant
- Internal knowledge base search
- Product rule Q&A
- Insurance policy Q&A
- FAQ assistant
- Sales enablement assistant
- Document-heavy operational support

Key user pain points:

- Knowledge documents are scattered
- Manual search is slow
- Business users need fast answers
- Answers must be grounded in reliable sources
- Search should support both local knowledge and external information
- The product should be demonstrable through a Web UI

Translate business needs into product requirements:

| Requirement | Design Response |
|---|---|
| Fast response | RAG retrieval before LLM generation |
| Many documents | Elasticsearch chunk-level indexing |
| Accurate answers | Local knowledge base first |
| Semantic matching | Embedding vector retrieval |
| Real-time information | MCP external search |
| Demo experience | Gradio Web UI |
| Product completeness | Suggested questions, streaming output, navigation |

## 2. Recommended Product Architecture

Use this architecture by default:

```text
User
 │
 ▼
Gradio Web UI
 │
 ▼
Qwen-Agent Assistant
 │
 ├── Memory
 │    ├── Default Retrieval
 │    └── Elasticsearch Retrieval
 │
 ├── Document Parser
 │    └── Chunking
 │
 ├── Elasticsearch
 │    └── BM25 Search
 │
 ├── Embedding Search
 │    └── Semantic Retrieval
 │
 └── MCP Tools
      └── External Searchxxxxxxxxxx User │ ▼Gradio Web UI │ ▼Qwen-Agent Assistant │ ├── Memory │    ├── Default Retrieval │    └── ES Retrieval │ ├── Doc Parser │    └── Chunking │ ├── Elasticsearch │    └── BM25 Search │ ├── Embedding Search │    └── text-embedding-v4 │ └── Tavily MCP      └── External Searchtext