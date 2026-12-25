<p align="center"><img src="docs/banner.svg" width="100%" alt="MindStream AI: from a project idea to a connected plan"></p>

# MindStream AI: project architect

[![tests](https://github.com/mmd607/MindStream-AI/actions/workflows/tests.yml/badge.svg)](https://github.com/mmd607/MindStream-AI/actions/workflows/tests.yml)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-111111?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)

[What it does](#what-it-does) · [Status](#status-what-is-real-and-what-is-not) · [Architecture](#architecture) · [Run it](#run-it) · [Roadmap](#roadmap)

A workspace that turns a project idea into a connected plan: requirements, features, architecture, database, APIs, tasks,
roles and risks. The parts are stored as linked records and not as one block of text, so a task can be traced back to the
requirement it comes from.

![Workspace](docs/screenshots/dashboard.png)

| Project overview | Requirements |
|---|---|
| ![Overview](docs/screenshots/overview.png) | ![Requirements](docs/screenshots/requirements.png) |
| **Architecture** | **Database** |
| ![Architecture](docs/screenshots/architecture.png) | ![Database](docs/screenshots/database.png) |

*Screenshots show the six demo projects that are created on the first start. The people and scores in them are sample data.*

## What it does

| Area | In the app |
|---|---|
| Planning | requirements, features, architecture, entities with keys, API endpoints, tasks with acceptance criteria |
| Links | requirement → feature → component → API → task, shown on a traceability view |
| Checks | every plan must match a typed schema; missing roles, unknown dependencies and dependency cycles are rejected |
| Delivery | people, status changes, milestones, risk matrix, activity log, reports, comparison of projects |
| Output | generated documentation and exports |

## Status: what is real and what is not

- **By default no language model is used.** The built-in planner is deterministic: it has detailed templates for
  university and food-delivery projects and a general template for everything else.
- An adapter for an OpenAI-compatible API exists (`AI_PROVIDER=real`, `LLM_API_KEY`, `LLM_MODEL`). It has no automated
  test, and the quality of its plans has not been evaluated.
- There is no login. Run it on your own computer or a trusted network only.
- 12 backend tests cover validation, cycle detection, project storage, generation and exports. The frontend is type-checked
  and built in CI, but has no tests of its own.

## Architecture

```mermaid
flowchart LR
    U[Browser] --> F[Next.js frontend]
    F --> A[FastAPI]
    A --> S[Project and planning services]
    S --> P{Provider}
    P -->|default| M[Deterministic templates]
    P -->|optional| L[OpenAI-compatible API]
    M --> V[Schema and dependency checks]
    L --> V
    V --> D[(SQLite or PostgreSQL)]
```

| Folder | Contents |
|---|---|
| `backend/app/ai` | provider interface, templates, API adapter, plan schema |
| `backend/app/planners` | orchestration, validation, documentation |
| `backend/app/services` | storage, planning runs, demo data |
| `frontend/app` | one page per section of a project |
| `docs` | [API](docs/API.md), [architecture](docs/ARCHITECTURE.md), [database](docs/DATABASE.md), [security](docs/SECURITY.md), [testing](docs/TESTING.md) |
| `specification` | the requirements the project was built from |

## Run it

```bash
git clone https://github.com/mmd607/MindStream-AI.git
cd MindStream-AI/backend
pip install -r requirements.txt
uvicorn app.main:app --port 8000        # SQLite file and demo projects are created on the first start
```

In a second terminal:

```bash
cd MindStream-AI/frontend
npm install
npm run dev                             # http://localhost:3000
```

Tests, from the repository root: `pytest backend/tests -q`. A `docker-compose.yml` with PostgreSQL is included; its
default password is for local use only.

## Roadmap

Editable plans, streaming progress, login and project ownership, import from GitHub. Details are in [docs/ROADMAP.md](docs/ROADMAP.md).
