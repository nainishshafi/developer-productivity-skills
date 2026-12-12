# Architecture, Primitives & Transports

## 1. MCP Protocol Overview

MCP follows a client-host-server architecture over **JSON-RPC 2.0**:
- **Host**: The AI application (IDE, desktop client, agent runtime) managing user consent and LLM orchestration.
- **Client**: Maintains a 1:1 stateful protocol connection with a single MCP server.
- **Server**: Exposes capabilities (**Tools**, **Resources**, **Prompts**) and enforces local/remote security boundaries.

### Connection Lifecycle
1. **Initialize**: Client sends `initialize` with its protocol version and capabilities; server replies with its protocol version, capabilities, and `serverInfo`.
2. **Initialized**: Client sends `notifications/initialized` to complete the handshake.
3. **Operation**: Discovery (`tools/list`, `resources/list`, `prompts/list`) and execution (`tools/call`, `resources/read`, `prompts/get`).
4. **Shutdown**: Graceful teardown on `stdin` EOF (`stdio`) or HTTP session termination.

---

## 2. Choosing the Right Primitive

| Primitive | Control Model | Use When | Anti-Pattern |
|---|---|---|---|
| **Tools** (`tools/call`) | **Model-controlled** | Executing actions, querying dynamic APIs/DBs, mutating state, or triggering side effects. | Dumping huge static docs into tool descriptions or creating 50+ micro-tools for one API. |
| **Resources** (`resources/read`) | **Application / User-controlled** | Exposing read-only files, schemas, logs, or URI-addressed records (`db://users/{id}`) as context. | Using a Resource to trigger state mutations or side effects. |
| **Prompts** (`prompts/get`) | **User-controlled** | Packaging reusable slash-commands or parameterized workflow templates for the user to invoke. | Hiding business logic inside prompt text instead of deterministic tools. |

---

## 3. Transport Selection

### `stdio` (Local Subprocesses)
- Host spawns the server as a child process; messages are newline-delimited JSON-RPC over `stdin`/`stdout`.
- **Golden Rule**: **Never write non-JSON-RPC bytes to `stdout`**. Any `console.log()`, `print()`, or third-party banner on `stdout` corrupts the JSON-RPC stream and crashes the client connection. Always log to `stderr`.

### `Streamable HTTP` (Remote & Multi-Client)
- Uses a single HTTP endpoint (commonly `/mcp`) supporting `POST` (client-to-server JSON-RPC) and `GET` (optional SSE stream for server-initiated notifications/requests), with `Mcp-Session-Id` headers for stateful sessions.
- Supersedes the legacy dual-endpoint HTTP+SSE transport (`2024-11-05` spec). Use Streamable HTTP for all new remote servers.

---

## 4. Tool Design Best Practices

1. **Intent-Oriented Granularity**: Design tools around user/agent goals (e.g., `search_issues` with filters) rather than mirroring raw CRUD endpoints (`get_issue_by_id`, `list_issue_tags`, `get_issue_author`).
2. **Tool Annotations**: Always declare behavioral hints so hosts can apply appropriate confirmation UX:
   - `readOnlyHint`: `true` if the tool does not modify its environment.
   - `destructiveHint`: `true` if the tool may perform irreversible updates/deletes (relevant when `readOnlyHint` is `false`).
   - `idempotentHint`: `true` if repeated calls with the same arguments have no additional effect.
   - `openWorldHint`: `true` if the tool interacts with external, unbounded systems (e.g., web search, external APIs).
3. **Structured + Text Content**: Return concise `content` (`type: "text"`) for LLM readability and `structuredContent` (validated against `outputSchema`) when downstream callers or UIs need typed JSON.
4. **Pagination & Size Bounds**: Cap list/query results (e.g., `limit` max 100, cursor pagination) so a single `tools/call` never blows out the LLM context window.
5. **Actionable Errors**: On expected domain/validation errors, return `{ isError: true, content: [{ type: "text", text: "..." }] }` explaining *why* it failed and *how* the model can fix its arguments.
