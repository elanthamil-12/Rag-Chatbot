# 📄 RAG PDF Chatbot

A Retrieval-Augmented Generation (RAG) chatbot that lets you upload any PDF document and ask questions about its contents. Built with **LangChain**, **FAISS**, **Hugging Face Sentence Transformers**, **Google Gemini**, and a custom-styled **Gradio** web interface.

## ✨ Features

- **PDF Document Ingestion:** Extracts text from uploaded PDF files using `PyPDFLoader`.
- **Smart Chunking:** Splits documents into overlapping chunks (`chunk_size=500`, `chunk_overlap=50`) with `RecursiveCharacterTextSplitter`.
- **Semantic Search:** Generates embeddings using `sentence-transformers/all-MiniLM-L6-v2` and stores them in a `FAISS` vector database for fast top-3 (`k=3`) similarity search.
- **Context-Grounded Answers:** Uses Google's `gemini-3.5-flash-lite` model via the `google-genai` SDK, strictly answering from the uploaded document to prevent hallucinations.
- **Custom Gradio UI:** Clean, responsive two-column interface with custom CSS styling and public sharing support (`share=True`).

## 🛠️ Tech Stack

- **LLM:** Google Gemini (`gemini-3.5-flash-lite`) via `google-genai`
- **Embeddings:** Hugging Face (`sentence-transformers/all-MiniLM-L6-v2`)
- **Vector Store:** FAISS (`faiss-cpu`)
- **Framework:** LangChain (`langchain`, `langchain-community`, `langchain-text-splitters`)
- **PDF Loader:** `pypdf`
- **Frontend:** Gradio (`gr.Blocks`)

## 🚀 Getting Started

### 1. Prerequisites
- Python 3.9+ or Google Colab
- A [Google Gemini API Key](https://aistudio.google.com/app/apikey)

### 2. Installation

Install the required dependencies:

```bash
pip install -q langchain langchain-community langchain-text-splitters
pip install -q sentence-transformers faiss-cpu pypdf
pip install -q google-genai gradio
