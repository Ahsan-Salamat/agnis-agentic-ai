# AGNIS AI — Agentic AI Engineering

**A Python-first agentic AI platform built from first principles.**

Developed by [Ahsan Salamat](https://github.com/Ahsan-Salamat) as a hands-on AI systems engineering project.

## Overview
AGNIS combines Gemini REST APIs with a custom bounded agent runtime, validated tool execution and retrieval-augmented generation (RAG). The goal is to understand the underlying mechanisms before adopting orchestration frameworks.

## Demonstrated capabilities
- Multi-turn conversational context and CLI commands
- Function calling, including multiple tool calls in one model response
- Pydantic argument validation and explicit tool registry
- Bounded agent execution loop
- Semantic search using 768-dimensional embeddings and cosine similarity
- Text-based RAG with source identifiers and missing-information handling
- Generation API token accounting and end-to-end latency tracking

## Architecture
```mermaid
flowchart TD
    CLI[CLI] --> Agent[Custom agent runtime]
    Agent --> Provider[Gemini REST provider]
    Agent --> Registry[Validated tool registry]
    Registry --> Tickets[Demo ticket lookup]
    Registry --> RAG[Knowledge retrieval]
    RAG --> Embeddings[Gemini embeddings]
    RAG --> Index[Local JSON vector index]
```

## Stack
Python 3.12, HTTPX, Pydantic, python-dotenv, Gemini REST APIs, local JSON vector index. PDF extraction using pypdf has been implemented locally but awaits verification.

## Evidence
See [engineering case study](docs/case-study.md) for observed integration results and [roadmap](docs/roadmap.md) for upcoming milestones.

## Status
This repository currently publishes project documentation, not the local application source code. AGNIS is a development prototype, not a production service. Ticket and support-policy data are fictional demonstration fixtures.

## Contact
Open to Agentic AI Engineering, AI Automation, LLM Application Development and Python Backend Engineering opportunities.
