# AI-Powered Study Assistant 📚

An intelligent RAG (Retrieval-Augmented Generation) based study assistant that helps students prepare efficiently for competitive exams by finding relevant study materials, generating practice questions, quizzes, and creating personalized study plans.

## ✨ Features

### 🎯 Core Features
- **Multi-Format Document Support**: Upload and process PDF, DOCX, and TXT files
- **Intelligent Q&A**: Ask questions and get detailed answers from your study materials
- **Adaptive Quiz Generation**: Create quizzes with multiple difficulty levels (Easy/Medium/Hard)
- **Multiple Question Types**: MCQ, True/False, Short Answer, Fill-in-the-Blanks
- **Flashcard Generation**: Quick revision cards for memorization
- **Study Plan Generator**: Personalized study schedules based on exam timeline
- **Spaced Repetition**: Smart revision scheduling for better retention

### 📊 Analytics & Tracking
- **Progress Dashboard**: Visual analytics with charts and graphs
- **Performance Tracking**: Monitor accuracy by topic and difficulty
- **Quiz History**: Track all your quiz attempts and scores
- **Session Export**: Save your study session data as JSON

### 🎨 Modern UI
- Beautiful gradient-based design with glassmorphism effects
- Responsive layout with intuitive navigation
- Interactive charts using Plotly
- Dark theme optimized for extended study sessions

## 🚀 Getting Started

