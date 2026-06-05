# 📡 RAG Telecom Customer Support Chatbot

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://rag-telecom-chatbot-ezbqwwqwuiuqcmsdcyazsy.streamlit.app/)

An advanced, Retrieval-Augmented Generation (RAG) customer care chatbot tailored for telecom support. It answers complex user queries about mobile connectivity, billing, SIM activation, and international roaming by dynamically retrieving context from three distinct knowledge sources and generating precise responses using **Qwen-3-32B** via the high-performance **Groq API**.

---

## 🏗️ Architecture

```
                 ┌───────────────────┐
                 │   User Question   │
                 └─────────┬─────────┘
                           │
                           ▼
          ┌─────────────────────────────────┐
          │        Merged Retriever         │
          │  (top-k retrieved from stores)  │
          └────────────────┬────────────────┘
                           │
         ┌─────────────────┼─────────────────┐
         ▼                 ▼                 ▼
 ┌───────────────┐ ┌───────────────┐ ┌───────────────┐
 │   ChromaDB    │ │   ChromaDB    │ │   ChromaDB    │
 │     "faq"     │ │   "tickets"   │ │   "guides"    │
 │ (CSV entries) │ │ (SQLite DB)   │ │ (PDF Chunks)  │
 └───────┬───────┘ └───────┬───────┘ └───────┬───────┘
         │                 │                 │
         └─────────────────┼─────────────────┘
                           │
                           ▼
          ┌─────────────────────────────────┐
          │       ChatPromptTemplate        │
          └────────────────┬────────────────┘
                           │
                           ▼
          ┌─────────────────────────────────┐
          │     Qwen3-32B Model (Groq)      │
          └────────────────┬────────────────┘
                           │
                           ▼
          ┌─────────────────────────────────┐
          │         Synthesized Answer      │
          └─────────────────────────────────┘
```

### Key Technical Specs:
*   **Embedding Model:** `sentence-transformers/all-MiniLM-L6-v2` (runs locally via Hugging Face)
*   **LLM Generator:** `qwen/qwen3-32b` served via [Groq](https://groq.com)
*   **Vector Database:** [ChromaDB](https://www.trychroma.com/) (local persisted storage)

---

## 📂 Project Structure

```
rag-telecom-chatbot/
├── app.py              # Streamlit Web UI
├── main.py             # CLI-based interactive prompt
├── rag_chain.py        # Orchestrates the LangChain RAG pipeline
├── retriever.py        # Merges and filters retrievals from the three Chroma collections
├── ingest_faq.py       # Ingests data/faq.csv into the 'faq' collection
├── ingest_tickets.py   # Ingests data/tickets.db (SQLite) into the 'tickets' collection
├── ingest_pdf.py       # Chunks and ingests data/telecom_guide.pdf into the 'guides' collection
├── data/
│   ├── faq.csv             # Structured FAQ question/answer dataset
│   ├── tickets.db          # SQLite DB containing historical customer support tickets
│   ├── telecom_guide.pdf   # Official Telecom User Guide
│   ├── seed_tickets.py     # Database seeder script for SQLite
│   └── generate_pdf.py     # PDF generator script for the guide
├── chroma_store/       # Persisted ChromaDB vectors directory (Git ignored)
├── pyproject.toml      # Dependency & package configuration
├── uv.lock             # Lockfile for reproducible builds
└── .env.example        # Reference environment variables template
```

---

## 🛠️ Setup & Installation

### 1. Clone the Repository
Clone the repository and navigate to the project directory:
```bash
git clone https://github.com/sarthakgupta99/rag-telecom-chatbot.git
cd rag-telecom-chatbot
```

### 2. Install Dependencies
This project is optimized for Python 3.11+ using the [uv package manager](https://docs.astral.sh/uv/) for lightning-fast setup:
```bash
uv sync
```
*Or via standard pip installation:*
```bash
pip install -e .
```

### 3. Configure Environment Variables
Copy the template configuration file to `.env`:
```bash
cp .env.example .env
```
Open the `.env` file and fill in your keys:
```env
GROQ_API_KEY=your_groq_api_key_here
HF_TOKEN=your_huggingface_token_here
```
> [!NOTE]
> *   Obtain a free Groq API Key from the [Groq Console](https://console.groq.com).
> *   Obtain a Hugging Face token from [Hugging Face Settings](https://huggingface.co/settings/tokens) to download the embedding model.

---

## 💾 Data Ingestion

Run the ingestion scripts to build and seed your local vector database. Each script embeds its data source and writes to `chroma_store/`:

```bash
python3 ingest_faq.py
python3 ingest_tickets.py
python3 ingest_pdf.py
```

---

## 🚀 Running the App

### Option A: Streamlit Web UI (Recommended)
Launch the modern, responsive web chat interface:
```bash
python3 -m streamlit run app.py
```
*   **Access Port:** Opens automatically at `http://localhost:8501`.
*   **Features:** Includes quick-click sample questions, persistent session state conversation tracking, and a sidebar to clear history.

### Option B: Interactive CLI Prompt
Launch a terminal-based interactive agent chat session:
```bash
python3 main.py
```
*   Type your query and press **Enter**.
*   Type `quit`, `exit`, or `q` to leave the session.

---

## 🛠️ Troubleshooting (macOS Deadlock Resolution)

On macOS systems (especially Apple Silicon / ARM64), if you run into a hang/deadlock printing a low-level log such as:
```
[mutex.cc : 452] RAW: Lock blocking 0x1126281a8   @
```
This is a known conflict in the C++ Abseil library, which occurs when Hugging Face's `transformers` detects and tries to import a globally-installed `tensorflow` module alongside PyTorch.

**Solution Built into this Project:**
We have patched `importlib.util.find_spec` at the very beginning of the entry points (`app.py`, `main.py`, `ingest_*.py`) to prevent `transformers` from detecting and loading TensorFlow:
```python
import importlib.util
orig_find_spec = importlib.util.find_spec
importlib.util.find_spec = lambda name, pkg=None: None if name.startswith("tensorflow") else orig_find_spec(name, pkg)
```
This forces the system to bypass TensorFlow and initialize cleanly using PyTorch, resolving all startup freezes.

---

## 📊 Knowledge Sources & Retrieval

| Collection | Source File | Chunking & Granularity |
| :--- | :--- | :--- |
| `faq` | `data/faq.csv` | Full Q&A document per row |
| `tickets` | `data/tickets.db` | Combined ticket issue + resolution block |
| `guides` | `data/telecom_guide.pdf` | Chunks of 600 characters with 100-character overlap |

The RAG chain fetches the top 3 documents from each collection (9 total documents) to synthesize a fully contextual response.
