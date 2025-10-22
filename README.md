# SAI Bridge Test Repository

This repository is used to test the FastMCP HTTP bridge deployment for Claude Code mobile/web/desktop apps.

## MCP Bridge

The `.mcp.json` file configures Claude Code to connect to the SAI bridge running on the VPS at `https://code.aifunnel.chat/mcp`.

### Available Tools

1. **research_web** - Web research using @researcher agent (Tavily, Perplexity, Twitter, Reddit, medical research)
2. **execute_code** - Code implementation using @executor agent
3. **plan_architecture** - System architecture planning using @planner agent
4. **manage_documentation** - Documentation management using @docs-manager agent
5. **fast_ai_completion** - Fast AI completions using @gemini-flash (FREE Google Gemini)
6. **search_and_call_tool** - Semantic search and execution across 92 UTCP tools

### Testing Instructions

1. Open this repo in Claude Code (web/mobile/desktop)
2. Verify MCP server connection in status bar
3. Test a simple command: "Use research_web to search for FastMCP"
4. Verify tool execution completes

### Bridge Info

- **URL**: https://code.aifunnel.chat/mcp
- **Health**: https://code.aifunnel.chat/mcp-health
- **Protocol**: MCP Streamable HTTP (2024-11-05)
- **Location**: Hetzner VPS (91.98.43.93)
- **Service**: systemd (sai-bridge.service)
