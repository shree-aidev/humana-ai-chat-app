# RAG-Powered Healthcare Chat Application

A production-grade Retrieval-Augmented Generation (RAG) chatbot application for healthcare document analysis. Users can upload PDF documents and chat with them via FastAPI, with responses grounded ONLY in the document content to prevent hallucinations.

## Features

✅ **Document Upload**: PDF file ingestion with validation
✅ **Smart Chunking**: Langchain RecursiveCharacterTextSplitter for semantic boundaries
✅ **Vector Embeddings**: SentenceTransformer for high-quality embeddings
✅ **Persistent Vector DB**: ChromaDB with cosine similarity search
✅ **RAG Pipeline**: Grounded responses based on retrieved documents
✅ **Conversation Memory**: Context-aware chat with history
✅ **REST API**: FastAPI with Pydantic validation
✅ **Error Handling**: Comprehensive edge case handling
✅ **Production Ready**: Clean, documented, immediately runnable code

## Technology Stack

| Component | Technology |
|-----------|-----------|
| **API** | FastAPI + Uvicorn |
| **LLM** | Llama (local) |
| **Embeddings** | SentenceTransformer |
| **Vector DB** | ChromaDB (persistent) |
| **PDF Reading** | pypdf |
| **Text Chunking** | Langchain RecursiveCharacterTextSplitter |
| **Validation** | Pydantic |

## Project Structure

```
human_chat_app/
├── ingest.py              # PDF loading and text chunking
├── rag.py                 # RAG pipeline with embeddings
├── chat.py                # Chat orchestration
├── main.py                # FastAPI application
├── .env                   # Configuration (create from .env.example)
├── requirements.txt       # Python dependencies
├── data/                  # Uploaded PDF documents
├── chroma_store/          # Vector database (persistent)
└── README.md              # This file
```

## File Responsibilities

### ingest.py
Handles PDF document ingestion:
- `validate_pdf_file()`: Validates file existence and size
- `extract_text_from_pdf()`: Extracts text from all PDF pages
- `chunk_text()`: Splits text into semantic chunks
- `ingest_document()`: Main ingestion pipeline

**Error Handling**: DocumentIngestionError for all edge cases

### rag.py
RAG pipeline implementation:
- `RAGPipeline.__init__()`: Initialize embeddings and vector DB
- `store_documents()`: Embed and store document chunks
- `retrieve_relevant_chunks()`: Retrieve chunks by similarity
- `get_collection_stats()`: Collection statistics
- `clear_collection()`: Reset vector store

**Error Handling**: RAGError for all pipeline operations

### chat.py
Chat orchestration layer:
- `RAGChat.__init__()`: Initialize chat with RAG and LLM
- `answer_query()`: Main query processing
- `_format_context()`: Format retrieved chunks
- `_build_prompt()`: Create LLM prompts with context
- `clear_history()`: Reset conversation memory

**Error Handling**: ChatError for chat operations

### main.py
FastAPI REST API:
- `GET /`: Root endpoint
- `GET /health`: Application health check
- `POST /ingest`: Upload and ingest PDF
- `POST /chat`: Answer query using RAG
- `GET /chat/history`: Get conversation history
- `POST /chat/clear`: Clear conversation
- `GET /collection/stats`: Vector DB statistics
- `POST /collection/clear`: Reset vector database

**Validation**: Pydantic models for all requests/responses

## Installation & Setup

### 1. Clone/Navigate to Project
```bash
cd humanaproj
```

### 2. Create Virtual Environment
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/Mac
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment
```bash
# Copy .env.example to .env (or update the existing .env)
# Edit .env with your settings
```

### 5. Prepare LLM Model
The application uses a local Llama model. Ensure you have:
- Model path configured in `.env` (LLAMA_MODEL_PATH)
- `llama-cpp-python` installed (when local model is ready)

## Usage

### Starting the Application

```bash
python main.py
```

The API will start at `http://0.0.0.0:8000`

**Interactive Documentation**: http://localhost:8000/docs

### API Examples

#### 1. Check Health
```bash
curl http://localhost:8000/health
```

#### 2. Upload PDF
```bash
curl -X POST "http://localhost:8000/ingest" \
  -H "accept: application/json" \
  -F "file=@document.pdf"
```

**Response:**
```json
{
  "filename": "document.pdf",
  "chunks_count": 45,
  "status": "success",
  "message": "Successfully ingested 45 chunks"
}
```

#### 3. Chat with Document
```bash
curl -X POST "http://localhost:8000/chat" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What are the medication side effects?",
    "top_k": 5,
    "score_threshold": 0.3,
    "include_sources": true
  }'
```

**Response:**
```json
{
  "answer": "Based on the document, the medication has the following side effects...",
  "sources_count": 3,
  "confidence": 0.87,
  "sources": [
    {
      "content": "The medication may cause...",
      "relevance_score": 0.92,
      "rank": 1
    }
  ]
}
```

