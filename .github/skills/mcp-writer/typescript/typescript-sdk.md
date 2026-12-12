# TypeScript MCP SDK Guide

Build TypeScript MCP servers with `@modelcontextprotocol/sdk` (v1.x) and `zod` for runtime schema validation.

## 1. Project Setup

```json
{
  "type": "module",
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.17.0",
    "zod": "^3.25.0"
  },
  "devDependencies": {
    "@types/node": "^22.0.0",
    "typescript": "^5.7.0"
  }
}
```

`registerTool` / `registerResource` / `registerPrompt` require a recent 1.x release; on older versions use `server.tool()` / `server.resource()` / `server.prompt()`. Use `"module": "NodeNext"` and `"moduleResolution": "NodeNext"` in `tsconfig.json`.

---

## 2. Complete `stdio` Server Example

Uses `McpServer` + `StdioServerTransport` with `registerTool`, Zod validation, `annotations`, and `stderr`-only logging:

```typescript
// src/index.ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const server = new McpServer({
  name: "notes-server",
  version: "1.0.0",
});

// Pure domain helper — keep handlers thin and unit-testable
function formatNoteSummary(title: string, tags: string[]): string {
  const tagList = tags.length > 0 ? tags.join(", ") : "none";
  return `Saved note "${title}" [tags: ${tagList}]`;
}

server.registerTool(
  "create_note",
  {
    title: "Create Note",
    description: "Create a markdown note with optional tags. Returns the saved note summary.",
    inputSchema: {
      title: z.string().min(1).max(120).describe("Short title for the note"),
      body: z.string().min(1).max(10_000).describe("Markdown body content"),
      tags: z.array(z.string().min(1)).max(10).default([]).describe("Optional category tags"),
    },
    annotations: {
      readOnlyHint: false,
      destructiveHint: false,
      idempotentHint: false,
      openWorldHint: false,
    },
  },
  async ({ title, body, tags }) => {
    if (title.includes("..") || title.includes("/")) {
      return {
        isError: true,
        content: [{ type: "text", text: "Invalid title: must not contain path separators or '..'." }],
      };
    }

    const summary = formatNoteSummary(title, tags);
    console.error(`[notes-server] ${summary} (${body.length} chars)`);

    return {
      content: [{ type: "text", text: summary }],
    };
  }
);

async function main(): Promise<void> {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("[notes-server] Running on stdio");
}

main().catch((err) => {
  console.error("[notes-server] Fatal startup error:", err);
  process.exit(1);
});
```

---

## 3. Registering Resources & Prompts

```typescript
// Excerpt: requires `server` (McpServer), `ResourceTemplate`, and `z`
import { ResourceTemplate } from "@modelcontextprotocol/sdk/server/mcp.js";

server.registerResource(
  "note",
  new ResourceTemplate("note://{slug}", { list: undefined }),
  {
    title: "Note Document",
    description: "Read-only markdown note by slug",
    mimeType: "text/markdown",
  },
  async (uri, { slug }) => ({
    contents: [
      {
        uri: uri.href,
        mimeType: "text/markdown",
        text: `# ${String(slug)}\n\nContent goes here.`,
      },
    ],
  })
);

server.registerPrompt(
  "summarize_notes",
  {
    title: "Summarize Notes",
    description: "Generate a structured summary for a topic",
    argsSchema: {
      topic: z.string().min(1).describe("Topic to summarize"),
    },
  },
  ({ topic }) => ({
    messages: [
      {
        role: "user",
        content: {
          type: "text",
          text: `Summarize all available notes related to "${topic}" with key action items.`,
        },
      },
    ],
  })
);
```

---

## 4. Streamable HTTP Transport Pattern

For remote servers, mount `StreamableHTTPServerTransport` on an HTTP framework (e.g. Express or Node `http`) and validate `Origin` / auth headers before passing requests to `transport.handleRequest(req, res, req.body)`:

- **Stateless mode** (`sessionIdGenerator: undefined`): Best for serverless or horizontally scaled deployments where each request is self-contained.
- **Stateful mode** (`sessionIdGenerator: () => randomUUID()`): Stores transports in a `Map<string, StreamableHTTPServerTransport>` keyed by `mcp-session-id`, cleaning up on `transport.onclose`.
- Always bind local dev HTTP servers to `127.0.0.1` (not `0.0.0.0`) unless TLS + auth are configured.

Minimal stateless Express excerpt (requires `express`; create a fresh server + transport per request):

```typescript
import express from "express";
import { StreamableHTTPServerTransport } from "@modelcontextprotocol/sdk/server/streamableHttp.js";

const ALLOWED_ORIGINS = new Set(["http://localhost:6274"]); // Inspector UI

const app = express();
app.use(express.json({ limit: "1mb" }));

app.post("/mcp", async (req, res) => {
  const origin = req.headers.origin;
  if (origin && !ALLOWED_ORIGINS.has(origin)) {
    res.status(403).json({ error: "Forbidden origin" });
    return;
  }
  const server = buildServer(); // your factory that registers tools/resources/prompts
  const transport = new StreamableHTTPServerTransport({ sessionIdGenerator: undefined });
  res.on("close", () => {
    void transport.close();
    void server.close();
  });
  await server.connect(transport);
  await transport.handleRequest(req, res, req.body);
});

app.listen(8000, "127.0.0.1");
```

---

## 5. TypeScript Pitfalls to Avoid

- **Using `console.log()` in stdio mode**: Corrupts JSON-RPC framing. Always use `console.error()`.
- **Passing raw JSON Schema instead of Zod shapes to `registerTool`**: `McpServer.registerTool` expects Zod schemas (or Zod raw shapes) so it can validate arguments and emit JSON Schema automatically.
- **Swallowing async rejections**: Always attach `.catch()` to `main()` and handle `SIGINT`/`SIGTERM` to close DB pools and HTTP servers cleanly.
