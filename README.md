# Ali Dlaimi

**AI services and full-stack software · Python and C#/.NET · Tests, security, CI/CD**

Zurich, Switzerland · Open to AI engineering and software roles in Zurich

I build AI applications and full-stack software from requirements to production – with tests on every level, security enforced in code and automated delivery. Every project below is public, measured and tested: each README states what was measured and how.

## Projects

| Project | What it shows | Result |
|---|---|---|
| [**On-premises AI application**](https://github.com/alidlaimi/rag-assistent) | Self-hosted open-weight model, permissions in the database query, MCP server, Kubernetes with Argo CD, red team along the OWASP Top 10 for LLM | 58 of 59 attacks on the code held · 0 connections to the internet · 262 tests + 18 E2E on every push |
| [**DICOM metadata**](https://github.com/alidlaimi/dicom-metadaten) | Full-stack C#/.NET: ASP.NET Core, Entity Framework Core, SQL Server, React with TypeScript, pseudonymisation, traceability modelled on IEC 62304 | 15 of 15 requirements with evidence · 153 tests · CI fails when evidence is missing |
| [**Creative automation agent**](https://github.com/alidlaimi/creative-automation-agent) | Agent on the official Galaxus MCP interface, versioned skills, structured output, quality gate before approval | 0 factual errors in 48 variants · 16 of 16 negative tests stopped · about 3 Rappen per variant |
| [**RAG assistant**](https://github.com/alidlaimi/rag-assistent) | Hybrid search in PostgreSQL/pgvector, agent with tool calling, every citation checked, personal data removed before the model call | 30 of 30 test cases · 0 hallucinations · about 2 US cents per answer |
| [**Migration check**](https://github.com/alidlaimi/migrations-check) | Compares an ERP database before and after an upgrade in the same business view; the exit code blocks go-live | 9 of 9 seeded migration errors found · no false alarm · 20 tests in CI |

## Currently building

A **multi-agent assistant with LangGraph**: a router hands requests to tool-calling agents behind an MCP server, every write action needs confirmation and runs exactly once, and an evaluation suite with LLM-as-judge compares a closed and an open-weight model on quality, latency and cost. An async FastAPI service talks to an ASP.NET Core service through a versioned API contract, traced with OpenTelemetry.

## How I work

- **Agentic coding with Claude Code.** I set the goal, architecture, rules and acceptance criteria; the agent implements; I secure quality through tests, evals, CI and review – and I can explain every component.
- **Security in code, not in the prompt.** A language model can be talked round; a SQL condition cannot.
- **Measure, don't claim.** Test sets, negative tests and cost per answer instead of adjectives.
- **Decisions on record.** Architecture decision records (ADR) in every larger project.

## Stack

**AI:** Claude API, open-weight models via Ollama, MCP, tool calling, RAG, evaluation, OWASP Top 10 for LLM
**Backend:** Python (FastAPI, pytest) · C#/.NET (ASP.NET Core, Entity Framework Core, xUnit)
**Frontend:** React with TypeScript
**Data:** PostgreSQL with pgvector, SQL Server
**Operations:** Docker, Kubernetes, Argo CD, GitHub Actions, Linux, Bash

