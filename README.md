# Hi, I'm Aniket Jadon 👋

**Forward Deployed Engineer | Gen AI & Agentic AI Developer**

I build production Gen AI systems and ship them with the client in the room. Over 3+ years I have worked on multi-agent platforms, RAG pipelines and clinical AI, from enterprise analytics to hospital-grade decision support used by oncologists and tumor boards.

📍 Faridabad, India &nbsp;·&nbsp; 💼 [LinkedIn](https://linkedin.com/in/aniket-jadon) &nbsp;·&nbsp; 🌐 [onerx.ai](https://onerx.ai)

---

## Current project: OneRX, a multi-agent clinical AI system

**[onerx.ai](https://www.onerx.ai/)** is a medical AI platform that summarizes published clinical evidence for doctors and returns cited answers in seconds. I architect and build it at OriginBluy (Aug 2025 – present).

A clinician asks a question, and a set of cooperating agents retrieves the evidence, checks it and returns an answer with its sources.

- **Four LangGraph agentic pipelines**: Medical Specialty, Patient History, Document Extraction and Voice Prescription, each a stateful graph
- **Agent-to-agent communication**: agents exchange tasks and context over the A2A protocol, secured with mTLS
- **Tools through MCP**: Claude calls Model Context Protocol tools for real-time web search inside the answer pipelines
- **Evidence retrieval**: Pinecone hybrid RAG (BM25 + semantic) combined with PubMed, ESMO guidelines and WHO sources, streamed back as Vancouver-formatted citations over SSE
- **Observability**: every agent step, state transition and human-in-the-loop checkpoint is traced in Langfuse, with token usage and per-step latency
- **Security**: PHI field-level encryption, multi-tenant JWT middleware, 3-tier RBAC and a two-layer prompt-injection defense

**In use** (as reported on onerx.ai): 50,000+ queries answered, 3,000+ clinicians, 8 countries, and 93% clinical decision impact in a peer-reviewed study with oncologists.

**Stack:** Python, FastAPI, LangGraph, MCP, A2A, Langfuse, Claude Sonnet / Haiku, Azure OpenAI GPT-4o, Pinecone, Redis, PostgreSQL, Docker, GitHub Actions

## What I work on

- **Multi-agent systems**: stateful LangGraph pipelines, tool calling, MCP, agent-to-agent (A2A) communication, human-in-the-loop
- **RAG and retrieval**: hybrid search (BM25 + semantic), re-ranking, query rewriting, GraphRAG, Corrective RAG
- **Clinical AI**: evidence-backed, cited answers for doctors, medical document extraction, HIPAA-aligned architecture
- **NLP-to-SQL**: natural-language analytics over multi-tenant enterprise data with role-based access
- **LLM security and observability**: PHI encryption, RBAC, prompt-injection defense, end-to-end tracing with Langfuse

## Also at OriginBluy

- **OneOrg.ai**: a multi-tenant enterprise Gen AI platform that turns natural-language questions into optimized SQL, with hierarchical RBAC and 60%+ lower SQL execution latency through async processing and caching.

## Earlier work

- **AnginaX**: a multi-agent LangGraph system for medical query analysis with advanced RAG (Adagen Tech Lab)
- **Real-time video intelligence**: YOLO-based embeddings combined with LLMs for natural-language video querying (Adagen Tech Lab)
- **Enterprise sales and distribution chatbot**: Azure OpenAI GPT-4o with RAG, React.js and Flask on Azure Web Apps (Aisal Analytics)

## Projects on GitHub

| Project | What it does | Stack |
| --- | --- | --- |
| [Agentic-patient-analyzer](https://github.com/Aniketjadon14/Agentic-patient-analyzer) | LangGraph agent that answers questions about patient data: reads the schema, writes SQL, corrects the query when the database rejects it, and summarizes the result | Python, LangGraph, OpenAI, PostgreSQL |
| [rag-chatbot](https://github.com/Aniketjadon14/rag-chatbot) | Retrieval-augmented chatbot with a FastAPI backend and Streamlit front end | Python, FastAPI, ChromaDB, Sentence-Transformers |
| [AI-Agent-Based-Chatbot](https://github.com/Aniketjadon14/AI-Agent-Based-Chatbot) | Local ReAct agent that answers questions over your PDF documents, with a retriever tool and a calculator tool | Python, LangChain, Ollama, ChromaDB, Streamlit |
| [nest_API](https://github.com/Aniketjadon14/nest_API) | REST API built with NestJS | TypeScript, NestJS |
| [myntra](https://github.com/Aniketjadon14/myntra) | E-commerce web app inspired by Myntra with a cart and Stripe Checkout, deployed on AWS Elastic Beanstalk | Python, Django, Stripe, HTML |

## Tech stack

**AI and LLMs:** Claude (Sonnet, Haiku), Azure OpenAI GPT-4o, OpenAI Embeddings, AWS Bedrock, LoRA / QLoRA fine-tuning

**Agents and RAG:** LangGraph, LangChain, MCP, A2A, Pinecone, Chroma DB, Langfuse

**Backend and data:** Python, FastAPI, Flask, PostgreSQL, MongoDB, Redis

**Front end:** JavaScript, React.js

**Cloud and DevOps:** Azure, AWS, GCP, Docker, Kubernetes, Terraform, Ansible, GitHub Actions

## Education

B.Tech, Electronics & Communication Engineering, Manav Rachna University, Faridabad (2023)

---

Open to conversations about agentic AI, clinical AI and forward-deployed engineering. The best way to reach me is [LinkedIn](https://linkedin.com/in/aniket-jadon).
