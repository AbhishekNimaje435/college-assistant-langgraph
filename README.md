# 🎓 College Assistant using Conditional RAG & LangGraph

An AI-powered College Assistant built using **LangGraph**, **LangChain**, **Groq LLM**, **HuggingFace Embeddings**, **FAISS**, and **Streamlit**. The assistant answers student queries related to **academic regulations** and **fee structure** by retrieving relevant information from PDF documents using a **Conditional Retrieval-Augmented Generation (Conditional RAG)** pipeline.

---

## 🚀 Live Demo

🔗 **Live Application:** https://college-assistant-langgraph.onrender.com

---

## 📌 Project Overview

College students often struggle to find information scattered across academic handbooks and fee documents. This project solves that problem by providing an intelligent AI assistant capable of understanding natural language questions and retrieving accurate answers from institutional PDF documents.

The system uses **Conditional RAG**, which first decides whether retrieval is necessary and then fetches only the most relevant document chunks before generating a response with a Large Language Model.

---

## ✨ Features

- 🎓 AI-powered College Assistant
- 📄 PDF-based Question Answering
- 🔍 Semantic Search using FAISS
- 🤖 Conditional RAG with LangGraph
- 🧠 HuggingFace Embeddings
- ⚡ Groq LLM Integration
- 💬 Interactive Streamlit Interface
- 🚀 Deployed on Render

---

## 🏗️ Architecture

```text
User Question
      │
      ▼
 Streamlit UI
      │
      ▼
Conditional RAG (LangGraph)
      │
      ├───────────────► Retrieval Required?
      │                     │
      │                     ▼
      │               PDF Loader
      │                     │
      │               Text Splitter
      │                     │
      │            HuggingFace Embeddings
      │                     │
      │                  FAISS Index
      │                     │
      └──────────────► Relevant Context
                            │
                            ▼
                      Groq LLM
                            │
                            ▼
                      Final Answer
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|----------|
| Python | Backend Development |
| Streamlit | User Interface |
| LangGraph | Workflow Orchestration |
| LangChain | LLM Framework |
| Groq | Large Language Model |
| HuggingFace | Text Embeddings |
| FAISS | Vector Search |
| PyPDF | PDF Loading |

---

## 📂 Project Structure

```text
College-Assistant/
│
├── app.py
├── conditional_RAG.py
├── academics_handbook.pdf
├── fee_structure.pdf
├── requirements.txt
├── .gitignore
└── README.md
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/AbhishekNimaje435/college-assistant-langgraph.git
```

```bash
cd college-assistant-langgraph
```

### Create Virtual Environment

```bash
python -m venv .venv
```

### Activate Environment

Windows

```bash
.venv\Scripts\activate
```

Linux / macOS

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
python -m pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file inside the project.

```env
GROQ_API_KEY=your_groq_api_key
```

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

---

## 📚 Knowledge Base

The assistant retrieves information from the following documents:

- 📘 Academic Handbook
- 💰 Fee Structure

---

## 💡 Example Questions

- What is the attendance requirement?
- What is the fee structure for BCA?
- What are the examination rules?
- What is the refund policy?
- What documents are required for admission?
- What is the university fee?

---

## 📈 Future Improvements

- Multi-PDF Support
- Chat History
- Conversation Memory
- Voice Assistant
- Multi-Agent Workflow
- Hybrid Search (BM25 + Vector Search)
- Admin Dashboard
- Cloud Vector Database

---

## 👨‍💻 Author

### Abhishek Nimaje

Aspiring AI & Data Science Engineer passionate about building intelligent applications using LLMs, LangGraph, Machine Learning, and Generative AI.

### Connect with Me

- GitHub: https://github.com/AbhishekNimaje435
- LinkedIn: *(Add your LinkedIn profile here)*

---

## ⭐ If you found this project useful, consider giving it a Star!