# XanderBot technical documentation

## Purpose

XanderBot is an academic restaurant-support assistant. It demonstrates how a language model can coordinate specialised agents and call Python functions to answer questions about a demo restaurant. The menu, offer and valid order IDs are defined in code.

## Components

| Component | Implementation |
| --- | --- |
| Chat UI | `frontend/src/components/` renders conversations, the composer, sidebar and Markdown. |
| Client state | `frontend/src/hooks/use-chat.ts` manages active sessions, drafts, pending requests and history loading. `lib/storage.ts` saves sidebar shortcuts in browser storage. |
| HTTP bridge | Next.js routes under `frontend/src/app/api/ai/` forward requests through `lib/backend.ts`. |
| API | `backend/main.py` creates the FastAPI app and initialises SQLite during startup. `modules/ai_agent/router.py` exposes chat and history. |
| Agent orchestration | `modules/ai_agent/supervisor.py` builds a LangGraph supervisor and menu, complaint and offer workers. |
| Model configuration | `modules/ai_agent/graph.py` defines Groq and Ollama client settings and a separate single-agent graph. The chat service selects the Groq supervisor by default. |
| Actions | `modules/ai_agent/tools.py` implements menu lookup, order ID validation, complaint recording and offer lookup. |
| Persistence | `core/database/sqlite.py` stores serialised LangChain messages and complaint records. |
| Knowledge indexing | `modules/knowledge/service.py` builds and queries a ChromaDB collection using OpenRouter embeddings. It is currently separate from the chat agents. |

Paths in this document are relative to `backend/` unless they begin with `frontend/`.

## Chat workflow

1. The browser creates a session ID when a new conversation is first sent.
2. The frontend sends the query and session ID to the Next.js chat route, which forwards them to FastAPI.
3. The chat service loads messages for that session from SQLite and invokes the compiled supervisor graph.
4. The supervisor delegates menu, complaint or offer questions to the corresponding worker. It can answer greetings directly.
5. Workers call their available tools when needed. Complaint recording checks the order ID and stores the complaint with a pending status. Repeating an identical complaint returns its existing ID.
6. The service saves the new graph messages and returns an answer. The UI displays the response and can reload history by session ID.

The model determines routing and tool calls. The service prefers text from the menu and complaint workers when selecting an answer, then falls back to the last graph message. The offer worker is not in that preferred-worker list.

## API contract

### `POST /ai/chat`

```json
{"query": "What is on the menu?", "session_id": "demo-session"}
```

The query must contain 1–12,000 characters after trimming. The session ID must be nonempty, contain no whitespace and be at most 200 characters. The response contains `session_id` and `answer`. Model failures and graph recursion limits can produce 502 responses, while model availability errors can produce 503 responses.

### `GET /ai/history?session_id=demo-session`

Returns the session ID and a `messages` array with `role` and `content` fields. Only user and assistant text is returned. Internal tool messages are omitted. The frontend supplies the configured API key when forwarding requests.

## Storage and sessions

The default database is `backend/data/history.sqlite3`. `DATA_DIR` can override the directory. The `messages` table stores ordered message JSON by session ID. The `complaints` table stores a customer name, order ID, phone number, complaint and status. Database tables are created on application startup.

The browser stores conversation shortcuts and the theme preference locally. Removing a shortcut leaves the backend messages intact. There is no backend endpoint to list or delete sessions. A session can be restored by entering its ID. Treat session IDs and complaint data as private.

## Configuration and providers

`backend/core/settings.py` loads the backend `.env` and resolves default data and knowledge paths. `GROQ_API_KEY` and `GROQ_MODEL` configure the default hosted model. `OLLAMA_MODEL` is used by the alternative Ollama configuration. To use it, select `build_supervisor("ollama")` in the chat service and run Ollama locally.

`AUTHENTICATED_KEY` is the backend API key. The frontend uses `BACKEND_API_KEY` with the same value and `BACKEND_URL` for the FastAPI base URL. The frontend routes run on the Next.js server.

`OPENROUTER_API_KEY` and `EMBEDDING_MODEL` are used by the optional embedding pipeline. Run `uv run --env-file .env python -m scripts.ingest` from `backend/` to build the index. The index is rebuilt from paragraphs in the knowledge text file. The chat workers do not currently call the retrieval function.

The supplied knowledge text file is empty. Add paragraphs before attempting ingestion. The Windows test cleanup may leave temporary ChromaDB files until the process exits.

## Running and checking

Follow the root README for installation and the two development processes. From `backend/`, run `uv run python -m unittest discover -s tests` for the offline tests. They use a fake model and temporary storage. From `frontend/`, run `npm run typecheck`, `npm run lint`, `npm run build` and `npm test` for frontend checks. The proxy tests require the production build.

The frontend proxy waits up to 180 seconds. If a request times out, reload the history before sending it again because the backend may have completed the turn.

## Current limitations

- Restaurant data and order IDs are hardcoded demo values.
- The knowledge index is not connected to the supervisor or workers.
- Chat answers are returned in full, without streaming intermediate agent events.
- Sessions have no user ownership model or backend deletion endpoint.
- The included offline tests do not establish the quality or availability of a live model provider.
