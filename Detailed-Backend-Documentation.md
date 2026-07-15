# Detailed Backend Documentation

[[Build Documentation]] and [[Design Documentation]] give a snapshot of the
backend. Separately, the `Documentation/` folder in the main repository
holds a deeper, actively-maintained documentation pass over the backend
(`Backend/api`, `Backend/workers`, `Backend/shared`) — how it's designed,
what each file does, and how to run/use it. This page explains what's in
that folder and links straight to each file.

**Start here:** [`Documentation/README.md`](https://github.com/amosproj/amos2026ss03-ailixir-intelligence/blob/main/Documentation/README.md)
is the master index — it links out to everything below plus the team's Git
workflow guide. Everything on this wiki page is a shorter version of that
same index, adapted for the wiki.

Four parts:

| Part | Answers |
|---|---|
| [Architecture](#architecture) | How is it designed? (diagrams) |
| [Code Components](#code-components) | What does this specific file/function do? |
| [Running the Project](#running-the-project) | How do I try it or run my own copy? |
| [API Integration Guide](#api-integration-guide) | What's the exact shape of this endpoint? |

---

## Architecture

`Documentation/architecture/` — the "why" and "how it flows" layer, with
Mermaid diagrams. Covers both AI pipelines, the API service, the
literature-ingestion job, and the GCP deployment topology.

| File | Covers |
|---|---|
| [README](https://github.com/amosproj/amos2026ss03-ailixir-intelligence/blob/main/Documentation/architecture/README.md) | System context diagram, tech stack, deployment topology at a glance |
| [01 — Extraction & Knowledge Graph Pipeline](https://github.com/amosproj/amos2026ss03-ailixir-intelligence/blob/main/Documentation/architecture/01_extraction_and_knowledge_graph_pipeline.md) | Upload → Gemini multimodal document analysis → Graphiti/Neo4j knowledge graph → Cypher export |
| [02 — Question Answering Pipeline](https://github.com/amosproj/amos2026ss03-ailixir-intelligence/blob/main/Documentation/architecture/02_question_answering_pipeline.md) | Chat/voice RAG: contextualize → retrieve (knowledge graph + research papers) → answer |
| [03 — API Service Architecture](https://github.com/amosproj/amos2026ss03-ailixir-intelligence/blob/main/Documentation/architecture/03_api_service_architecture.md) | FastAPI app structure, auth, the document upload lifecycle, middleware, error model, security boundaries |
| [04 — Literature Ingestion Pipeline](https://github.com/amosproj/amos2026ss03-ailixir-intelligence/blob/main/Documentation/architecture/04_literature_ingestion_pipeline.md) | The standalone scraper job that feeds the research-paper corpus chat reads from |
| [05 — Infrastructure & Deployment](https://github.com/amosproj/amos2026ss03-ailixir-intelligence/blob/main/Documentation/architecture/05_infrastructure_and_deployment.md) | Cloud Run topology, IAM, data stores, Pub/Sub, Terraform layout |

This is where the pipeline actually described in this wiki's [[Design
Documentation]] is current — e.g. the extraction pipeline moved from Google
Document AI OCR to Gemini multimodal analysis + a fixed medical entity/edge
schema since that page was last updated.

## Code Components

`Documentation/code-components/` — a per-file reference catalog of
`Backend/api`, `Backend/workers`, and `Backend/shared`: purpose, key
exports, and non-obvious notes for every module. Use this once you already
know which pipeline you're in (from Architecture above) and need the exact
function.

| File | Covers |
|---|---|
| [README](https://github.com/amosproj/amos2026ss03-ailixir-intelligence/blob/main/Documentation/code-components/README.md) | Index + directory map |
| [01 — Shared](https://github.com/amosproj/amos2026ss03-ailixir-intelligence/blob/main/Documentation/code-components/01_shared.md) | `shared/` — Firestore models, repositories, GCS/Pub-Sub/Firestore infra clients |
| [02 — API Core](https://github.com/amosproj/amos2026ss03-ailixir-intelligence/blob/main/Documentation/code-components/02_api_core.md) | `api/main.py`, `auth.py`, `errors.py`, `middleware.py`, `chat.py`, `voice.py` |
| [03 — API Chat Pipeline](https://github.com/amosproj/amos2026ss03-ailixir-intelligence/blob/main/Documentation/code-components/03_api_chat_pipeline.md) | `api/chat_pipeline/` — all 9 modules behind contextualize → retrieve → answer |
| [04 — Workers Core](https://github.com/amosproj/amos2026ss03-ailixir-intelligence/blob/main/Documentation/code-components/04_workers_core.md) | `workers/main.py` + `workers/connections/` (Gemini, Neo4j, GCS clients) |
| [05 — Workers Pipeline](https://github.com/amosproj/amos2026ss03-ailixir-intelligence/blob/main/Documentation/code-components/05_workers_pipeline.md) | `workers/pipeline/` — orchestrator, LLM extraction, graph building, Cypher export, deprecated OCR path |

## Running the Project

`Documentation/running-the-project/` — task-oriented, not reference. Splits
into the two audiences an open-source project actually has: people who just
want to try the already-deployed system, and people who want to run their
own copy.

| File | Covers |
|---|---|
| [README](https://github.com/amosproj/amos2026ss03-ailixir-intelligence/blob/main/Documentation/running-the-project/README.md) | Which of the two paths below you want, and what the project's compute topology actually is |
| [01 — Using the Deployed System](https://github.com/amosproj/amos2026ss03-ailixir-intelligence/blob/main/Documentation/running-the-project/01_using_the_deployed_system.md) | Zero-setup path: curl walkthrough against the already-deployed backend — sign up, upload+extract a document, chat against it |
| [02 — Running Locally](https://github.com/amosproj/amos2026ss03-ailixir-intelligence/blob/main/Documentation/running-the-project/02_running_locally.md) | Full local dev setup: prerequisites, credentials, environment variables per service, running `api`+`workers` with `uvicorn`, Docker, local smoke tests |

This supersedes the "Backend Build Documentation" section of [[Build
Documentation]] for anything beyond a one-line reminder — in particular the
environment-variable tables here are sourced directly from the current
code rather than `Backend/.env.example`, which is itself out of date.

## API Integration Guide

`Documentation/api-integration-guides/` — the full field-by-field endpoint
reference: exact request/response shapes, every error code, the document
status state machine, and the polling pattern for extraction progress.

| File | Covers |
|---|---|
| [Document API FE Integration Guide](https://github.com/amosproj/amos2026ss03-ailixir-intelligence/blob/main/Documentation/api-integration-guides/Document_API_FE_Integration_guide.md) | Every endpoint — auth, documents, **chat**, **voice** |

This is also linked from [[Accessing & Visualising the Knowledge Graph]]
(the `graph_query`/`entities_query` fields it points at are documented
here).

---

## How this relates to the rest of the wiki

- [[User Documentation]] — what the *app* does, for someone who isn't
  reading code at all.
- [[Build Documentation]] / [[Design Documentation]] — this wiki's own
  architecture/setup write-up, useful as a faster-to-skim summary; treat
  the `Documentation/` folder above as the source of truth when the two
  disagree, since it's checked against the current code more recently.
- [[Accessing & Visualising the Knowledge Graph]] — a focused how-to that
  the Architecture and API Integration Guide docs above both link into.
