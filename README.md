# Simple Calculator MCP Server

A lightweight [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server built with [FastMCP](https://gofastmcp.com), exposing basic calculator tools.

## Tools

| Tool | Description |
|---|---|
| `add` | Add two integers together |
| `random_number` | Generate a random integer within a range (default: 1–100) |

## Requirements

- Python 3.14+
- [uv](https://docs.astral.sh/uv/)

## Installation

```bash
git clone https://github.com/aryanlocal233/MCP_REMOTE_SERVER.git
cd mcp-remote-server
uv sync
```

## Running the Server

```bash
uv run python main.py
```

The server starts on `http://0.0.0.0:8000`.

## Connecting via MCP Inspector

1. Run the server (see above)
2. Open the [MCP Inspector](https://github.com/modelcontextprotocol/inspector)
3. Select transport **SSE** and enter URL: `http://localhost:8000/sse`

## Connecting via Claude Desktop

Add this to your `claude_desktop_config.json`:

```json
"Simple Calculator": {
  "command": "uv",
  "args": ["run", "fastmcp", "run", "path/to/main.py"],
  "transport": "stdio"
}
```

## License

MIT
