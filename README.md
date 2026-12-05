# Rag-Assignment
# Basic RAG Introduction – Document Question Answering System

## 📌 Project Overview

This project demonstrates a beginner-level implementation of **Retrieval-Augmented Generation (RAG)** using Python, LangChain, Hugging Face Embeddings, ChromaDB, and Google Gemini.

The system reads information from a PDF document, splits it into smaller chunks, converts those chunks into vector embeddings, stores them in a vector database, and retrieves relevant information to generate answers using an LLM.

## 🎯 Project Objectives

- Understand the basic concepts of Retrieval-Augmented Generation (RAG).
- Load and process PDF documents.
- Perform text chunking using Recursive Character Text Splitter.
- Generate text embeddings using Hugging Face.
- Store embeddings in ChromaDB.
- Retrieve relevant document information using similarity search.
- Generate answers using Google Gemini.

## 🛠️ Technologies & Libraries

- Python
- LangChain
- LangChain Community
- Hugging Face
- Sentence Transformers
- ChromaDB
- Google Gemini API
- PyPDF
- Tiktoken

## ⚙️ RAG Architecture

The project follows this basic RAG pipeline:

```text
PDF Document
     ↓
Document Loading
     ↓
Text Chunking
     ↓
Embedding Generation
     ↓
ChromaDB Vector Storage
     ↓
Similarity Search
     ↓
Relevant Context Retrieval
     ↓
Google Gemini LLM
     ↓
Final Answer
```

## 📂 Project Workflow

### Step 1: Environment Setup
Install the required Python libraries.

### Step 2: Import Libraries
Import the necessary modules from LangChain, Hugging Face, ChromaDB, and Google Gemini.

### Step 3: PDF Loading
Load a PDF document using `PyPDFLoader`.

### Step 4: Text Chunking
Split the document into smaller chunks using `RecursiveCharacterTextSplitter`.

- Chunk Size: 500
- Chunk Overlap: 100

### Step 5: Embeddings Generation
Use the Hugging Face model `all-MiniLM-L6-v2` to convert text chunks into 384-dimensional vectors.

### Step 6: Vector Database
Store the generated embeddings in ChromaDB.

### Step 7: Retriever Setup
Retrieve the top 5 most relevant chunks using similarity search.

### Step 8: LLM Integration
Integrate Google Gemini to generate answers based on the retrieved context.

### Step 9: Question Answering
Ask questions about the uploaded PDF and receive answers with source document metadata.

## 📦 Installation

Install the required dependencies:

```bash
pip install langchain langchain-community langchain-google-genai langchain-huggingface
pip install chromadb pypdf tiktoken sentence-transformers
```

## 🔑 API Configuration

Set your Google Gemini API key securely:

```python
import os

os.environ["GEMINI_API_KEY"] = "YOUR_GEMINI_API_KEY"
```

**Important:** Never upload your actual API key to GitHub. Use environment variables or a `.env` file.

## ▶️ How to Run

1. Clone this repository.
2. Install the required dependencies.
3. Add your PDF document.
4. Configure your Gemini API key.
5. Run the Python notebook or script.
6. Ask questions related to your PDF document.

## 💡 Example Query

```python
query = "What is machine learning?"
```

The RAG system retrieves relevant information from the PDF and generates an answer using Google Gemini.

## 📚 Key Concepts Learned

- Retrieval-Augmented Generation (RAG)
- Embeddings and Vector Search
- Vector Databases
- Document Chunking
- Semantic Similarity
- LangChain RetrievalQA
- Large Language Models (LLMs)
- Context-Based Question Answering

## 🚀 Future Improvements

- Build a Streamlit user interface.
- Support multiple PDF documents.
- Add chat history and conversational memory.
- Implement advanced RAG techniques.
- Add document upload functionality.
- Improve retrieval accuracy using reranking.

## 👨‍💻 Author

**Umar Tariq**

## 📄 License

This project is intended for educational and learning purposes.
