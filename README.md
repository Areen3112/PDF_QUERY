# 📚 LangChain PDF Q&A using Astra DB (Cassandra Vector Store)

## 🚀 Overview

This project is a **Retrieval-Augmented Generation (RAG) system** built using **LangChain** that enables users to upload PDF documents and interact with them using natural language queries.

Instead of manually reading long PDFs, users can simply ask questions and receive **context-aware, LLM-powered answers**.

The system uses vector embeddings stored in **:contentReference[oaicite:0]{index=0} / :contentReference[oaicite:1]{index=1}**, enabling fast semantic search and scalable retrieval.

---

## ✨ Features

- 📄 Upload and process PDF documents  
- ✂️ Intelligent text chunking for better retrieval  
- 🧠 Embedding generation using LLMs  
- 🔍 Semantic vector search for relevant context retrieval  
- 💬 Ask questions in natural language  
- ⚡ Fast and scalable retrieval using Astra DB  
- 🤖 Context-aware response generation using LangChain  

---

## 🏗️ Tech Stack

- Python 🐍  
- LangChain 🧠  
- OpenAI / Embedding Models 🤖  
- PyPDF / PDF parsing libraries 📄  
- Astra DB / Cassandra Vector Database 🗄️  
- Vector Similarity Search 🔍  

---

## 📐 Architecture

```text
PDF Document
     ↓
Text Extraction
     ↓
Chunking (splitting into overlapping segments)
     ↓
Embedding Model (text → vector representation)
     ↓
Vector Storage in Astra DB / Cassandra
     ↓
User Question Input
     ↓
Query Embedding Generation
     ↓
Similarity Search (Top-K relevant chunks)
     ↓
Context + Question sent to LLM
     ↓
Final Answer Generated


⚙️ Installation
git clone https://github.com/Areen3112/PDF_query.git
cd langchain-pdf-rag

pip install -r requirements.txt
🔑 Environment Variables

Create a .env file in the root directory:

OPENAI_API_KEY=your_openai_api_key

ASTRA_DB_APPLICATION_TOKEN=your_astra_db_token
ASTRA_DB_ID=your_astra_db_id
ASTRA_DB_REGION=your_astra_region
▶️ Running the Project
python app.py
💡 Example Queries

After uploading a PDF, you can ask:

"Summarize this document"
"What are the key findings?"
"Explain section 3 in simple terms"
"What does the document say about AI?"
📌 Use Cases
📚 Academic research papers
📄 Legal documents
📊 Business reports
🧠 Study materials
📘 Large PDF knowledge bases
🚀 Future Improvements
🌐 Web UI using Streamlit / React
💾 Multi-PDF chat support
🧠 Conversational memory integration
🔎 Hybrid search (keyword + vector)
📑 Page-level citations in responses
⚡ Faster retrieval optimizations
👨‍💻 Author

Areen Joshi
AI Engineering Student | Builder of AI Systems, SaaS & Intelligent Agents
