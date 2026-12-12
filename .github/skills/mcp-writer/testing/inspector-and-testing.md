# Testing, Debugging & MCP Inspector

## 1. MCP Inspector (`@modelcontextprotocol/inspector`)

The **MCP Inspector** (`@modelcontextprotocol/inspector`) is the official developer tool for testing, debugging, and smoke-testing MCP servers without needing to wire them into a full LLM client first.

### Interactive Web UI (Manual Debugging)
Launch the Inspector UI against a local `stdio` server:

```bash
# TypeScript / Node.js server
npx @modelcontextprotocol/inspector node dist/index.js

# Python server (using project virtualenv)
npx @modelcontextprotocol/inspector .\.venv\Scripts\python.exe server.py

# With environment variables passed to the server
npx @modelcontextprotocol/inspector -e API_KEY=test-key node dist/index.js
```

For a running **Streamable HTTP** or **SSE** server, launch `npx @modelcontextprotocol/inspector` and connect to `http://127.0.0.1:8000/mcp` (or pass the URL directly) with any required `Authorization` / custom headers in the UI.

In the Web UI, verify:
- **Handshake & Capabilities**: Server name, version, and advertised capabilities (`tools`, `resources`, `prompts`).
- **Tools Tab**: Inspect generated JSON Schemas, `annotations`, and invoke tools with valid and invalid payloads to verify `isError: true` responses.
- **Resources & Prompts Tabs**: Test URI templates (`resources/read`) and prompt argument rendering (`prompts/get`).
- **Notifications / stderr Pane**: Confirm diagnostic logs appear in `stderr` and do not corrupt JSON-RPC frames.

### CLI Mode (Automated Smoke-Testing & CI)
Use `--cli` for non-interactive, scriptable smoke tests in CI or local verification:

```bash
# 1. List tools and verify schema registration
npx @modelcontextprotocol/inspector --cli node dist/index.js --method tools/list

# 2. Call a tool with arguments
npx @modelcontextprotocol/inspector --cli node dist/index.js \
  --method tools/call \
  --tool-name create_note \
  --tool-arg title="Smoke Test" \
  --tool-arg body="Hello MCP"

# 3. List resources / prompts
npx @modelcontextprotocol/inspector --cli node dist/index.js --method resources/list
npx @modelcontextprotocol/inspector --cli node dist/index.js --method prompts/list

# 4. Smoke-test a remote / local Streamable HTTP server
npx @modelcontextprotocol/inspector --cli http://127.0.0.1:8000/mcp \
  --transport http \
  --method tools/list
```

> [!WARNING]
> The Inspector runs a local proxy that can spawn processes. Keep its default localhost binding and session-token auth; never set `DANGEROUSLY_OMIT_AUTH` or expose its ports (UI `6274`, proxy `6277`) beyond loopback. Use the tokenized URL printed at startup.

> [!TIP]
> If the Inspector fails immediately with a JSON parse error (e.g., `Unexpected token ... is not valid JSON`), your server wrote non-JSON-RPC text to `stdout`. Check for `console.log()` / `print()` or noisy third-party library banners and redirect them to `stderr`.

---

## 2. Unit & Integration Testing Pyramid

1. **Unit Tests (Pure Domain Logic)**:
   - Extract business logic, validation, and formatting into pure functions outside `registerTool` / `@mcp.tool()`.
   - Test edge cases, boundary limits, and error paths directly with `vitest` / `pytest` without protocol overhead.
2. **In-Memory Protocol Integration Tests**:
   - **TypeScript (`@modelcontextprotocol/sdk`)**: Use `InMemoryTransport.createLinkedPair()` (from `@modelcontextprotocol/sdk/inMemory.js`) to connect `Client` and `McpServer` in-process and assert `client.listTools()`, `client.callTool(...)`, and `isError` behavior.
   - **Python (`mcp`)**: Use `mcp.shared.memory.create_connected_server_and_client_session` (it takes a low-level `Server`; for `FastMCP` pass `mcp._mcp_server`, a private attribute that may change between releases) with `pytest` + `anyio` to test full JSON-RPC serialization and Pydantic validation end-to-end.
3. **Smoke Test Gate**:
   - Run `@modelcontextprotocol/inspector --cli ... --method tools/list` and at least one `tools/call` against the built artifact (`dist/index.js` or `.venv` entrypoint) before publishing or registering in `.mcp.json`.