#### 4. Get Collection Statistics
```bash
curl http://localhost:8000/collection/stats
```

#### 5. Get Chat History
```bash
curl http://localhost:8000/chat/history
```

#### 6. Clear History
```bash
curl -X POST "http://localhost:8000/chat/clear"
```

## Configuration (.env)

```env
# LLM Configuration
LLAMA_MODEL_PATH=./models/llama-model
TEMPERATURE=0.7
MAX_TOKENS=500

# Embeddings Configuration
EMBEDDING_MODEL=all-MiniLM-L6-v2

# ChromaDB Configuration
CHROMA_DB_PATH=./chroma_store
COLLECTION_NAME=Humana_chat_docs

# API Configuration
API_HOST=0.0.0.0
API_PORT=8000
API_DEBUG=False

# PDF Configuration
PDF_DATA_FOLDER=./data
MAX_PDF_SIZE_MB=50

# Chunking Configuration
CHUNK_SIZE=1000
CHUNK_OVERLAP=200
```

## Code Quality

### Docstrings
Every function includes comprehensive docstrings:
- Purpose and behavior
- Arguments with types
- Return values with types
- Exceptions raised

### Error Handling
Custom exceptions for each module:
- `DocumentIngestionError`: Ingestion issues
- `RAGError`: Pipeline errors
- `ChatError`: Chat operation failures
- `HTTPException`: API validation errors

### Edge Cases Handled
- Empty/invalid PDF files
- Oversized documents
- Empty queries
- No documents loaded
- Collection not initialized
- Invalid parameter ranges
- File I/O errors
- Model loading failures

## Testing

### Test Document
```bash
# Create a simple test PDF with pypdf or use an existing one
python ingest.py test_document.pdf
```

### Test Chat with Sample Queries
```python
from chat import RAGChat
from rag import RAGPipeline

# Initialize pipeline
rag = RAGPipeline()

# Test retrieval
chunks = rag.retrieve_relevant_chunks("test query")
print(f"Retrieved {len(chunks)} chunks")
```

## Performance Considerations

| Metric | Value | Notes |
|--------|-------|-------|
| Max PDF Size | 50 MB | Configurable |
| Chunk Size | 1000 chars | Configurable |
| Max Results | 20 | API limit |
| Embedding Dim | 384 | all-MiniLM-L6-v2 |
| Similarity Metric | Cosine | ChromaDB default |

## Troubleshooting

### 1. Import Errors
```bash
pip install -r requirements.txt
```

### 2. Vector DB Not Found
```bash
# Create chroma_store directory
mkdir chroma_store
```

### 3. No Documents in Collection
Upload a PDF first using `/ingest` endpoint

### 4. Slow Embeddings
- first run downloads model (slower)
- Subsequent runs use cached model
- Consider GPU acceleration if available

## Production Deployment

### Using Gunicorn
```bash
gunicorn -w 4 -k uvicorn.workers.UvicornWorker main:app
```

### Docker (Optional)
```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Environment Variables (Production)
- Set `API_DEBUG=False`
- Use absolute paths for model/data directories
- Configure proper CORS origins
- Use environment secrets for sensitive data

## Development

### Code Style
```bash
# Format code
black *.py

# Lint
flake8 *.py

# Type checking
mypy *.py
```

### Running Tests
```bash
pytest -v
pytest -v --cov
```

## Key Design Principles

🎯 **Grounded Responses**: No hallucination - answers only from documents
📄 **Semantic Chunking**: Preserves context and meaning
🔍 **Similarity-Based Retrieval**: Ranked by relevance
💾 **Persistent Storage**: ChromaDB for reproducible results
🛡️ **Type Safety**: Pydantic validation on all inputs
📝 **Comprehensive Logging**: Error messages guide debugging
⚡ **Production Ready**: Clean, tested, documented code

## Security Considerations

⚠️ **Important**:
- Never commit `.env` files with real credentials
- Use environment variables for all sensitive data
- Validate all file uploads (type, size)
- Sanitize user inputs
- Rate limit API endpoints in production
- Use CORS carefully in production

## Limitations & Future Enhancements

### Current Limitations
- Llama integration placeholder (ready for integration)
- Single document per collection (can be extended)
- No authentication/authorization
- No rate limiting

### Future Enhancements
- [ ] Multi-document management
- [ ] User authentication
- [ ] API rate limiting
- [ ] Document metadata filtering
- [ ] Chat export functionality
- [ ] Analytics dashboard
- [ ] Async document processing
- [ ] Multi-language support

## Support

For issues or questions:
1. Check the troubleshooting section
2. Review error messages in logs
3. Verify configuration in `.env`
4. Check API documentation at `/docs`

## License

Proprietary - Healthcare Domain Application

## Version

**v1.0.0** - Initial Release

---

Built with ❤️ for healthcare document analysis
