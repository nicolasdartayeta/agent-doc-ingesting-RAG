# Doc-Ingesting AI Assistant

An intelligent document processing and conversational AI system that allows users to ingest unstructured data (PDFs, images, audio, DOCX files, etc.) and then have natural conversations with an AI agent about the content.

## 🎯 Project Overview

This project demonstrates a complete RAG (Retrieval-Augmented Generation) pipeline that combines:
- **Document ingestion** using [Docling](https://docling-project.github.io/docling/) for multi-format parsing
- **Vector storage** for semantic search and retrieval
- **LLM-powered agent** built with LangChain and LangGraph for intelligent conversations
- **CLI interface** for easy interaction

## 🚀 Features

### Document Processing
- **Multi-format support**: PDF, DOCX, PPTX, XLSX, HTML, images (PNG, TIFF, JPEG), audio files (WAV, MP3), and more
- **Advanced parsing**: Leverages Docling's sophisticated document understanding including:
  - Page layout and reading order
  - Table structure extraction
  - Code and formula recognition
  - Image classification
  - OCR for scanned documents
- **Unified representation**: All documents converted to standardized DoclingDocument format

### AI Agent Capabilities
- **Conversational interface**: Natural language interactions about document content
- **Context-aware responses**: Agent retrieves relevant document chunks based on user queries
- **Citation support**: Responses include references to source documents and page numbers
- **Memory**: Maintains conversation history for contextual follow-ups

### Technical Architecture
- **Modular design**: Separate components for ingestion, RAG, agent, and CLI
- **Vector database**: Semantic search for efficient document retrieval
- **Chunking strategy**: Intelligent document segmentation for optimal retrieval
- **Local execution**: Privacy-focused, runs entirely on your machine

## 🏗️ Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Raw Files     │    │  Docling        │    │  Vector         │
│   (PDF, DOCX,   │───▶│  Processing     │───▶│  Database       │
│   Images, etc.) │    │  & Chunking     │    │  (ChromaDB)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                                        │
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┘
│   CLI Interface │◀───│  LangGraph      │◀───│
│   (Rich REPL)   │    │  Agent          │    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 🛠️ Technology Stack

- **Document Processing**: [Docling](https://docling-project.github.io/docling/) - Advanced document parsing and understanding
- **AI Framework**: [LangChain](https://langchain.com/) + [LangGraph](https://langchain.com/langgraph) - Agent orchestration and RAG pipeline
- **Vector Database**: [ChromaDB](https://www.trychroma.com/) - Local vector storage for semantic search
- **CLI Framework**: [Rich](https://rich.readthedocs.io/) - Beautiful terminal interface
- **Configuration**: [Pydantic](https://docs.pydantic.dev/) - Settings management
- **Development**: [Ruff](https://docs.astral.sh/ruff/) - Fast Python linting and formatting

## 📋 Development Status

This project is currently in **active development** as a proof-of-concept. The development plan is outlined in [`plan.md`](plan.md).

### Current Phase
- ✅ Project planning and architecture design
- 🔄 Project setup and foundation
- ⏳ Document ingestion pipeline
- ⏳ RAG implementation
- ⏳ Agent development
- ⏳ CLI interface

### Future Roadmap
- 🖼️ Streamlit GUI for web-based interaction
- 📊 Advanced analytics and document insights
- 🔗 API endpoints for integration
- 🚀 Production deployment capabilities

## 🚀 Getting Started

### Prerequisites
- Python 3.11+
- Git

### Installation
```bash
# Clone the repository
git clone <repository-url>
cd doc-ingesting

# Install dependencies
pip install -e .

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration
```

### Usage
```bash
# Start the application
python -m doc_ingesting

# Place documents in the data/raw/ directory
# The system will automatically process them on startup

# Interact with the agent
> ask "What are the main topics in the documents?"
> ask "Summarize the financial report from last quarter"
> reload  # Re-process documents
> status  # Check system status
> quit    # Exit the application
```

## 📁 Project Structure

```
doc-ingesting/
├── src/
│   ├── doc_ingesting/
│   │   ├── ingest/          # Document processing pipeline
│   │   ├── rag/             # RAG and vector operations
│   │   ├── agent/           # LangGraph agent implementation
│   │   ├── cli/             # Command-line interface
│   │   └── config/          # Configuration management
│   └── tests/               # Test suite
├── data/
│   ├── raw/                 # Input documents
│   ├── processed/           # Processed Docling documents
│   └── vector_db/          # Vector database storage
├── docs/                    # Documentation
├── plan.md                  # Development roadmap
└── pyproject.toml          # Project configuration
```

## 🤝 Contributing

This project is designed as a learning tool for AI agent development. Contributions are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📚 Learning Resources

- [Docling Documentation](https://docling-project.github.io/docling/)
- [LangChain Tutorials](https://python.langchain.com/docs/tutorials/)
- [LangGraph Concepts](https://langchain.com/langgraph)
- [RAG Best Practices](https://python.langchain.com/docs/use_cases/question_answering/)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Docling Project](https://docling-project.github.io/docling/) for advanced document processing capabilities
- [LangChain](https://langchain.com/) for the AI framework and tools
- [IBM Research Zurich](https://www.zurich.ibm.com/) for initiating the Docling project

---

**Note**: This is a proof-of-concept project designed for educational purposes. The architecture and implementation are subject to change as the project evolves.
