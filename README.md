<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=220&section=header&text=Zeiad%20Gamal&fontSize=64&fontColor=ffffff&fontAlignY=36&desc=AI%20Engineer%20%C2%B7%20Backend%20%C2%B7%20Distributed%20Systems%20%C2%B7%20Full-Stack&descAlignY=58&descSize=18&animation=twinkling" width="100%"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=A78BFA&center=true&vCenter=true&width=640&lines=RAG+agents+with+human+approval+%F0%9F%A4%96;MCP+tools+that+stop+AI+from+inventing+facts+%F0%9F%9B%A1%EF%B8%8F;Raft+consensus+in+Go,+checked+for+linearizability+%E2%9A%99%EF%B8%8F;FastAPI+%C2%B7+LangGraph+%C2%B7+Postgres+%C2%B7+Go+%C2%B7+Flutter;Turning+ideas+into+shipped+products+%F0%9F%9A%80" alt="Typing SVG" />
</a>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ziad-gamal-506b99222/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:zeyadgamal2003@gmail.com)
[![Location](https://img.shields.io/badge/Cairo,_Egypt-2D9CDB?style=for-the-badge&logo=googlemaps&logoColor=white)](https://maps.google.com/?q=Cairo,Egypt)
![Profile views](https://hits.sh/github.com/zeiado.svg?style=for-the-badge&label=Profile%20views&color=7c3aed&labelColor=302b63)

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## 👋 About Me

I'm a software engineer in Cairo, Egypt 🇪🇬. I build AI systems that hold up outside the demo: agents that pause for a human before they change anything, retrieval that can't leak one customer's data to another, and tools that stop a model from making things up. I also like going lower in the stack, which is how I ended up writing a Raft key-value store in Go.

Since 2024 I've worked on AI training and evaluation (RLHF data, coding tasks for agent benchmarks, fuzzing tasks) with Labelbox, AfterQuery and Alignerr, and freelanced on backend and AI projects, including a 10-module ERP for a client. My graduation project, **EyeLink**, an AI accessibility app for visually impaired people, earned an **A+**.

<div align="center">
  <img src="assets/terminal.svg" width="760" alt="Animated terminal: whoami, projects, and current status"/>
</div>
<br/>

<table>
<tr>
<td valign="top" width="50%">

**🔭 Currently**
- 🚚 Building **[shipment-copilot](https://github.com/zeiado/shipment-copilot)**, a RAG + LangGraph support agent with a full eval harness
- 📄 Maintaining **[cv-agent](https://github.com/zeiado/cv-agent)**, an open-source MCP server on npm and the official MCP Registry
- 📋 Adding a bilingual Next.js web app to **[ApplyTrack](https://github.com/zeiado/applytrack)**
- 🧪 Writing agent evaluation tasks and fuzzing harnesses for AI training

</td>
<td valign="top" width="50%">

**⚡ Quick facts**
- 🎓 B.Sc. Computer Science, Al-Obour High Institute (2025)
- 💼 DEPI Full-Stack .NET Internship, Ministry of Communications
- 🧑‍💻 Freelancing since 2024 (backend, AI, Flutter)
- 🗣️ Arabic (native) · English (B2)

</td>
</tr>
</table>

<img src="assets/divider.svg" width="100%" alt=""/>

## 🚀 Featured Projects

### 🚚 [shipment-copilot](https://github.com/zeiado/shipment-copilot) · Spotlight
A multi-tenant support copilot for a fictional parcel carrier, built to show AI engineering end to end. Customers ask about policy and their own parcels; answers come from their own contract with citations, and a reschedule request **pauses the agent until a staff member approves it**, even across a restart.

- 🔎 Hybrid search (pgvector HNSW + Postgres full-text, fused with RRF) and cross-encoder reranking, with the tenant filter inside the SQL, never as a post-filter
- 🛡️ Planted prompt injections in the corpus, tenant checks inside tools, PII masking, an append-only audit log
- 📏 50-case eval set: **0 cross-tenant leaks**, **100% approval-gate compliance**, 93% Hit@5 on retrieval, with cost and latency per question
- 💸 Runs free on Ollama by default; Anthropic and OpenAI sit behind one interface with a hard monthly spend cap

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-0A0A0A?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

### 📄 [cv-agent](https://github.com/zeiado/cv-agent) · Open source
An MCP server and CLI that runs inside the AI agent you already use (Claude Desktop, Claude Code, Cursor) to build, review and tailor your CV. The agent writes; cv-agent **rejects any number, employer, technology or skill that isn't in your real profile**, then renders an ATS-safe PDF. No API key, no account, your data stays on your machine.

One-click install for Claude Desktop, a Claude Code plugin, published on npm and listed in the official MCP Registry.

[![npm](https://img.shields.io/npm/v/cv-agent-mcp?style=flat-square&logo=npm&logoColor=white&color=CB3837)](https://www.npmjs.com/package/cv-agent-mcp)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-server-6E56CF?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

<table>
<tr>
<td width="50%" valign="top">

### ⚙️ [kvraft](https://github.com/zeiado/kvraft)
A fault-tolerant, linearizable key-value store on Raft, written from scratch in Go with zero runtime dependencies. Pre-Vote, ReadIndex reads, snapshots, and a crash-safe WAL with group commit. A chaos tester crashes nodes, splits the network and cuts power to every node while clients write, then **proves each history is linearizable**. Killing the leader mid-benchmark: one election, **0 failed requests**.

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Raft](https://img.shields.io/badge/Raft-consensus-555555?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</td>
<td width="50%" valign="top">

### 📋 [ApplyTrack](https://github.com/zeiado/applytrack) · [Live ↗](https://applytrack-production-jxnw.onrender.com/docs)
A production-style job-search tracker API built like a team project: requirements, design docs, ADRs, one reviewed PR per feature, **350+ tests at 100% coverage**, `mypy --strict`, Semgrep and dependency audits in CI, and tag-driven Docker releases with provenance. Row locks keep concurrent status changes safe, and a test proves there are no N+1 queries.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Coverage](https://img.shields.io/badge/coverage-100%25-brightgreen?style=flat-square)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛡️ [Resilient Agent Runner](https://github.com/zeiado/resilient-agent-runner)
Runs multi-step AI agent tasks and keeps them correct when things break. Every step is checkpointed in Postgres, so runs survive worker crashes, retry tools safely, wait for human approval before side effects, and never send the same email twice. Agents also get a retrieval memory (Ollama embeddings, ChromaDB).

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Postgres](https://img.shields.io/badge/Postgres-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

</td>
<td width="50%" valign="top">

### 🛰️ [SatAnalysis](https://github.com/zeiado/SatAnalysis)
Draw an area on a map and get building footprints, density, and land-use stats from Microsoft's Global Building Footprints. Includes a free geospatial similarity search that streams multi-spectral satellite imagery and finds matching terrain.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Rasterio](https://img.shields.io/badge/Rasterio-4B8BBE?style=flat-square)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 💊 [DDI Prediction](https://github.com/zeiado/DDI-Prediction)
A mobile app that predicts drug-drug interactions with a deep learning model trained on molecular fingerprints, so patients and clinicians can check medication combinations before they cause harm.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

</td>
<td width="50%" valign="top">

### 🚗 [AutoFlow](https://github.com/zeiado/AutoFlow)
A bilingual (English/Arabic, RTL-aware) management system for car repair shops: smart booking with conflict-free time slots, a real-time service queue, live notifications, and admin/mechanic dashboards secured with row-level security.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)

</td>
</tr>
</table>

<details>
<summary><b>🧰 More things I've built</b></summary>
<br/>

| Project | What it does |
|:---|:---|
| 🌍 **[GeoVision AI](https://github.com/zeiado/-GeoVisoin-AI)** | Annotate satellite or drone imagery, fine-tune YOLOv8, and view detections on an interactive map |
| 🍽️ **[Weqaya](https://github.com/zeiado/Weqayaa)** · [Live ↗](https://weqayaa.vercel.app) | AI nutrition companion for university students with personalized meal recommendations |
| 📝 **[Ajaia Docs](https://github.com/zeiado/ajaia-docs)** | Collaborative rich-text editor with sharing roles, Markdown import and conflict-safe autosave (React, Tiptap, Neon) |
| 🦯 **EyeLink** *(graduation project, A+)* | AI accessibility app for the visually impaired: real-time object detection (YOLOv8) plus live video calls with volunteers (Flutter, Firebase, Agora RTC) |
| 🏢 **[Cvision](https://github.com/zeiado/Cvision)** | Finds a reference building inside a city or aerial photo using vision-language models |
| 🌾 **[Irrigation Circle Detector](https://github.com/zeiado/Nav-Project)** | Classical OpenCV pipeline that detects center-pivot farms in satellite images |
| ♟️ **[Chess Engine](https://github.com/zeiado/Chess_engine)** | Vanilla JS engine with minimax and alpha-beta pruning, rated around 1900 ELO |
| 💍 **[Uno Jewellery](https://github.com/zeiado/unoFront)** · [Live ↗](https://uno-front-eosin.vercel.app) | Bilingual storefront prototype for an Egyptian gold jewellery brand |
| 💪 **[Fitness App](https://github.com/zeiado/Fitness-App)** | Role-based fitness platform with Stripe payments (.NET 8, ASP.NET Core, EF Core) |

</details>

<img src="assets/divider.svg" width="100%" alt=""/>

## 🛠️ Tech Stack

<div align="center">

**Languages**<br/>
<img src="https://skillicons.dev/icons?i=python,ts,js,go,cs,dart,rust,c,html,css&theme=dark" />

**Frontend & Mobile**<br/>
<img src="https://skillicons.dev/icons?i=react,nextjs,vite,tailwind,flutter&theme=dark" />

**Backend & Data**<br/>
<img src="https://skillicons.dev/icons?i=fastapi,django,nodejs,dotnet,postgres,redis,supabase,firebase,mysql&theme=dark" />

**AI / ML**<br/>
<img src="https://skillicons.dev/icons?i=pytorch,tensorflow,opencv,sklearn&theme=dark" />

**DevOps & Tools**<br/>
<img src="https://skillicons.dev/icons?i=docker,githubactions,nginx,linux,git,github,vercel,vscode&theme=dark" />

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## 📊 GitHub Stats

<div align="center">
  <img src="https://raw.githubusercontent.com/zeiado/zeiado/output/stats.svg" height="180" alt="GitHub stats: stars, commits, pull requests, issues, repositories and total contributions"/>
  <img src="https://raw.githubusercontent.com/zeiado/zeiado/output/top-langs.svg" height="180" alt="Most used languages"/>
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/zeiado/zeiado/output/streak.svg" width="70%" alt="Contribution streak: total contributions, current streak and longest streak"/>
</div>

<sub>Generated from the GitHub API every 12 hours by <a href=".github/workflows/profile.yml">a workflow in this repo</a>, so the numbers are real and always load.</sub>

### 🐍 Contribution Snake

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zeiado/zeiado/output/github-contribution-grid-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/zeiado/zeiado/output/github-contribution-grid-snake.svg"/>
    <img src="https://raw.githubusercontent.com/zeiado/zeiado/output/github-contribution-grid-snake-dark.svg" alt="A snake eating my contribution graph"/>
  </picture>
</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## 🏆 Experience & Achievements

| | Role / Award | Organization |
|:--:|:---|:---|
| 🧠 | **AI Trainer & Evaluator** (2024 to now): RLHF data, coding tasks for agent benchmarks, memory-safety fuzzing tasks | Labelbox · AfterQuery · Alignerr |
| 🧑‍💻 | **Freelance Software Engineer** (2024 to now): built Ruvale, a 10-module ERP for a client, with role-based views, a RAG document assistant and automations | Independent |
| 💼 | **Full-Stack .NET Intern**: built ASP.NET Core apps with clean architecture and Agile practices | DEPI, Ministry of Communications |
| 🥇 | **Graduation Project, Grade A+**: EyeLink AI accessibility app | Al-Obour High Institute |
| 🔬 | **AI Trainee**: machine learning, computer vision, and Python for AI | Zewail City of Science & Technology |
| 👨‍🏫 | **Mentor**: coached students in competitive programming and algorithms | ICPC Obour Community |
| 🧒 | **Programming Instructor**: taught Scratch, HTML/CSS, and Python to kids | Children's Coding Program |
| 🏅 | **Competitive Programming Level 2** | Coach Academy |
| 📜 | **Modern JavaScript (ES6+)** · **PHP & MySQL Web Apps** | Mahara-Tech / ITI |

<img src="assets/divider.svg" width="100%" alt=""/>

<div align="center">

### 💬 Let's build something together

I'm open to collaborations, freelance work, and full-time roles in **AI engineering**, **backend**, or **full-stack** development.

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ziad-gamal-506b99222/)
[![Email Me](https://img.shields.io/badge/Drop_an_Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:zeyadgamal2003@gmail.com)

<br/>

> *"Accessible technology is not a feature, it's a right."*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=120&section=footer&animation=twinkling" width="100%"/>

</div>
