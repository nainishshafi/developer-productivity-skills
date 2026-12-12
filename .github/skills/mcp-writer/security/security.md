# Security, Auth & Prompt-Injection Defense

MCP servers bridge LLMs to real tools, filesystems, databases, and APIs. Treat every tool argument and every external data source as untrusted.

## 1. Transport Security Boundaries

### `stdio` (Local)
- Runs with the host user's OS permissions. Never hardcode secrets in source or `.mcp.json` templates; pass them via environment variables (`env` block) and read from `process.env` / `os.environ`.
- Never log secrets, tokens, or connection strings to `stderr`.

### `Streamable HTTP` (Remote / Local HTTP)
- **DNS Rebinding Protection**: Always validate the HTTP `Origin` header against an explicit allowlist on Streamable HTTP endpoints; reject mismatched origins with `403 Forbidden`.
- **Loopback Binding**: Bind local-only HTTP MCP servers to `127.0.0.1`, never `0.0.0.0`.
- **OAuth 2.1 / Bearer Auth**: For remote multi-user servers, require `Authorization: Bearer <token>` on every request, validate JWT signature/issuer/audience/expiry, and enforce per-tool scopes before executing handlers.

---

## 2. Input Validation & Injection Defense

1. **Path Traversal (Filesystem Tools)**:
   - Resolve paths with `path.resolve()` (Node) / `Path.resolve()` (Python) and verify the resolved path starts with an allowed root directory (`resolved.startsWith(allowedRoot + path.sep)` or `resolved.is_relative_to(allowed_root)`).
   - Reject symlinks escaping the allowed root (`fs.realpathSync` / `Path.resolve(strict=True)`).
2. **Command Injection**:
   - Never pass tool arguments to `sh -c`, `exec()`, or `subprocess(..., shell=True)`.
   - Use argument arrays (`execFile`, `spawn` with `shell: false`, `subprocess.run([...], shell=False)`) and allowlisted subcommands.
3. **SQL Injection**:
   - Always use parameterized queries / prepared statements (`$1`, `?`, `:param`). Never interpolate tool inputs into SQL strings.
4. **SSRF (HTTP/Fetch Tools)**:
   - Validate URLs (`https:` only where appropriate) and block private/link-local IP ranges (`127.0.0.0/8`, `10.0.0.0/8`, `169.254.169.254`, `::1`, `fc00::/7`) after DNS resolution.

---

## 3. Tool Poisoning & Prompt Injection Defense

- **Untainted Metadata**: Keep tool `name`, `description`, and parameter `description` static and version-controlled. Never interpolate untrusted external content into tool descriptions.
- **Untrusted Tool Outputs**: Data returned from external APIs, web pages, emails, or databases may contain prompt-injection payloads. Wrap or label external data clearly and never auto-execute follow-up destructive actions based solely on fetched content.
- **Least-Privilege Annotations & Confirmations**: Mark mutating or destructive tools accurately (`readOnlyHint: false`, `destructiveHint: true`) so MCP hosts prompt the user for confirmation.
- **Output Redaction**: Strip sensitive headers, cookies, API keys, and internal stack traces before returning tool results to the model.
