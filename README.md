# 🚀 Idrak AI

**Idrak AI** is an Enterprise-grade **Agentic RAG (Retrieval-Augmented Generation)** platform built to help developers understand, navigate, debug, and document large-scale codebases with confidence.

Instead of simply searching code, Idrak builds a deep understanding of your repository by combining semantic search, knowledge graphs, AI agents, and retrieval-augmented reasoning. Every response is grounded in your source code with precise citations, making AI assistance reliable, transparent, and production-ready.

---

# 🌟 Why Idrak?

Modern repositories contain thousands of files, complex dependencies, and years of accumulated logic. Idrak acts as an intelligent engineering assistant that understands your entire codebase and helps you:

* 🔍 Search code using natural language
* 🧠 Understand complex business logic
* 🐞 Debug issues with contextual reasoning
* 📖 Generate accurate documentation
* 🔗 Trace relationships across files, classes, APIs, and modules
* 📌 Receive citation-backed answers directly from the source code

---

# 🏗️ Architecture

Idrak follows a scalable microservice architecture designed for enterprise applications.

### Frontend

* Next.js
* React
* Tailwind CSS

### Backend API

* Node.js
* Express.js

### AI Service

* Python
* FastAPI
* LangGraph
* LangChain

### Databases

* PostgreSQL — User management & repository metadata
* Qdrant — Semantic vector search
* Neo4j — Knowledge graph & code relationships
* Redis — Caching, queues & background jobs

---

# ✨ Core Features

### 🧠 Agentic RAG

Leverages intelligent AI agents capable of reasoning over your repository instead of relying on simple document retrieval.

### 🔍 Hybrid Search

Combines lexical search (BM25) with semantic vector search for highly accurate code retrieval.

### 🌐 GraphRAG

Builds a knowledge graph representing imports, function calls, class hierarchies, dependencies, and repository structure for context-aware responses.

### 🤖 Multi-Agent System

Dedicated AI agents collaborate to perform tasks such as:

* Code Understanding
* Repository Search
* Bug Investigation
* Documentation Generation
* Dependency Analysis

### 📄 Citation-Based Responses

Every generated answer references the exact source file and line number, improving trust and reducing hallucinations.

### 🔐 Secure Authentication

JWT-based authentication with secure session management.

### ⚡ High Performance

Redis-powered caching and asynchronous background processing ensure low-latency responses even for large repositories.

---

# 🛠️ Technology Stack

| Layer           | Technology                            |
| --------------- | ------------------------------------- |
| Frontend        | Next.js, React, Tailwind CSS          |
| Backend         | Node.js, Express.js                   |
| AI Engine       | Python, FastAPI, LangGraph, LangChain |
| Database        | PostgreSQL                            |
| Vector Database | Qdrant                                |
| Knowledge Graph | Neo4j                                 |
| Cache & Queue   | Redis                                 |
| Authentication  | JWT                                   |

---

# 🚀 Vision

Idrak is designed to become an intelligent engineering companion capable of understanding software projects the way experienced developers do.

Our long-term vision includes:

* Autonomous repository exploration
* Intelligent code reviews
* AI-assisted refactoring
* Automated architecture documentation
* Repository onboarding for new developers
* Production-ready software engineering agents

---

# 📦 Getting Started

Setup instructions, Docker configuration, environment variables, and deployment guides will be added as the project evolves.

---

# 📜 License

This project is licensed under the MIT License.
