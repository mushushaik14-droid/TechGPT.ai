# TechGPT.ai  : LLM Chat Application with Deep Research Capabilities.


## Table of contents

- [What is TechGPT.ai?](#what-is-TechGPT.ai)
- [Features](#features)
- [Supported AI models](#supported-ai-models)
- [Tech stack](#tech-stack)
- [Quick start](#quick-start)
- [Project structure](#project-structure)
- [Workflow orchestration](#workflow-orchestration)


---

## What is TechGPT.ai?

TechGPT.ai is an AI-powered learning and research platform designed for students, learners, job seekers, teachers, engineers, employees, and anyone who wants to grow in life and career.

It helps users learn about different technology and professional fields, such as:

- Programming and Coding
- Web Development
- Cloud Computing
- DevOps
- Artificial Intelligence and Machine Learning
- Cybersecurity
- Data Analysis and Data Science
- Software Development
- Research and Development
- Digital Marketing and Sales

Users can learn new skills, explore different topics, ask questions, get answers, perform deep research, solve coding problems, and improve their knowledge.

TechGPT.ai aims to provide an all-in-one platform where anyone can learn, explore, research, and grow their skills in one place.

---



### Features of TechGPT.ai

1. **Research Modes**
   - Deep Research: Performs multi-step research and analysis on complex topics.

2. **Privacy**
   - Stores user chat data locally in the browser using IndexedDB (Dexie).
   - Does not store chat history on the server.

3. **Multi-Model Support**
   - Supports multiple AI models, including GPT-4.1, GPT-4o Mini, Claude 3.5/3.7, Gemini 2 Flash, DeepSeek R1, Llama 4 Scout, and O4 Mini.
   - Allows users to switch between different AI models.

4. **Agentic Workflows**
   - Uses a custom workflow engine.
   - Follows four steps: Plan → Gather → Analyze → Report.
   - Uses shared context and typed events to manage workflows.

5. **Web & Tools Integration**
   - Supports web search.
   - Allows image uploads where supported.
   - Supports MCP (Model Context Protocol) integration.

6. **Authentication & Credits**
   - Provides optional user authentication using tools like Clerk.
   - Uses a credit-based system for premium AI model usage.
  

---

## Supported AI models

- **OpenAI** – GPT-4.1, GPT-4.1 Mini, GPT-4.1 Nano, GPT-4o Mini, O4 Mini  
- **Anthropic** – Claude 3.5 Sonnet, Claude 3.7 Sonnet  
- **Google** – Gemini 2 Flash  
- **Meta** – Llama 4 Scout  
- **DeepSeek** – DeepSeek R1  
- **Groq, Ollama** – via LangChain and app configuration  

Exact model list and features (web search, image upload, auth) are configured in the codebase and can be extended.

---

## Tech stack

- **Frontend:** Next.js 14, React 18, TypeScript, Tailwind CSS, Shadcn UI, Framer Motion, Tiptap, Zustand, Dexie (IndexedDB)
- **AI:** Vercel AI SDK, LangChain (OpenAI, Anthropic, Google, Groq, Ollama), OpenAI API
- **Monorepo:** Turborepo, Bun (or Yarn)
- **Quality:** ESLint, Prettier, Husky

---

## Quick start

**Prerequisites:** [Bun](https://bun.sh) (recommended) or Yarn.

```bash
# Clone the repository
git clone https://github.com/Kuchiki_github/llmchat.git
cd llmchat

# Install dependencies
bun install

# Start the dev server (web app)
bun dev
```

Open **http://localhost:3000** in your browser.

For the web app only (from repo root):

```bash
cd apps/web && bun run dev
```

Copy `apps/web/.env.example` to `apps/web/.env` and set API keys for the providers you want to use (OpenAI, Anthropic, etc.).

---

## Project structure

Monorepo layout (no desktop app in tree):

```
llmchat/
├── apps/
│   └── web/                    # Next.js web application
│       ├── app/                # Routes, pages, API (completion, feedback, mcp)
│       ├── public/
│       └── ...
│
└── packages/
    ├── ai/                     # AI models, workflow tasks, tools (MCP, web search, etc.)
    ├── actions/                # Shared actions & API handlers
    ├── common/                 # Shared hooks and utilities
    ├── orchestrator/           # Workflow engine, tasks, context, events
    ├── prisma/                 # Database schema and client (e.g. feedback)
    ├── shared/                 # Types, config (chat modes, privacy), logger, PostHog
    ├── ui/                     # Reusable UI components (Shadcn-based)
    ├── tailwind-config/        # Shared Tailwind config
    └── typescript-config/      # Shared TypeScript config
```

---

## Workflow orchestration


1. Planning
   - Break query into smaller subtasks
    |
    v
2. Information Gathering
   - Web Search
   - LLM Calls
   - Collect Information
    |
    v
3. Analysis
   - Synthesize Information
   - Extract Key Insights
    |
    v
4. Report Generation
   - Prepare Final Structured Report
    |
    v
Final Output to User
---



    