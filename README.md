Project: AgentCore FAQ Assistant
===============================

Short overview
--------------
This repository contains two example agents that demonstrate a Retrieval-Augmented-Generation (RAG) FAQ assistant built with LangChain primitives, Hugging Face embeddings, and FAISS vector search. One example runs a simple LangChain agent (`00_langgraph_agent.py`) and the other integrates AgentCore long-term memory (`02_agentcore_memory.py`).

Project files
-------------
- `00_langgraph_agent.py` — simple LangChain agent that:
  - loads `lauki_qna.csv` into `Document`s
  - uses `HuggingFaceEmbeddings` to embed text
  - splits text with `RecursiveCharacterTextSplitter`
  - builds a FAISS vector store and exposes `@tool` functions for semantic search
  - creates a `ChatGroq` model instance and a LangChain agent that can call those tools
- `02_agentcore_memory.py` — AgentCore runtime + memory example that:
  - mirrors the FAQ ingestion and RAG pieces from `00_`
  - initializes AgentCore runtime (`BedrockAgentCoreApp`)
  - configures `AgentCoreMemorySaver` and `AgentCoreMemoryStore` for long-term memory
  - adds `MemoryMiddleware` that saves/retrieves messages to/from long-term memory
  - creates an agent with memory persistence and an AgentCore entrypoint
- `lauki_qna.csv` — CSV of FAQ Q/A pairs used as the knowledge base
- `.env` — local environment variables (API keys). Example entries used by code:
  - `GROQ_API_KEY` — Groq model API key
  - `HF_TOKEN` — Hugging Face token (optional for private models)

Quickstart
----------
1. Create and activate a Python virtual environment.

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

2. Install dependencies. This project uses `pyproject.toml`; if you prefer pip, install required packages (example):

   ```powershell
   pip install -r requirements.txt
   # or
   pip install langchain-core langchain-text-splitters langchain-huggingface langchain-groq langchain-community faiss-cpu python-dotenv
   ```

3. Add environment variables in `.env` (project root). Minimal example:

   ```dotenv
   GROQ_API_KEY=your_groq_api_key_here
   HF_TOKEN=your_hf_token_here
   ```

4. Run the simple agent (local):

   ```powershell
   python 00_langgraph_agent.py
   ```

5. Run the AgentCore runtime (memory-backed):

   ```powershell
   python 02_agentcore_memory.py
   # or use agentcore CLI to invoke the running app, e.g.
   agentcore invoke "{'prompt':'Your question'}"
   ```

Architecture notes — where RAG, LangChain, and Hugging Face are used
-------------------------------------------------------------------
- RAG (Retrieval-Augmented Generation): implemented via
  - `HuggingFaceEmbeddings` — turns FAQ text chunks into dense vectors
  - `RecursiveCharacterTextSplitter` — splits long FAQ entries into smaller chunks for better retrieval granularity
  - `FAISS.from_documents(...)` — builds an efficient vector index used for semantic `similarity_search`
  - `@tool` functions (`search_faq`, `search_detailed_faq`, `reformulate_query`) — expose retrieval primitives to the agent so the LLM can retrieve and ground answers

- LangChain usage:
  - `Document`, `tool` decorator, `create_agent`, middleware, and `RunnableConfig` are used to
    - structure inputs/outputs
    - expose retrieval tools to the agent during reasoning
    - add pre/post model hooks (memory middleware) to persist and retrieve long-term memory

- Hugging Face usage:
  - `sentence-transformers/all-MiniLM-L6-v2` is used as the embedding model (via `HuggingFaceEmbeddings`) because it offers a compact, fast embedding suitable for semantic search.

Memory & personalization (02_agentcore_memory.py)
------------------------------------------------
- `AgentCoreMemorySaver` and `AgentCoreMemoryStore` persist messages to long-term storage keyed by `(actor_id, thread_id)`.
- `MemoryMiddleware` saves the last human/AI messages and attempts to retrieve user preferences or past memories to append to context before the model call. This enables personalized responses across sessions.

Security & best practices
-------------------------
- Keep `.env` out of version control. Use a secrets manager for production keys.
- Add runtime checks for required env vars (e.g., fail fast if `GROQ_API_KEY` missing).
- Consider storing embeddings and FAISS indexes persistently (disk or remote store) if volume grows.

Troubleshooting
---------------
- If `GROQ_API_KEY` is missing, the model client initialization will fail — confirm `.env` is present and loaded.
- If FAISS import issues occur on Windows, install `faiss-cpu` matching your Python version, or use a Docker image.

Next steps (suggested)
----------------------
- Add a runtime guard for required env vars in both scripts.
- Persist FAISS indexes to disk after building to avoid re-embedding on each run.
- Add unit tests for the search tools and memory middleware.

License
-------
No license included. Add one if you plan to publish.
