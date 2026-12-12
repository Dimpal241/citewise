# CiteWise

**Ask questions across your research papers — every answer is footnoted with the exact page number and verbatim sentence.**

🔗 **Live Demo:** [https://citewise-three.vercel.app/](https://citewise-three.vercel.app/)

---

## Overview

CiteWise is a full-stack Retrieval-Augmented Generation (RAG) web application built for researchers, students, and analysts. Upload multiple academic PDFs and query them in natural language to receive grounded, citation-backed answers where every claim is footnoted with the exact source document, page number, and supporting sentence.

---

## Key Features

- **Multi-Paper Q&A:** Upload and query across multiple research papers simultaneously in a single workspace.
- **Exact Verbatim Citations:** Every generated response includes inline footnotes referencing the exact page number and verbatim sentence from the source PDF.
- **Low-Latency AI Reasoning:** Powered by LangChain and Groq for fast document retrieval and synthesis.
- **Persistent Cloud Storage:** User sessions, metadata, and document records managed via Supabase.
- **Full-Stack Cloud Deployment:** Angular frontend hosted on Vercel and containerized FastAPI backend deployed on Render.

---

## Tech Stack

| Layer | Technology | Deployment |
| :--- | :--- | :--- |
| **Frontend** | Angular, TypeScript, CSS | Vercel |
| **Backend** | Python, FastAPI, LangChain, Groq | Render (Docker) |
| **Database & Auth** | Supabase | Supabase Cloud |

---

## Project Structure

```text
citewise/
├── backend/       # FastAPI + LangChain RAG pipeline -> deploys to Render (Docker)
├── frontend/      # Angular web application          -> deploys to Vercel
└── render.yaml    # Render blueprint configuration & environment setup
