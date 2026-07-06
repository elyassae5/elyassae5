# El Yassae Mahria

AI Engineer @ Studocu · Computer Science student @ VU Amsterdam

I build and ship production AI systems and full-stack applications. Everything below is deployed and used by real people.

---

## What I do

- **Agentic AI systems** — LLM agents with tool use, RAG pipelines, and evaluation (LangGraph, Anthropic SDK, Langfuse)
- **Full-stack applications** — Next.js, TypeScript, React on the front, Python/FastAPI on the back
- **AI automation pipelines** — document processing, form automation, and workflow systems that connect real business tools

Currently: building AI study features at Studocu (70M+ monthly users), engineering an AI document extraction system at Aerox, and running [Lanceer Studio](https://www.lanceerstudio.nl/en) on the side.

---

## Selected work

### 🕌 School Management Platform
Production, bilingual (Dutch/Arabic, full RTL) platform digitizing a mosque school's operations — 3 classes, 25+ students, 8+ teachers. Phone-OTP auth, role-based access, GDPR-conscious children's data handling, atomic teaching workflows, parent portal.
`TypeScript · Next.js · PostgreSQL · Drizzle · Playwright · GitHub Actions CI`

### 🤖 YamieBot — Agentic RAG Assistant
Production WhatsApp assistant for a multi-brand restaurant group. Claude controls its own retrieval via tool use: deciding when to search, which knowledge domains to target, and refining searches mid-turn. React admin dashboard with full retrieval debug logs.
`Python · FastAPI · Anthropic SDK · Pinecone · Redis · Twilio`

### 📄 Go/No-Go Automation Pipeline
Form submissions → deterministic rule engine → Notion → Claude-generated Dutch narrative reports → routed emails. Full Langfuse observability, replay system for failed submissions. First of 8 planned form automations.
`Python · FastAPI · Claude · Notion API · Langfuse · Railway`

### 📰 AI Newsletter Pipeline
Fully autonomous daily pipeline: scrapes 5 news sources, curates with Claude, ships an HTML newsletter via Gmail. Runs unattended on a VPS for about a cent a day.
`Python · Anthropic SDK · Gmail API (OAuth2) · n8n · Docker`

### 🎓 Study Companion — LangGraph RAG Agent
LangGraph agent answering questions over study notes with citations. Router node with conditional edges, FAISS retrieval, Langfuse tracing, LLM-as-judge eval suite.
`LangGraph · LangChain · FAISS · Langfuse`

Also: selected from 100+ students for **Aurora** (AISO × ABN AMRO) — an agentic AI system for content teams at the bank.

---

## Stack

**AI/LLM** — Anthropic, OpenAI, Gemini APIs · RAG · agentic workflows & tool use · LangGraph · LlamaIndex · Langfuse · Pinecone · LLM evaluation
**Languages & frameworks** — Python (FastAPI, Pydantic) · TypeScript · Next.js · React · Node.js
**Infra** — PostgreSQL · Supabase · Redis · Docker · Railway · Vercel · VPS (Ubuntu) · GitHub Actions

---

📫 melyassae@gmail.com · [LinkedIn](https://www.linkedin.com/in/el-yassae-mahria-a2274131a/)
