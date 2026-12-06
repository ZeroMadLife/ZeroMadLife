# Hi, I'm ChiHaYa

**Agent Harness & AI Application Engineer** · **MSc student in Computer Technology** · Fuzhou University, China

[![Sage](https://img.shields.io/badge/Sage-Agent%20Harness-111827?style=for-the-badge)](https://github.com/ZeroMadLife/sage-agent)
[![DeerFlow PR](https://img.shields.io/badge/DeerFlow-merged%20PR-2563EB?style=for-the-badge)](https://github.com/bytedance/deer-flow/pull/4758)
[![pico](https://img.shields.io/badge/pico-Coding%20Agent-0F766E?style=for-the-badge)](https://github.com/ZeroMadLife/pico-agent)
[![MIT License](https://img.shields.io/badge/license-MIT-16A34A?style=for-the-badge)](https://github.com/ZeroMadLife/sage-agent/blob/main/LICENSE)

> I build the layer that makes an Agent useful beyond a single model call: context, tools, permissions, recovery, evidence, and evaluation.

## About Me

- 2027 MSc student in Computer Technology at **Fuzhou University**.
- Building **[Sage](https://github.com/ZeroMadLife/sage-agent)**, a local-first Personal AI Learning Companion, and **[pico](https://github.com/ZeroMadLife/pico-agent)**, a local terminal coding agent.
- Interested in **Agent Harness**, tool governance, MCP/Skills, Agentic RAG, sandboxed execution, and evaluation.
- Also working on Java backend and AI applications with Spring Boot, Spring AI, MySQL, Redis, and microservices.
- Open to AI Agent, AI infrastructure, and Java backend opportunities.

## What I Work On

### Agent Runtime and Harness

- Immutable context and capability assembly
- Tool Calling, MCP, and Skill discovery
- Permission checks, approval gates, and sandbox execution
- Checkpoint/resume, task state, and durable evidence
- Evaluation across retrieval, execution, safety, and end-to-end success

### Retrieval and Knowledge Systems

- PostgreSQL hybrid retrieval with sparse/dense signals and RRF
- Parent-child chunking, citation grounding, and bounded recovery
- Versioned evaluation sets, hard negatives, and badcase attribution
- Latency, recall, faithfulness, and claim-coverage trade-offs

### Backend Engineering

- Java services, API contracts, and heterogeneous system integration
- Authentication/authorization, field transformation, and data flow
- Concurrency, caching, asynchronous jobs, and failure recovery
- Practical full-stack delivery with Vue and TypeScript when the product requires it

## Open Source

### DeerFlow

**[Merged PR #4758](https://github.com/bytedance/deer-flow/pull/4758)** — isolated background subagent executions from reused provider tool-call IDs.

The fix introduced a server-side execution UUID for ownership, while preserving the provider ID for messages, SSE, and frontend correlation. It also added regression coverage for duplicate IDs, cancellation, cleanup, and the internal/external ID boundary.

### Orca

**[Open PR #58158](https://github.com/stablyai/orca/pull/58158)** — improve mobile workspace file sharing: keep Share available when a file cannot be previewed, show preparation with cancel, and retry recoverable failures.

### Maintained Projects

- **[Sage](https://github.com/ZeroMadLife/sage-agent)** — Personal AI Learning Companion with a modular Harness, Agentic RAG, sandbox boundaries, and layered evaluation.
- **[pico](https://github.com/ZeroMadLife/pico-agent)** — lightweight local coding agent that runs in the terminal, works on the current repo with constrained tools, persists session state, and gates high-risk actions behind approval modes.
- **[Boss Watch](https://github.com/ZeroMadLife/boss-watch-agent)** — approval-gated BOSS job and conversation watch agent built on Pi Agent, with local facts, browser boundaries, and application tracking.
- **[dev-skills](https://github.com/ZeroMadLife/dev-skills)** — reusable project skills and conditional session-memory bootstrap for AI coding workflows.

## Featured Projects

| Project | Description | Stack |
| --- | --- | --- |
| [Sage](https://github.com/ZeroMadLife/sage-agent) | Personal AI learning and practice workbench connecting goals, knowledge, execution, and evidence in a recoverable Agent chain. | Python · FastAPI · LangGraph · PostgreSQL · Vue · MCP |
| [pico](https://github.com/ZeroMadLife/pico-agent) | Lightweight local coding agent for repo tasks: constrained tools, local session state, and approval-gated shell and file writes. | Python · CLI · Ollama · OpenAI-compatible · DeepSeek |
| [Boss Watch](https://github.com/ZeroMadLife/boss-watch-agent) | Approval-gated BOSS job and conversation watch agent with local evidence, controlled browser capture, and application tracking. | TypeScript · Pi Agent · Browser Controller · SQLite |
| [dev-skills](https://github.com/ZeroMadLife/dev-skills) | Project-level skills, rules, and memory bootstrap for reliable AI-assisted development. | Python · Markdown · Agent workflows |
| [Sage Knowledge](https://github.com/ZeroMadLife/Sage-knowledge) | Public knowledge and evidence materials supporting the Sage learning loop. | Markdown · Knowledge workflows |

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-42B883?style=for-the-badge&logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

## Current Direction

I am exploring how to turn Agent capabilities into reliable products rather than isolated demos: a bounded runtime, explicit permissions, recoverable state, evidence-backed knowledge, and evaluation gates that make system behavior explainable.

## Links

- **GitHub:** [ZeroMadLife](https://github.com/ZeroMadLife)
- **Sage:** [sagecompanion.top](https://sagecompanion.top)
- **Technical blog:** [blog.sagecompanion.top](https://blog.sagecompanion.top)

> Build carefully. Measure honestly. Keep the Agent recoverable.
