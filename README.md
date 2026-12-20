# XanderBot

XanderBot is a multi-agent restaurant support assistant built as an academic project. It provides a conversational interface for restaurant menu and price questions, promotional offers, and order complaints. A supervisor delegates requests to specialised agents, which use restaurant tools to retrieve demo data or record complaints.

## Features

- **Menu assistance** — retrieves the demo menu and prices in Pakistani rupees.
- **Offer assistance** — provides the configured promotional offer.
- **Complaint handling** — collects a name, phone number, order ID and complaint, checks the order ID and records valid complaints in SQLite with a pending status.
- **Conversation history** — persists messages by session ID in SQLite and loads earlier context for subsequent turns.
- **Chat interface** — supports new conversations, sidebar search, renaming and removal of browser shortcuts, restoring a session by ID, light and dark themes, and copying responses and code blocks.
- **Markdown rendering** — displays formatted assistant responses, including tables and highlighted code.
- **Optional knowledge indexing** — a separate ChromaDB pipeline indexes restaurant text using OpenRouter embeddings. Retrieval is implemented, but it is not connected to the current supervisor or worker tools.

Menu items, prices, offers and valid order IDs are demo values defined in `backend/modules/ai_agent/tools.py`. The app does not connect to a live restaurant ordering system.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Backend | Python 3.11+, FastAPI, Pydantic, Uvicorn |
| Agent orchestration | LangGraph, LangGraph Supervisor, LangChain Core, LangChain OpenAI |
| Model access | Groq by default; an Ollama model configuration is also defined |
| Persistence | SQLite for messages and complaints |
| Optional retrieval | ChromaDB, OpenRouter embeddings |
| Frontend | Next.js, React, TypeScript, Tailwind CSS, Lucide React |
| Response formatting | React Markdown, remark-gfm, rehype-highlight |
| Dependency management | uv with `uv.lock`, npm with `package-lock.json` |

## Technical documentation

See [the implementation guide](docs/project_documentation.md) for the agent workflow, API contract and storage details.

## Architecture

```text
Browser → Next.js chat UI → Next.js API routes → FastAPI
                                                  ↓
                                            Chat service
                                                  ↓
                                         LangGraph supervisor
                                          /       |       \
                                      Menu   Complaint   Offer
                                        \        |        /
                                         Restaurant tools
                                                  ↓
                                         SQLite where needed
```

The Next.js routes forward chat and history requests to FastAPI. The chat service loads the session history, invokes the supervisor graph, saves the resulting messages and returns an answer. The supervisor can also respond directly to greetings. The workers use tools for menu lookup, order validation, complaint storage and offers. The default model provider is Groq.

The backend exposes `POST /ai/chat` and `GET /ai/history?session_id=...`. The frontend calls corresponding `/api/ai/chat` and `/api/ai/history` routes. Responses are returned as complete answers, with a pending indicator while the request runs.

## Project structure

```text
XanderBot/
├── README.md
├── .gitignore                       # Repository-wide exclusions
├── docs/project_documentation.md    # Detailed implementation guide
├── backend/
│   ├── .env.example                 # Backend configuration template
│   ├── .python-version              # Python version for uv
│   ├── .gitignore                   # Backend exclusions
│   ├── main.py                      # FastAPI application and startup
│   ├── pyproject.toml               # Python dependencies
│   ├── requirements.txt             # Export of locked Python dependencies
│   ├── uv.lock                      # Locked Python dependencies
│   ├── core/
│   │   ├── settings.py              # Configuration and data paths
│   │   ├── database/
│   │   │   ├── sqlite.py            # Message and complaint persistence
│   │   │   └── chroma-db.py         # Standalone ChromaDB helper
│   │   └── services/openrouter.py   # Embedding client
│   ├── middlewares/authenticate.py  # API key middleware
│   ├── modules/
│   │   ├── ai_agent/
│   │   │   ├── graph.py            # Model setup and single-agent graph
│   │   │   ├── supervisor.py       # Supervisor and specialised workers
│   │   │   ├── tools.py            # Demo restaurant actions
│   │   │   ├── service.py          # Chat and history orchestration
│   │   │   ├── router.py           # Chat and history endpoints
│   │   │   └── schema.py           # Request validation
│   │   └── knowledge/service.py   # Indexing and retrieval functions
│   ├── knowledge/xander_restaurant_knowledge_base.txt
│   ├── scripts/ingest.py            # Optional indexing entry point
│   └── tests/test_agent.py         # Offline backend tests
└── frontend/
    ├── .env.example                 # Frontend configuration template
    ├── .gitignore
    ├── package.json                 # npm scripts and dependencies
    ├── package-lock.json            # Locked npm dependencies
    ├── next.config.ts               # Next.js configuration
    ├── tsconfig.json                # TypeScript configuration
    ├── src/
    │   ├── app/                     # App Router pages, styles and API routes
    │   ├── components/              # Chat, sidebar, composer and rendering UI
    │   ├── hooks/                   # Chat state and theme preferences
    │   └── lib/                     # API client, proxy, contracts and storage
    └── tests/                       # Frontend contract and proxy tests
```

Generated environments, build output and local databases are omitted from the tree.

## Installation and setup

### Prerequisites

