# Python FastMCP & SDK Guide

Build Python MCP servers using the official `mcp` package (`mcp>=1.9.0`, Python 3.10+) and `FastMCP` (`from mcp.server.fastmcp import FastMCP`). The standalone `fastmcp` package (`from fastmcp import FastMCP`) is a separate, API-similar project; confirm which one the codebase uses before copying snippets.

Excerpt dependencies: `pip install "mcp>=1.9.0" httpx`.

## 1. Complete `stdio` Server Example

Uses `FastMCP`, Pydantic v2 `Field` constraints, `ToolAnnotations`, lifespan state, and `stderr`-only logging:

```python
# server.py
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager
from dataclasses import dataclass
import logging
import sys
from typing import Annotated

import httpx
from mcp.server.fastmcp import Context, FastMCP
from mcp.types import ToolAnnotations
from pydantic import Field

logging.basicConfig(
    level=logging.INFO,
    stream=sys.stderr,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
)
logger = logging.getLogger("weather-mcp")


@dataclass
class AppState:
    http: httpx.AsyncClient


@asynccontextmanager
async def app_lifespan(_server: FastMCP) -> AsyncIterator[AppState]:
    async with httpx.AsyncClient(timeout=10.0) as client:
        yield AppState(http=client)


mcp = FastMCP("weather-server", lifespan=app_lifespan)


@mcp.tool(
    annotations=ToolAnnotations(
        readOnlyHint=True,
        destructiveHint=False,
        idempotentHint=True,
        openWorldHint=True,
    )
)
async def get_forecast(
    ctx: Context,  # injected by FastMCP (detected by type annotation, not exposed to the LLM)
    city: Annotated[str, Field(min_length=1, max_length=80, description="City name")],
    days: Annotated[int, Field(ge=1, le=7, description="Number of forecast days")] = 3,
) -> dict[str, object]:
    """Fetch a bounded weather forecast for a city."""
    await ctx.info(f"Fetching {days}-day forecast for {city}")
    state: AppState = ctx.request_context.lifespan_context
    # In a real server: resp = await state.http.get(WEATHER_URL, params={...})
    del state

    return {
        "city": city,
        "days": days,
        "summary": f"Clear skies expected in {city} for the next {days} day(s).",
    }


@mcp.resource("config://weather/units")
def get_units_config() -> str:
    """Expose read-only unit configuration."""
    return "metric (Celsius, km/h)"


@mcp.prompt()
def travel_brief(destination: str) -> str:
    """Create a travel weather briefing prompt."""
    return f"Check the forecast for {destination} and recommend packing essentials."


if __name__ == "__main__":
    mcp.run(transport="stdio")
```

---

## 2. Async Event Loop & Stdout Hygiene

1. **Never `print()` in `stdio` mode**: `print()` writes to `sys.stdout` by default and breaks JSON-RPC framing. Configure `logging` with `stream=sys.stderr` (or `print(..., file=sys.stderr)`).
2. **Never block the event loop**: Inside `async def` tools, do not call `requests.get()`, `time.sleep()`, or synchronous DB drivers directly. Use `httpx.AsyncClient` / `asyncio.sleep()` or offload blocking calls with `anyio.to_thread.run_sync(...)`.
3. **Use `lifespan` for shared clients/pools**: Initialize HTTP clients or DB pools once in `@asynccontextmanager` rather than per tool call, so sockets are reused and closed cleanly on shutdown.

---

## 3. Running with Streamable HTTP

For remote deployments, run with `streamable-http` transport instead of legacy `sse`:

```python
if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

Configure host/port binding via `FastMCP("name", host="127.0.0.1", port=8000)` for local use; only expose `0.0.0.0` behind a TLS-terminating reverse proxy with authentication and `Origin` validation.

---

## 4. Python Pitfalls to Avoid

- **Missing docstrings on `@mcp.tool()`**: FastMCP uses the function's docstring as the tool `description` sent to the LLM. Always write a concise, accurate docstring.
- **Unbounded return payloads**: Truncate or paginate large lists/logs before returning them from a tool.
- **Exposing raw tracebacks**: Catch expected domain errors and raise `ValueError("Clear corrective message")` or return a structured error payload rather than leaking internal stack traces or credentials.
