# 🚀 Ultra-Fast Document Q&A Agent

A high-performance **Retrieval-Augmented Generation (RAG)** pipeline built with **Flowise**. This agent allows users to upload complex documents and query them with near-instant response times, leveraging the Llama 3 architecture on Groq's LPUs.

## 🛠️ The Tech Stack

* **Orchestration:** [FlowiseAI](https://flowiseai.com/)
* **Inference Engine:** [Groq Cloud](https://groq.com/) (Llama 3.3 70B / 8B)
* **Embeddings:** `BAAI/bge-m3` via HuggingFace Inference API
* **Vector Store:** In-Memory / Pinecone
* **Document Parsing:** Recursive Character Text Splitting

## ✨ Key Features

* **Sub-Second Latency:** Utilizing Groq’s hardware for lightning-fast chat responses.
* **Context-Aware Retrieval:** Uses high-ranking MTEB models to ensure the AI finds the exact right information in your documents.
* **Optimized Chunking:** Implements overlapping text splitters to maintain context across document boundaries.
* **Fact-First Logic:** Configured with a `Temperature: 0` setting to minimize hallucinations and prioritize factual accuracy.

## 🏗️ Architecture Flow

1. **Ingestion:** PDF/Docx files are loaded and split into 1000-character chunks.
2. **Vectorization:** Chunks are converted into 1024-dimension vectors using HuggingFace.
3. **Storage:** Vectors are indexed for semantic search.
4. **Query:** User questions trigger a similarity search, and the relevant context is passed to the Llama 3 model on Groq for the final answer.

## 🚀 DEMO
<img width="968" height="627" alt="Screenshot 2026-05-11 004732" src="https://github.com/user-attachments/assets/65541aa4-d44d-47fb-b050-8b40c217e037" />

<img width="1366" height="617" alt="Screenshot 2026-05-11 004756" src="https://github.com/user-attachments/assets/7eea6a23-e09a-49ee-ad6a-387658039cff" />


---

