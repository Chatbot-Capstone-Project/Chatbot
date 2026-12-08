# University of New Haven (UNH) MS Data Science AI Program Assistant
An AI-powered Retrieval-Augmented Generation (RAG) chatbot designed for the Master of Science in Data Science (MSDS) department at the University of New Haven. This assistant provides 24/7 automated responses to prospective and current student inquiries, covering admissions, international student services, course registration, career development, and campus resources, reducing administrative workload for the program director.

## Features & Architecture
* Retrieval-Augmented Generation (RAG): Queries a local vector database to ground LLM responses in official university documents, handbooks, catalogs, and department FAQs.
* Local LLM Inference: Powered by Llama-2-13B-Chat (llama-2-13b-chat.Q5_K_M.gguf) via llama.cpp and LangChain for privacy-preserving, local CPU/GPU execution.
* Conversation Memory: Uses a bounded SentenceQueue (collections.deque) to maintain rolling context across multi-turn student interactions.
* Automated ETL Pipeline: Orchestrated with Prefect (and optional Dask task runners) to crawl the UNH sitemap, filter domain-relevant PDFs and web pages, extract and chunk text, map source URLs, and ingest embeddings into ChromaDB.
* Web Chat Interface: Lightweight Flask backend serving a real-time chat frontend (chat.html).


## Model Selection & Evaluation
A comparative evaluation was conducted between GPT-2 and Llama-2 on domain-specific student Q&A pairs. Llama-2 was selected for deployment based on superior retrieval-augmented generation accuracy:

| Metric | Llama-2 Score |
| :--- | :---: |
| **Precision** | `0.8402` |
| **F1 Score** | `0.6059` |

## Tech Stack
* **LLM & Orchestration:** LangChain, llama-cpp-python (Llama-2-13B-Chat GGUF)
* **Vector Database & Embeddings:** ChromaDB (PersistentClient), Sentence-Transformers (all-MiniLM-L6-v2)
* **ETL & Workflow Automation:** Prefect, Dask (prefect-dask), BeautifulSoup4, pypdf, NLTK, Pandas
* **Web Framework:** Flask


## Project Structure
```text
├── app.py                              # Flask web server, SentenceQueue, and RAG QA chain
├── etl_pipeline.py                     # Prefect / Dask flow for sitemap filtering, PDF download, & NLP preprocessing
├── ingest_chromadb.py                  # PDF chunking and ChromaDB ingestion script
├── url_mapping.json                    # Maps PDF filenames to original UNH / Google Drive source URLs
├── FAQ/
│   └── MSDS_FAQ.csv                    # Departmental FAQ dataset
├── PDFs/                               # Downloaded university PDFs
├── chromaDB_client/                    # Persistent ChromaDB storage directory
├── model/
│   └── llama-2-13b-chat.Q5_K_M.gguf   # Local quantized Llama-2 model file
└── templates/
    └── chat.html                       # Chat UI template
```


## Setup & Installation
1. Prerequisites
* Python 3.10+
* Quantized Llama-2 GGUF model file (llama-2-13b-chat.Q5_K_M.gguf) placed in the model/ directory.

2. Install Dependencies

Bash
```bash
pip install flask langchain langchain-community llama-cpp-python chromadb sentence-transformers pypdf prefect prefect-dask beautifulsoup4 lxml pandas nltk requests
```

Download required NLTK corpora (used in text normalization/preprocessing):

Python
```bash
import nltk
nltk.download('punkt')
nltk.download('stopwords')
nltk.download('wordnet')
```bash

## Usage
Step 1: Run the ETL & Vector Ingestion Pipeline
Update the local directory paths (db_path and folder_path) in your ingestion and app scripts if needed, then run the data pipeline to fetch documents and populate ChromaDB:

Bash
```bash
# 1. Scrape sitemap PDFs, load FAQs, and preprocess documents
python etl_pipeline.py

# 2. Generate embeddings (all-MiniLM-L6-v2) and store chunks in ChromaDB
python ingest_chromadb.py
```

Step 2: Start the Chatbot Web Application
Launch the Flask server:

Bash
```bash
python app.py
```

Open your browser and navigate to [http://127.0.0.1:5000/](http://127.0.0.1:5000/) to interact with the assistant.

## Data Sources
The knowledge base aggregates structured and unstructured resources across key university domains (data-science, international, immigration, visa, registrar, bursars, one-stop, career, library, counseling), including:
* MS Data Science Program Catalogs, Registration Paths, and Orientation Guides
* International Student Handbooks, OPT / STEM Extension Guides, and I-20 Financial Statements
* Internship Guides (ChargerLink), Bursar/One-Stop Policies, and Departmental FAQs (MSDS_FAQ.csv)
