<div align="center">

# 🧠⚙️ Agent Harness & LLMOps Handbook

### *The no-fluff playbook for shipping production-grade AI agents.*

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Made With](https://img.shields.io/badge/Made%20with-Markdown-1f425f.svg)](https://commonmark.org)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![Maintenance](https://img.shields.io/badge/Maintained-yes-00b4d8.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/NishantDas0079/Agent-Harness-and-LLMOps)]()

> *Two buzzwords. One truth: the future of AI is agents in production. Learn the engineering.*

</div>

---

Link for LOOP LIBRARY :- https://signals.forwardfuture.com/loop-library/

Link for PROMPT LIBRARY :- https://prompts.chat/

## 📌 Why This Repo Exists

If you've felt like the AI world moves at lightspeed — you're not wrong. Every week brings a new framework, a new acronym, a new "paradigm shift." This repo cuts through the noise and gives you a **clean, opinionated, beginner-friendly map** of the two ideas that actually matter for engineers building real AI systems today:

1. **LLMOps** — the discipline of running LLMs in production.
2. **Agent Harness Loop Engineering** — the craft of building the *scaffolding* that turns an LLM from a chatbot into an autonomous problem-solver.

Whether you're a student, a backend engineer pivoting into AI, or a founder shipping your first AI feature — this is your starting point.

---

## 🗂️ Table of Contents

- [🔭 What You'll Learn](#-what-youll-learn)
- [🧠 Part 1: LLMOps](#-part-1-llmops)
  - [What is LLMOps?](#what-is-llmops)
  - [The LLMOps Lifecycle](#the-llmops-lifecycle)
  - [Core Pillars](#core-pillars)
  - [Tooling Landscape](#tooling-landscape)
- [⚙️ Part 2: Agent Harness Loop Engineering](#️-part-2-agent-harness-loop-engineering)
  - [What is an Agent Harness?](#what-is-an-agent-harness)
  - [The Core Loop](#the-core-loop)
  - [Loop Patterns](#loop-patterns)
  - [Minimal Agent in 30 Lines](#minimal-agent-in-30-lines)
- [🔗 How They Connect](#-how-they-connect)
- [🗺️ Learning Roadmap](#️-learning-roadmap)
- [🛠️ Hands-on Starter Project](#️-hands-on-starter-project)
- [📚 Resources](#-resources)
- [🤝 Contributing](#-contributing)
- [⭐ Star History](#-star-history)
- [📄 License](#-license)

---

## 🔭 What You'll Learn

By the end of this handbook, you'll be able to:

- ✅ Explain **what LLMOps is** and how it differs from MLOps.
- ✅ Identify the **stages of the LLM application lifecycle** and the problems at each.
- ✅ Understand what an **agent harness** is and why it's the "operating system" of an AI agent.
- ✅ Recognize the **core loop patterns** (ReAct, Reflexion, Plan-and-Execute, etc.).
- ✅ Pick the **right tools** for observability, evaluation, vector storage, and orchestration.
- ✅ Build your **first agent** and put **guardrails** around it.
- ✅ Know **where to go next** — papers, courses, communities, projects.

---

# 🧠 Part 1: LLMOps

## What is LLMOps?

**LLMOps (Large Language Model Operations)** is the end-to-end practice of **building, deploying, monitoring, and improving** LLM-powered applications reliably and at scale.

Think of it as **MLOps + the unique weirdness of LLMs** — prompts instead of just models, evals instead of just accuracy, costs measured in *tokens* instead of GPU-hours, and outputs that are *non-deterministic text* instead of classification labels.

```text
┌──────────────────────────────────────────────────────────┐
│                    LLMOps  =  MLOps  +  LLM Magic        │
├──────────────────────────────────────────────────────────┤
│  MLOps you already know:                                │
│    • Model versioning      • CI/CD                       │
│    • Data pipelines        • Monitoring                  │
│                                                          │
│  LLM-specific additions:                                 │
│    • Prompt management     • Token cost tracking         │
│    • Eval pipelines        • Hallucination detection     │
│    • RAG indexing          • Human-in-the-loop feedback  │
│    • Guardrails / safety   • Multi-model routing         │
└──────────────────────────────────────────────────────────┘
```

## The LLMOps Lifecycle

Every production LLM app moves through five stages. Master these and you master LLMOps.

```mermaid
flowchart LR
    A[🎯 Design<br/>Use case & UX] --> B[🛠️ Develop<br/>Prompt, RAG, Tools]
    B --> C[🚀 Deploy<br/>API, caching, scaling]
    C --> D[📊 Monitor<br/>Logs, evals, cost]
    D --> E[🔄 Improve<br/>Feedback & fine-tune]
    E --> B
    style A fill:#1e3a8a,stroke:#60a5fa,color:#fff
    style B fill:#065f46,stroke:#34d399,color:#fff
    style C fill:#7c2d12,stroke:#fb923c,color:#fff
    style D fill:#581c87,stroke:#c084fc,color:#fff
    style E fill:#9f1239,stroke:#fb7185,color:#fff
```

| Stage | Key Questions | Common Pitfalls |
|---|---|---|
| **Design** | What problem? Who's the user? What's the success metric? | Building a "GPT wrapper" with no real value prop. |
| **Develop** | Which model? Prompt or fine-tune? RAG or no RAG? | Over-engineering with agents when a single prompt works. |
| **Deploy** | Latency targets? Caching? Streaming? | Ignoring token costs until the bill arrives. |
| **Monitor** | What are you logging? How do you eval quality? | Blindly trusting user thumbs-up. |
| **Improve** | Where are the failure modes? What's the data flywheel? | Never closing the loop back to the data. |

## Core Pillars

LLMOps rests on **six pillars**. Get good at all six, and you're operating at a senior level.

| # | Pillar | What It Means | Tools You Should Know |
|---|---|---|---|
| 1️⃣ | **Prompt Management** | Version, test, and deploy prompts like code. | PromptLayer, LangSmith, Helicone, Langfuse, Promptfoo |
| 2️⃣ | **Evaluation (Evals)** | Automated + human scoring of LLM outputs. | Ragas, DeepEval, Braintrust, Patronus, custom LLM-as-judge |
| 3️⃣ | **Observability** | Trace every step, every token, every tool call. | LangSmith, Langfuse, Arize Phoenix, Honeycomb, OpenTelemetry |
| 4️⃣ | **RAG Pipelines** | Chunking, embedding, retrieval, reranking. | LlamaIndex, LangChain, Pinecone, Weaviate, Qdrant, pgvector |
| 5️⃣ | **Cost & Latency Control** | Caching, batching, model routing, streaming. | LiteLLM, OpenRouter, Cloudflare Workers AI, vLLM, TGI |
| 6️⃣ | **Safety & Guardrails** | PII redaction, jailbreak resistance, schema enforcement. | NeMo Guardrails, Guardrails AI, Rebuff, Lakera, OpenAI Moderation |

## Tooling Landscape

```mermaid
mindmap
  root((LLMOps<br/>Stack))
    Observability
      LangSmith
      Langfuse
      Arize Phoenix
      Helicone
    Evaluation
      Ragas
      DeepEval
      Braintrust
      Patronus
    Vector DB
      Pinecone
      Weaviate
      Qdrant
      Chroma
      pgvector
    Orchestration
      LangChain
      LlamaIndex
      Haystack
      DSPy
    Safety
      NeMo Guardrails
      Guardrails AI
      Lakera
    Cost
      LiteLLM
      OpenRouter
      vLLM
```

> 💡 **Pro tip:** Don't adopt everything. Pick one observability tool, one eval framework, one vector DB. Stack complexity kills more AI projects than missing features.

---

# ⚙️ Part 2: Agent Harness Loop Engineering

## What is an Agent Harness?

Here's the dirty secret: **an LLM is just a function that maps text → text.** It can't browse the web, can't run code, can't remember yesterday, can't decide what to do next.

The **agent harness** is the *scaffolding code* you wrap around the LLM that turns it into an **agent** — a system that can **perceive, reason, act, and iterate**.

```text
╔══════════════════════════════════════════════════════════╗
║                   The Agent Anatomy                      ║
╠══════════════════════════════════════════════════════════╣
║                                                          ║
║   ┌────────────┐      ┌────────────┐                     ║
║   │   Memory   │◀────▶│  Reasoning │                     ║
║   │  (short +  │      │   (LLM)    │                     ║
║   │   long)    │      │            │                     ║
║   └────────────┘      └─────┬──────┘                     ║
║                             │                            ║
║                             ▼                            ║
║                      ┌────────────┐                      ║
║                      │   Tools    │                      ║
║                      │  (APIs,    │                      ║
║                      │   code,    │                      ║
║                      │   search)  │                      ║
║                      └────────────┘                      ║
║                                                          ║
║              >>> the LOOP is the agent <<<               ║
╚══════════════════════════════════════════════════════════╝
```

> 🧠 **Mental model:** The LLM is the *brain*. The harness is the *body, hands, eyes, and short-term memory*. Without the harness, the brain sits in a jar doing nothing useful.

## The Core Loop

Every agent — from a tiny ReAct bot to a multi-agent research swarm — runs on some flavor of this loop:

```mermaid
flowchart TD
    Start([🎯 Goal / Task]) --> P[👁️ Perceive<br/>Read input, context, memory]
    P --> T[🧠 Think<br/>LLM reasons about next step]
    T --> D{Done or<br/>need tool?}
    D -- No --> A[🛠️ Act<br/>Call a tool / API / function]
    A --> O[👀 Observe<br/>Get tool result]
    O --> M[💾 Update Memory]
    M --> T
    D -- Yes --> R[📤 Respond / Finalize]
    R --> Stop([✅ Done])
    style P fill:#1e3a8a,stroke:#60a5fa,color:#fff
    style T fill:#581c87,stroke:#c084fc,color:#fff
    style A fill:#7c2d12,stroke:#fb923c,color:#fff
    style O fill:#065f46,stroke:#34d399,color:#fff
    style M fill:#9f1239,stroke:#fb7185,color:#fff
    style R fill:#0f766e,stroke:#5eead4,color:#fff
```

> ⚠️ **Key insight:** *Engineering* the loop means deciding **when to stop**, **how to handle errors**, **what to remember**, **which tool to call**, and **how to recover when things break**. This is where 90% of the real work lives.

## Loop Patterns

You don't invent the loop — you pick a pattern. Here are the four you'll see everywhere.

| Pattern | Idea | When to Use | Famous Paper |
|---|---|---|---|
| **ReAct** | Reason → Act → Observe, repeat. | Tool-heavy tasks with clear steps. | Yao et al., 2022 |
| **Reflexion** | ReAct + self-critique after each attempt. | Tasks where first-tries fail (code, math). | Shinn et al., 2023 |
| **Plan-and-Execute** | Plan all steps first, then execute. | Multi-step, long-horizon workflows. | Wei et al., 2022 (CoT) |
| **Multi-Agent** | Specialized agents hand off to each other. | Complex domains (research, SWE, ops). | AutoGen, CrewAI, LangGraph |

```mermaid
flowchart LR
    subgraph ReAct
        R1[Thought] --> R2[Action]
        R2 --> R3[Observation]
        R3 --> R1
    end
    subgraph Reflexion
        X1[Try] --> X2[Reflect]
        X2 --> X3[Retry]
        X3 --> X1
    end
    subgraph PlanExec
        Y1[Plan All] --> Y2[Execute Step 1]
        Y2 --> Y3[Execute Step N]
        Y3 --> Y4{Goal Met?}
        Y4 -- No --> Y2
    end
    style R1 fill:#1e3a8a,stroke:#60a5fa,color:#fff
    style R2 fill:#1e3a8a,stroke:#60a5fa,color:#fff
    style R3 fill:#1e3a8a,stroke:#60a5fa,color:#fff
    style X1 fill:#581c87,stroke:#c084fc,color:#fff
    style X2 fill:#581c87,stroke:#c084fc,color:#fff
    style X3 fill:#581c87,stroke:#c084fc,color:#fff
    style Y1 fill:#065f46,stroke:#34d399,color:#fff
    style Y2 fill:#065f46,stroke:#34d399,color:#fff
    style Y3 fill:#065f46,stroke:#34d399,color:#fff
    style Y4 fill:#065f46,stroke:#34d399,color:#fff
```

## Minimal Agent in 30 Lines

A working ReAct-style agent harness in pure Python. No frameworks. Read it. *Understand every line.*

```python
import json, subprocess
from openai import OpenAI

client = OpenAI()
TOOLS = {
    "run_python": lambda code: subprocess.run(
        ["python", "-c", code], capture_output=True, text=True
    ).stdout,
    "no_op":      lambda _: None,
}

SYSTEM = """You are an agent. Decide one action per turn.
Respond ONLY in JSON: {"thought": "...", "action": "tool_name", "args": "..."} or {"final": "answer"}."""

def loop(task: str, max_steps: int = 8):
    history = [{"role": "system", "content": SYSTEM},
               {"role": "user",   "content": task}]
    for step in range(max_steps):
        msg = client.chat.completions.create(
            model="gpt-4o-mini", messages=history, temperature=0
        ).choices[0].message.content
        parsed = json.loads(msg)
        if "final" in parsed:
            return parsed["final"]
        history.append({"role": "assistant", "content": msg})
        obs = TOOLS.get(parsed["action"], lambda _: "Unknown tool")(parsed["args"])
        history.append({"role": "user", "content": f"Observation: {obs}"})
    return "Max steps reached."

print(loop("What is 17 * 23?"))
```

> 🔥 **The harness *is* the engineering.** Swap the model, add memory, add retries, add streaming, add cost limits — it's all just scaffolding on this loop.

### What you'll engineer in real life

- ⏱️ **Step limits & timeouts** — agents love to loop forever.
- 💰 **Token budgets** — per-task spend caps.
- 🔁 **Retry & backoff** — tools fail; your agent must handle it.
- 🧹 **Output validation** — JSON schema, regex, second-LLM checks.
- 🧭 **Tool selection** — don't give the LLM 50 tools; give it 5 well-named ones.
- 🗃️ **Memory** — short-term (context window) + long-term (vector DB / DB).
- 🔍 **Trace everything** — LangSmith / Langfuse from day one.

---

# 🔗 How They Connect

You can't ship an agent without LLMOps, and you can't do serious LLMOps today without understanding agents. They're two sides of the same coin.

```mermaid
flowchart LR
    subgraph Agent["⚙️ Agent Harness"]
        L[Loop] --> T[Tools]
        L --> M[Memory]
    end
    subgraph Ops["🧠 LLMOps"]
        E[Evals] --> O[Observability]
        O --> C[Cost Control]
        O --> S[Safety]
    end
    Agent <--> Ops
    style L fill:#581c87,stroke:#c084fc,color:#fff
    style T fill:#581c87,stroke:#c084fc,color:#fff
    style M fill:#581c87,stroke:#c084fc,color:#fff
    style E fill:#065f46,stroke:#34d399,color:#fff
    style O fill:#065f46,stroke:#34d399,color:#fff
    style C fill:#065f46,stroke:#34d399,color:#fff
    style S fill:#065f46,stroke:#34d399,color:#fff
```

> 💎 **Bottom line:** *Agent harness engineering* is the *what you build*. *LLMOps* is the *how you run it reliably.*

---

# 🗺️ Learning Roadmap

A 12-week path from "what's an LLM?" to "shipping my first agent."

## Phase 1 — Foundations (Weeks 1–3)

- [ ] Understand transformer basics & tokenization.
- [ ] Use the OpenAI / Anthropic APIs directly — no frameworks yet.
- [ ] Learn prompt engineering fundamentals (CoT, few-shot, system prompts).
- [ ] Build a tiny CLI chatbot.

**Resources:** Andrej Karpathy's "Let's build GPT", 3Blue1Brown DL series, OpenAI Cookbook.

## Phase 2 — LLMOps Essentials (Weeks 4–6)

- [ ] Add **tracing** with Langfuse or LangSmith to your chatbot.
- [ ] Build a **RAG pipeline** with LlamaIndex or LangChain + a vector DB.
- [ ] Write **evals** with Promptfoo or DeepEval.
- [ ] Learn about **cost optimization**: caching, smaller models, routing.

**Resources:** LangChain docs, Ragas tutorials, Full Stack Deep Learning (FSDL) LLM Ops lectures.

## Phase 3 — Agent Harness Engineering (Weeks 7–9)

- [ ] Read the **ReAct paper** and implement it from scratch (see code above).
- [ ] Add **memory**: short-term (window) + long-term (vector store).
- [ ] Add **tool selection** with function calling.
- [ ] Add **guardrails**: input filters, output validators, PII redaction.
- [ ] Use **LangGraph** or **CrewAI** to build a multi-step agent.

**Resources:** ReAct paper, LangGraph docs, Anthropic's "Building Effective Agents" essay.

## Phase 4 — Production (Weeks 10–12)

- [ ] Containerize your agent (Docker).
- [ ] Deploy on **Fly.io / Railway / Cloud Run / AWS**.
- [ ] Wire up **observability dashboards** (latency, cost, failure rate).
- [ ] Set up a **human-in-the-loop** feedback pipeline.
- [ ] Write **incident runbooks** — what happens when it hallucinates?

**Resources:** Eugene Yan's blog, "Designing Machine Learning Systems" (Huyen), The Pragmatic Engineer newsletters.

---

# 🛠️ Hands-on Starter Project

Fork this repo and try this weekend project:

```text
build-agent-from-scratch/
├── agent/
│   ├── loop.py          # The ReAct loop (see code above)
│   ├── tools.py         # Your tool definitions
│   ├── memory.py        # Conversation + long-term memory
│   └── prompts.py       # Versioned system prompts
├── ops/
│   ├── tracing.py      # Langfuse / LangSmith setup
│   ├── evals.py         # Promptfoo / DeepEval test cases
│   └── guardrails.py    # Input/output filters
├── tests/
│   └── test_agent.py    # End-to-end agent tests
├── main.py              # CLI entry point
├── Dockerfile
└── README.md
```

> 🎯 **Goal:** A CLI agent that can answer questions about a folder of your documents, with full tracing, evals, and a cost dashboard.

---

# 📚 Resources

### 📄 Must-Read Papers

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762) — the transformer paper
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11381)
- [Chain-of-Thought Prompting](https://arxiv.org/abs/2201.11903)
- [RAG: Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401)

### 📘 Books & Long-Reads

- *Designing Machine Learning Systems* — Chip Huyen
- *AI Engineering* — Chip Huyen
- [Anthropic: Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
- [OpenAI: A Practical Guide to Building Agents](https://platform.openai.com/docs/guides/agents)
- Eugene Yan's blog — [eugeneyan.com](https://eugeneyan.com)

### 🎓 Courses

- [DeepLearning.AI — AI Agents in LangGraph](https://www.deeplearning.ai/short-courses/)
- [Full Stack Deep Learning](https://fullstackdeeplearning.com/)
- [Andrej Karpathy's YouTube](https://youtube.com/@AndrejKarpathy)
- [Maxime Labonne's LLM Course](https://github.com/mlabonne/llm-course)

### 🧰 Awesome Lists

- [awesome-LLMOps](https://github.com/MLOpsCommunity/awesome-MLOps)
- [awesome-llm-agents](https://github.com/kaushikb11/awesome-llm-agents)
- [awesome-langchain](https://github.com/kyrolabs/awesome-langchain)

---

# 🤝 Contributing

This repo is **community-driven**. Got a tool, paper, or pattern we missed? PRs welcome.

1. Fork it.
2. Create your branch: `git checkout -b feat/add-awesome-thing`
3. Commit: `git commit -m "Add awesome thing"`
4. Push: `git push origin feat/add-awesome-thing`
5. Open a Pull Request.

Please keep it beginner-friendly. No gatekeeping. No jargon walls. If a beginner can't follow it, rewrite it.

---

# ⭐ Star History

If this handbook saved you time, drop a ⭐ — it helps others find it.

<div align="center">

[![Star History Chart](https://api.star-history.com/svg?repos=your-username/agent-llmops-handbook&type=Date)](https://star-history.com/#your-username/agent-llmops-handbook)

</div>

---

# 📄 License

Released under the [MIT License](LICENSE). Use it, remix it, ship it. Just keep the attribution.

---

<div align="center">

### 🚀 *Now stop reading and go build something.*

*Maintained with 🧠 + ⚙️ by the community.*

</div>
