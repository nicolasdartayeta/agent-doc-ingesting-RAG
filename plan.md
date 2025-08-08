# Doc-Ingesting AI Assistant – Development Plan

This plan outlines the incremental tasks required to build a **CLI proof-of-concept** that lets a user drop arbitrary files (PDF, DOCX, images, audio, …) into a folder, automatically ingest them, and then chat with an LLM-powered agent about the content.  Each task is presented as a TODO item and the list is ordered to build functionality layer-by-layer.  Later milestones prepare the codebase for a future Streamlit GUI.

---

## 0. Foundations

1. 📚 **Create project skeleton**  
   • Initialise Git repo, commit `.gitignore`  
   • Add `LICENSE` (MIT) & `README.md` stub  
   • Create `src/` directory with sub-packages: `ingest/`, `rag/`, `agent/`, `cli/`, `config/`
2. 🐍 **Define Python environment**  
   • Produce `pyproject.toml` (preferred) or `requirements.txt` with pinned versions of:  
     `docling`, `langchain`, `langgraph`, `chromadb` (or `qdrant-client`), `tqdm`, `pydantic`, `rich`, `ruff`, `pytest`
3. 🔧 **Configure tooling**  
   • Pre-commit with `ruff`, `black`, `isort`  
   • CI stub (GitHub Actions) to run lint & tests

---

## 1. Configuration & Paths

4. 🗂️ **Centralise configuration** (`config/settings.py`)  
   • Base ingest directory, embeddings model name, DB type, vector dimension, etc.  
   • Read from `.env` with sane defaults
5. 🗄️ **Ensure local storage layout**  
   • `/data/raw/`, `/data/processed/`, `/data/vector_db/` are created at startup

---

## 2. Ingestion Pipeline

6. 📥 **File watcher / startup scan** (`ingest/watcher.py`)  
   • On app launch: enumerate files in `raw/` dir  
   • Skip already-processed hashes (simple SQLite or JSON manifest)
7. 📜 **Document conversion with Docling** (`ingest/converter.py`)  
   • Wrap Docling CLI / Python API  
   • Output unified `DoclingDocument` JSON into `processed/`
8. ✂️ **Chunking & metadata** (`ingest/chunker.py`)  
   • Simple token/count based splitter first  
   • Store chunk → source-doc mapping
9. 🧠 **Embeddings generation** (`rag/embeddings.py`)  
   • Start with `OpenAIEmbeddings` or local model via `langchain`  
   • Persist embeddings + metadata to vector DB interface

---

## 3. Vector Database Layer

10. 🗃️ **Select & integrate DB driver** (`rag/vector_store.py`)  
    • Begin with in-process `Chroma` for ease of setup  
    • Encapsulate behind interface to swap Qdrant/Weaviate later
11. 🔄 **CRUD helpers & similarity search**  
    • Functions: `add_chunks`, `similarity_search(query, k)`  
    • Unit tests: ensure retrieval returns expected chunks

---

## 4. RAG Chain & Agent

12. 🧩 **Basic RAG chain** (`rag/rag_chain.py`)  
    • Retrieve relevant chunks, stuff into prompt, call LLM  
    • Return answer + citations
13. 🕸️ **LangGraph agent graph** (`agent/graph.py`)  
    • Nodes: user input → retriever → LLM → output  
    • Memory: conversation history  
    • Streaming support
14. 🗣️ **System / user prompts** (`agent/prompts.py`)  
    • Include instructions to cite page numbers / filenames

---

## 5. Command-Line Interface

15. 💬 **Interactive REPL** (`cli/app.py`)  
    • Commands: `ask`, `reload` (re-ingest), `status`, `quit`  
    • Pretty printing with `rich`  
    • Ctrl-C graceful shutdown
16. 🎛️ **CLI entry point**  
    • Define `__main__.py` or console-script in `pyproject.toml`

---

## 6. Evaluation & Observability

17. 🧪 **Add rudimentary evaluation harness** (`tests/`)  
    • Create sample corpus & golden Q/A pairs  
    • Measure retrieval precision / answer correctness
18. 📊 **Logging & dashboards**  
    • Structured logs with `rich` or `loguru`  
    • Optionally `langchain-callbacks` for traces

---

## 7. Packaging & Docs

19. 📦 **Package for pip install ‑e**  
    • Ensure `src` layout & `pyproject.toml` metadata  
    • Version bump script
20. 📝 **Expanded README & usage docs**  
    • Architecture diagram  
    • Quick-start guide  
    • Troubleshooting FAQ

---

## 8. Future Iteration – Streamlit GUI (placeholder)

21. 🖼️ **Prototype Streamlit front-end**  
    • Drag-and-drop uploader, chat window  
    • Call same backend modules  
    • Placeholder ticket – details in next milestone

---

### Legend
✅ completed 🔄 in progress ❌ blocked

> Update this file regularly as tasks move through the states.