### Prerequisites
- Python 3.10 or higher
- [Ollama](https://ollama.com/download) installed locally (default) **OR** a Google Gemini API key (cloud)

### Installation

1. **Clone or download this project**

2. **Create and activate a virtual environment**:
```powershell
python -m venv myenv
myenv\Scripts\activate        # Windows
# source myenv/bin/activate   # Linux/Mac
```

3. **Install dependencies**:
```powershell
pip install -r requirements.txt
```

4. **Create a `.env` file** in the project root:
```
# Using Ollama (default) - no API key needed
# GOOGLE_API_KEY=your_api_key_here   <- uncomment only if switching to Gemini
```

### Choose Your AI Backend

#### Option A — Ollama (Default, Local, Free)
1. Download and install Ollama from https://ollama.com/download
2. Pull a model that fits your GPU VRAM:
   - **4GB VRAM (e.g. RTX 3050):** `ollama pull phi`
   - **8GB+ VRAM:** `ollama pull llama3`
3. Make sure `config.py` has:
```python
USE_OLLAMA = True
OLLAMA_MODEL = "phi"   # change to match what you pulled
```

#### Option B — Google Gemini (Cloud, Faster responses)
1. Get a free API key from https://aistudio.google.com
2. Add to your `.env` file: `GOOGLE_API_KEY=your_key_here`
3. Set in `config.py`:
```python
USE_OLLAMA = False
```

### Usage

#### Step 1: Ingest Study Materials

Run the ingestion script to process your study materials:

```powershell
python ingest.py path/to/your/file.pdf
```

**Interactive Mode** (no args):
```powershell
python ingest.py
```
Then choose from:
1. Ingest a single file
2. Ingest multiple files
3. Ingest all files from a directory

#### Step 2: Launch the Application

```powershell
streamlit run app.py
```

The app will open in your browser at `http://localhost:8501`

> **Note for Windows users:** If you see encoding errors, run with:
> ```powershell
> $env:PYTHONIOENCODING="utf-8"; streamlit run app.py
> ```

## 📖 How to Use

### 1. Study Assistant Tab
- Enter your question about any topic from your study materials
- Get detailed explanations with examples and key points
- View source documents used to generate the answer

### 2. Generate Quiz Tab
- Select topic, question type, and difficulty level
- Choose number of questions (1-10)
- Generate quiz and record your score for tracking

### 3. Practice Questions Tab
- Generate open-ended practice questions
- Perfect for deep understanding and exam preparation

### 4. Flashcards Tab
- Create quick revision flashcards
- Ideal for memorizing key concepts and definitions

### 5. Study Planner Tab
- Set your exam date
- List topics to cover
- Get a personalized day-by-day study plan
- View topic summaries for quick revision

### 6. Progress Dashboard Tab
- View overall statistics (topics studied, quizzes taken, accuracy)
- Analyze performance by difficulty level
- Track performance by topic
- Review recent quiz attempts

## 📁 Project Structure

```
AI_based_study_assistant/
├── app.py                    # Main Streamlit application
├── ingest.py                 # Document ingestion script (CLI)
├── config.py                 # Configuration settings
├── document_processor.py     # Multi-format document processing
├── quiz_generator.py         # Quiz and question generation
├── study_planner.py          # Study plan and spaced repetition
├── session_manager.py        # Progress tracking and analytics
├── requirements.txt          # Python dependencies
├── .env                      # Environment variables (create this)
├── chroma_db/                # Vector database (auto-created on ingest)
├── uploaded_docs/            # Uploaded files (auto-created)
└── session_data/             # Exported session data (auto-created)
```

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| **Frontend** | Streamlit with custom CSS |
| **LLM (local)** | Ollama — `phi` model (default) |
| **LLM (cloud)** | Google Gemini 2.0 Flash (optional) |
| **Embeddings** | HuggingFace `all-MiniLM-L6-v2` |
| **Vector Database** | ChromaDB (`langchain-chroma`) |
| **RAG Framework** | LangChain |
| **Visualizations** | Plotly |
| **PDF Processing** | pypdf (via LangChain loader) |
| **DOCX Processing** | python-docx |

## 🎓 Use Cases

Perfect for students preparing for:
- JEE (Joint Entrance Examination)
- NEET (National Eligibility cum Entrance Test)
- GATE (Graduate Aptitude Test in Engineering)
- CAT (Common Admission Test)
- UPSC (Union Public Service Commission)
- Any competitive exam or academic study

## 💡 Tips for Best Results

1. **Quality Study Materials**: Upload comprehensive, well-structured documents
2. **Specific Questions**: Ask clear, specific questions for better answers
3. **Regular Practice**: Take quizzes regularly to track improvement
4. **Use Spaced Repetition**: Follow the study plan for optimal retention
5. **Track Progress**: Review your dashboard weekly to identify weak areas

## 🔧 Configuration

Edit [`config.py`](config.py) to customize:

```python
USE_OLLAMA = True           # True = Ollama (local), False = Gemini (cloud)
OLLAMA_MODEL = "phi"        # Ollama model name (phi, llama3, mistral, etc.)
EMBEDDING_MODEL = "all-MiniLM-L6-v2"  # HuggingFace embedding model
CHUNK_SIZE = 800            # Text chunk size for RAG
TOP_K_RESULTS = 7           # Number of chunks retrieved per query
```

## 🐛 Troubleshooting

| Error | Fix |
|---|---|
| `Vector database not found` | Run `python ingest.py` first |
| `CUDA error` from Ollama | GPU VRAM too small — switch to a smaller model like `phi` |
| `ModuleNotFoundError: pypdf` | Run `pip install pypdf` |
| `GOOGLE_API_KEY not set` | Create `.env` file or set `USE_OLLAMA = True` in config.py |
| Encoding errors on Windows | Run `$env:PYTHONIOENCODING="utf-8"; streamlit run app.py` |

## 📝 Session Management

- **Export Session**: Click "Export Session Data" in sidebar to save progress
- **Reset Session**: Clear all progress and start fresh
- **Session Data**: Stored in `session_data/` directory as JSON files

## 🤝 Contributing

This is a college mini project. Feel free to fork and enhance!

## 📄 License

This project is created for educational purposes.

## 🙏 Acknowledgments

- [Ollama](https://ollama.com) for local LLM inference
- [Google Gemini](https://aistudio.google.com) for cloud AI (optional)
- [LangChain](https://langchain.com) for RAG framework
- [Streamlit](https://streamlit.io) for the web framework
- [HuggingFace](https://huggingface.co) for embedding models
- [ChromaDB](https://www.trychroma.com) for vector storage

---

**Made with ❤️ for competitive exam aspirants**
