# Legal RAG System ⚖️

A Retrieval-Augmented Generation (RAG) system for civil law research across multiple European jurisdictions.

This project combines:
- Semantic search using FAISS + Sentence Transformers
- Large Language Models (OpenAI / Anthropic / Groq)
- Multi-agent legal reasoning
- Streamlit chat interface
- RAGAS evaluation metrics

Supported jurisdictions:
- 🇮🇹 Italy
- 🇪🇪 Estonia
- 🇸🇮 Slovenia

---

# Features

## Core Capabilities

- Multi-country legal document retrieval
- Vector search with FAISS
- Embedding generation using Sentence Transformers
- Single-agent and multi-agent RAG architectures
- Source-aware legal answers
- Streamlit web UI
- Evaluation with RAGAS metrics
- Google Drive dataset integration for Colab

## Architectures

### Single Agent (ReAct)
A lightweight retrieval + reasoning pipeline using one agent.

### Multi-Agent (Supervisor)
A supervisor-based architecture coordinating multiple reasoning steps for improved answer quality.

---

# Project Structure

```bash
.
├── Legal_RAG_Colab.ipynb
├── README.md
├── requirements.txt
├── data/
│   └── legal_dataset/
├── vector_store/
├── streamlit_app.py
└── results/
    └── ragas_results.csv
```

---

# Installation

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/legal-rag-system.git
cd legal-rag-system
```

## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Environment Variables

Create a `.env` file or use Google Colab Secrets.

Example:

```env
OPENAI_API_KEY=your_openai_key
ANTHROPIC_API_KEY=your_anthropic_key
GROQ_API_KEY=your_groq_key
```

---

# Dataset Setup

Mount Google Drive in Colab:

```python
from google.colab import drive
drive.mount('/content/drive')
```

Set dataset path:

```python
DATA_DIR = '/content/drive/MyDrive/legal_dataset'
```

Expected dataset format:

```bash
legal_dataset/
├── italy/
├── estonia/
└── slovenia/
```

Each folder should contain JSON legal documents.

---

# Running the Notebook

Open the notebook:

```bash
Legal_RAG_Colab.ipynb
```

Run all cells sequentially.

The notebook will:
1. Install dependencies
2. Load API keys
3. Load legal datasets
4. Build FAISS vector indexes
5. Initialize RAG pipelines
6. Launch Streamlit UI
7. Run evaluations
8. Generate RAGAS comparison metrics

---

# Streamlit Application

Launch locally:

```bash
streamlit run streamlit_app.py
```

Features:
- Interactive legal chat
- Source citations
- Architecture switching
- Conversation history
- Multi-agent reasoning

---

# Evaluation

The system uses:
- Context Precision
- Context Recall
- Faithfulness
- Answer Relevancy
- Answer Correctness

via the RAGAS evaluation framework.

Results are exported as:

```bash
ragas_results.csv
```

---

# Technologies Used

## NLP & Embeddings
- Sentence Transformers
- FAISS
- NumPy

## LLM Providers
- OpenAI
- Anthropic
- Groq

## Evaluation
- RAGAS
- Hugging Face Datasets

## UI
- Streamlit

---

# Example Use Cases

- Civil law legal research
- Cross-country legal comparison
- Legal assistant chatbot
- Retrieval evaluation experiments
- Multi-agent RAG benchmarking

---

# Future Improvements

- Add more jurisdictions
- Hybrid search (BM25 + Dense Retrieval)
- Citation grounding
- PDF ingestion pipeline
- Fine-tuned legal embeddings
- Docker deployment
- Persistent vector databases

---

# License

This project is intended for research and educational purposes.

---

# Author

Developed as a Legal AI / RAG research project.
