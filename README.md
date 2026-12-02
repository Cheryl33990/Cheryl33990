## Hi, I'm Chin-Jou (Cheryl) 👋

I'm an **AI Application Engineer** based in Taiwan who builds AI tools people actually use. I care less about a model's benchmark score and more about whether it works in someone's real workflow.

I started out in civil engineering. At National Taiwan University, my master's research applied YOLOv8 to detect cracks and spalling in construction images. While working on it, I kept asking one question: *beyond accuracy, how does AI actually get used?*

From 2024 to 2026, I worked as a software engineer at a construction company with 500+ employees, where I turned that question into shipped systems:

- 🔎 **Enterprise RAG knowledge platform.** I built the company's first RAG Q&A platform on my own in 3 months, used by 200–300 colleagues. It combines Open WebUI, Wiki.js, Elasticsearch and LLM APIs. An n8n pipeline brings each department's documents into the knowledge base automatically.
- 📱 **MEP inspection platform.** I led this Next.js + FastAPI system from 0 to 1. It replaced paper records and manual copying into Excel with mobile-first data entry on the jobsite.
- 🏗️ **Rebar placement algorithm + CAD plugin.** I translated structural engineering rules into code, then drew the results directly into drawings through a C#/.NET plugin for AutoCAD/ZWCAD.

Now I'm working on making RAG systems **verifiable and trustworthy**, using spec-driven development, TDD and AI coding agents along the way.

## Featured Projects

* [**ipas-learning-hub**](https://github.com/Cheryl33990/ipas-learning-hub): A local RAG system with citation checks and links to source PDF pages. On 631 held-out official iPAS exam questions, hybrid retrieval (BM25 + BGE-M3, fused with RRF) reached **86.2% multiple-choice accuracy** versus **81.1%** for BM25 alone, a gain of **5.07 percentage points**. A React + FastAPI workbench lets users compare retrieval results and inspect the evidence behind answers.
* [**problem-def-template**](https://github.com/Cheryl33990/problem-def-template): A method for AI-assisted development that starts from a vague problem and moves forward on evidence: briefs, acceptance criteria, ADRs and CI-checked docs. Available in EN and 繁中.
* [**ascii-sakura**](https://github.com/Cheryl33990/ascii-sakura): A cherry-blossom canal drawn in ASCII. It's a seeded particle simulation on Canvas 2D with zero dependencies, made just for fun 🌸

## Tech Stack

* **AI / LLM:** RAG · Hybrid Search (BM25 + Vector + RRF) · Elasticsearch · pgvector · vLLM · LLM APIs · PyTorch
* **Backend & Full-stack:** Python · FastAPI · Next.js · React · TypeScript · PostgreSQL · Prisma
* **Integration & Ops:** n8n · Docker Compose · GitHub Actions
* **Quality & AI-assisted Dev:** pytest · Vitest · Playwright · SDD / TDD · Claude Code · Codex

## Let's Connect

I'm open to AI application engineering roles, and remote work is welcome. Feel free to reach out on [LinkedIn](https://www.linkedin.com/in/chin-jou-liao-2a3109275/)!
