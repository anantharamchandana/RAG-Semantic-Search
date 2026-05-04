# 🤖 RAG-Based Semantic Search System

> Enterprise document search using LangChain + Hugging Face — RAG pipeline built at Verizon Business Group

---

## 🔍 Problem

Enterprise sales and network operations teams at large telecom providers manage hundreds of runbooks, PDFs, and technical documents across SD-WAN and SD-LAN products. Finding the right information — a configuration step, a troubleshooting procedure, a product comparison — required manually searching through unstructured documents, leading to slow query resolution and inconsistent answers across teams.

**The ask:** Build a system that lets operators ask natural language questions and get accurate, grounded answers from internal documents — without hallucination, without manual search.

---

## 🏗️ Approach

Built a production RAG (Retrieval-Augmented Generation) pipeline that indexes enterprise documents and retrieves contextually relevant passages to ground LLM responses.

### Pipeline Architecture
Documents (PDFs, runbooks, sales docs)
↓
Document Loader (LangChain)
↓
Text Chunking (recursive character splitting)
↓
Embedding Generation (Hugging Face sentence transformers)
↓
Vector Store (semantic index)
↓
Query → Retriever → Ranked Passages → LLM → Grounded Answer

### Key Design Decisions

- 🔒 Used Hugging Face sentence transformers for embeddings — avoided OpenAI API dependency for enterprise data privacy
- 📄 Chunking strategy tuned to document type — shorter chunks for runbooks (precise retrieval), longer for sales docs (context preservation)
- 🎯 Retriever returns top-k passages ranked by cosine similarity before passing to LLM
- 📌 System designed to cite source documents in every response — reducing hallucination risk and building operator trust

---

## 🧰 Tech Stack

| Component | Tool |
|---|---|
| Orchestration | LangChain |
| Embeddings | Hugging Face (sentence-transformers) |
| Vector retrieval | Semantic similarity search |
| Document parsing | LangChain document loaders |
| Language | Python |
| Deployment | Verizon internal infrastructure |

---

## ✅ Results

- Reduced operator query resolution time by **27%** in production
- Enabled semantic search across hundreds of enterprise runbooks, PDFs, and sales documents
- Deployed for Aruba and Meraki SD-LAN sales assistant workflows at Verizon Business Group
- Eliminated manual document trawling for network operations and sales teams

---

## 💡 What I Learned

RAG systems fail in predictable ways — bad chunking loses context, poor embeddings return irrelevant passages, and LLMs hallucinate when retrieved context is ambiguous. The most important engineering work was not the model itself but the retrieval quality: tuning chunk size, overlap, and the number of retrieved passages had more impact on answer quality than any model choice.

---

## 📝 Note on Code

This system was built on proprietary enterprise data at Verizon Business Group and cannot be shared publicly. A working recreation using public data is coming soon — it will demonstrate the same pipeline architecture end to end.

---

*Built and owned at Verizon Business Group — VBG Product AI/ML Team*