- Python 3.11 or newer and [uv](https://docs.astral.sh/uv/)
- Node.js 22.17 or newer and npm
- A Groq API key for the default model provider
- An OpenRouter API key only if you choose to build the optional knowledge index

Open the repository root in VS Code. The following commands use PowerShell. Run each terminal command block from the repository root unless noted otherwise.

```powershell
git clone https://github.com/amna-badar-tech/XanderBot.git
cd XanderBot
```

Install backend dependencies and create the local configuration file:

```powershell
cd backend
uv sync --locked
Copy-Item .env.example .env
```

Install frontend dependencies in a second terminal:

```powershell
cd frontend
npm ci
Copy-Item .env.example .env.local
```

Skip the copy commands if local configuration files already exist. Edit the files as described below before starting the application.

## Environment configuration

Create `backend/.env` from this template or the supplied `backend/.env.example`:

```dotenv
GROQ_API_KEY=
GROQ_MODEL=openai/gpt-oss-120b
AUTHENTICATED_KEY=
OLLAMA_MODEL=qwen3:4b
OPENROUTER_API_KEY=
EMBEDDING_MODEL=nvidia/nemotron-3.5-embed-8b:free
```

Set `GROQ_API_KEY` to your Groq key and `AUTHENTICATED_KEY` to a locally generated value. `GROQ_MODEL` selects the Groq model. `OLLAMA_MODEL` is used when the Ollama provider is selected in code. `OPENROUTER_API_KEY` and `EMBEDDING_MODEL` are for optional knowledge indexing and retrieval. `DATA_DIR` can override the default `backend/data` directory.

Create `frontend/.env.local` from `frontend/.env.example`:

```dotenv
BACKEND_URL=http://localhost:8000
BACKEND_API_KEY=
```

Set `BACKEND_API_KEY` to the same value as `AUTHENTICATED_KEY`. Keep local environment files out of version control. The frontend reads these settings on the server. Restart Next.js after changing them.

## Run locally

Use two terminals. Keep both processes running.

**Terminal 1 — backend**

```powershell
cd backend
uv run --env-file .env python -m uvicorn main:app --reload --port 8000
```

**Terminal 2 — frontend**

```powershell
cd frontend
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). FastAPI documentation is available at [http://localhost:8000/docs](http://localhost:8000/docs).

If port 3000 is already in use, run `npm run dev -- -p 3001` and open port 3001. If the backend uses a different port, update `BACKEND_URL` in `frontend/.env.local` and restart the frontend.

## Using the assistant

1. Open the frontend and start a new conversation.
2. Ask for the menu, prices or current offers. To try a complaint, provide your name, phone, complaint details and a demo order ID such as `OR-1045`.
3. Press Enter to send. Use Shift+Enter for a new line.
4. Use the sidebar to find conversations. The conversation information panel displays the session ID for restoring a conversation later.

Sidebar shortcuts are stored in the browser. Removing a shortcut does not delete the backend history. The backend currently has no session listing or deletion endpoint.

### API examples

`POST /ai/chat` accepts JSON with a `query` and `session_id`. A successful response contains `session_id` and `answer`.

```json
{"query": "Show me the menu", "session_id": "demo-session"}
```

`GET /ai/history?session_id=demo-session` returns the session ID and a list of user and assistant messages. Direct API requests require the configured `X-API-KEY` header. The web interface supplies it through the Next.js server.

## Optional knowledge indexing

The included knowledge text file is empty. Add restaurant text to `backend/knowledge/xander_restaurant_knowledge_base.txt`, separated into paragraphs by blank lines, before building an index.

The indexing script reads the restaurant knowledge text, splits it into paragraphs, obtains embeddings from OpenRouter and stores them in a persistent ChromaDB collection. To build the index after setting `OPENROUTER_API_KEY`, run from `backend`:

```powershell
uv run --env-file .env python -m scripts.ingest
```

The current chat agents do not call `search_knowledge`. Indexing alone does not change chat answers. Rebuild the index if the embedding model changes.

## Tests and checks

Run backend tests from `backend`:

```powershell
uv run python -m unittest discover -s tests
```

The tests use a fake model and temporary storage for offline checks of graph behaviour, API responses, complaint persistence and knowledge retrieval.

Run frontend checks from `frontend`:

```powershell
npm run lint
npm run typecheck
npm run build
npm test
```

The proxy tests start the production Next.js server, so run the build first.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `uv` or `npm` is not recognised | Install the prerequisite and reopen the VS Code terminal. |
| The frontend cannot connect | Confirm FastAPI is running and `BACKEND_URL` points to its actual port. Restart Next.js after editing `.env.local`. |
| Requests are rejected | Check that `AUTHENTICATED_KEY` and `BACKEND_API_KEY` are both set and match. |
| The assistant is unavailable | Confirm the Groq key and model are configured and the provider is reachable. Inspect the backend terminal for the error. |
| A request times out | The frontend proxy times out after three minutes. Wait and reload history before resending, as the backend may have completed the request. |
| An old conversation is missing from the sidebar | Restore it using its session ID. Sidebar shortcuts are specific to the browser. |
| Knowledge search reports an empty index or a changed model | Run the ingestion command with a configured OpenRouter key. Chat does not currently use this retrieval path. |

## Future improvements

- Connect the existing retrieval function to an appropriate worker and evaluate answer quality against restaurant documents.
- Replace hardcoded menu, offers and order IDs with an actual restaurant data source.
- Add session management and a backend endpoint for deleting history with appropriate user ownership.
- Expand tests around supervisor routing, offer responses and multi-turn complaint conversations.
- Add deployment documentation and operational monitoring when a deployment target is chosen.

## Configuration notes

`backend/requirements.txt` is an export of the locked Python dependencies. The recommended installation path is `uv sync --locked` from `backend/`.

The repository uses `pyproject.toml` and `uv.lock` for Python and `package.json` and `package-lock.json` for Node.js. A separate `requirements.txt` is not needed for the documented uv workflow. The default chat path uses Groq. To select the existing Ollama configuration, change `build_supervisor("groq")` to `build_supervisor("ollama")` in `backend/modules/ai_agent/service.py`, then run a compatible local Ollama model at `http://localhost:11434`.

