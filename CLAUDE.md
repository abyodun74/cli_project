# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Project

Configure `.env` before running — two required variables:
```
ANTHROPIC_API_KEY="..."   # Your Anthropic API key
CLAUDE_MODEL="claude-sonnet-4-5"  # Or any valid model ID
USE_UV=1                  # Set to 0 if not using uv
```

```bash
# With uv (recommended)
uv run main.py

# Without uv
python main.py

# With additional MCP servers
uv run main.py extra_server.py
```

## Architecture

The app is a CLI chat client that connects to one or more **MCP servers** via stdio, then uses those servers' tools, resources, and prompts to augment conversations with Claude.

### Request flow

1. User types input in `CliApp` (prompt-toolkit UI in `core/cli.py`)
2. Input is passed to `CliChat.run()` (`core/cli_chat.py`), which extends `Chat` (`core/chat.py`)
3. Before sending to Claude, `CliChat._process_query()` either:
   - **`/command doc_id`** → fetches a named MCP prompt and injects it directly into the message history
   - **`@doc_id` mentions** → reads the resource content and wraps it in `<document>` XML tags in the user prompt
4. `Chat.run()` calls `Claude.chat()` (`core/claude.py`) in an agentic loop, handling `tool_use` stop reasons via `ToolManager` (`core/tools.py`) until a final text response is produced
5. `ToolManager` routes tool calls to whichever `MCPClient` instance exposes that tool

### MCP layer

- **`mcp_server.py`** — FastMCP server exposing docs as tools, resources, and prompts. The `docs` dict is the in-memory data store. This is the server that `main.py` auto-starts as a subprocess.
- **`mcp_client.py`** — Thin async wrapper around `mcp.ClientSession` (stdio transport). One instance per server subprocess; managed via `AsyncExitStack` in `main.py`.
- **`core/tools.py` `ToolManager`** — Aggregates tools from all clients for Claude's `tools` param, and dispatches `tool_use` blocks back to the correct client.

### What still needs to be implemented

**`mcp_server.py`** (6 TODOs — nothing is implemented):
- Tool: `read_doc(doc_id)` — return content from `docs` dict
- Tool: `edit_doc(doc_id, content)` — update content in `docs` dict
- Resource at `docs://documents` — return list of all doc IDs
- Resource at `docs://documents/{doc_id}` — return content of a specific doc
- Prompt: rewrite a doc in markdown format
- Prompt: summarize a doc

**`mcp_client.py`** (5 TODOs — all methods are stubs returning empty values):
- `list_tools()` → `self.session().list_tools()`
- `call_tool()` → `self.session().call_tool()`
- `list_prompts()` → `self.session().list_prompts()`
- `get_prompt()` → `self.session().get_prompt()`
- `read_resource()` → `self.session().read_resource()`, then parse `result.contents[0].text`
