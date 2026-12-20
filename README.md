# Langgraph-RAG-Groq-Agentic-workflows
Progressive LangGraph and LangChain implementations demonstrating stateful chatbots, adaptive RAG routing with AstraDB, and tool-calling agents powered by openai/gpt-oss-120b on Groq.
# LangGraph & Groq Agentic Workflows

A collection of progressive Jupyter notebooks demonstrating how to build stateful AI chatbots, adaptive Retrieval-Augmented Generation (RAG) routers, and autonomous tool-calling agents using **LangGraph**, **LangChain**, and **`openai/gpt-oss-120b`** via **Groq**.

---

## 📂 Repository Overview

| Notebook | Architecture | Key Concepts Covered |
| :--- | :--- | :--- |
| **1. Basic Chatbot** | Linear `StateGraph` (`START` → `Chatbot` → `END`) | State management with `TypedDict` and `add_messages`, Groq integration, and LangSmith tracing. |
| **2. Adaptive RAG Router** | Conditional Routing Graph | Web document ingestion, HuggingFace embeddings, **DataStax AstraDB** vector storage, and structured LLM query routing (RAG vs. Wikipedia). |
| **3. Tool-Calling Agent** | Cyclical ReAct Graph (`Chatbot` ⇄ `Tools`) | Binding external tools (**Wikipedia** & **ArXiv**) to the LLM, prebuilt `ToolNode`, and `tools_condition` loops. |

---

## 🛠️ Tech Stack

*   **Orchestration & Observability:** LangGraph, LangChain, LangSmith
*   **LLM Inference:** Groq (`openai/gpt-oss-120b`)
*   **Vector Store & Embeddings:** DataStax AstraDB (`cassio`), HuggingFace (`all-MiniLM-L6-v2`)
*   **External Tools:** Wikipedia API, ArXiv API
