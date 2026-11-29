# Lecture 06 answers

## Exercises

<!-- Paste the original [tool call] lines. Leave unfinished steps blank. -->

- Tool name in STEP 1 — `glossary_search_glossary`
- STEP 2 `[tool call]` — `glossary_search_glossary({'query': 'homework'})`
- STEP 3 `[tool call]` — `fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 `[tool call]` — `aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})`
- Observations and questions —
  1. **Unified tool schema to the model**: Comparing `app.agent --list-tools` (`search_materials`) and `app.mcp_agent --list-tools` (`glossary_search_glossary`) confirms that the LLM receives the exact same structure (name, description, JSON Schema arguments) regardless of whether a tool runs locally via Python or behind an MCP server. Prefixing each tool with `<server_name>_` prevents name collisions across servers (e.g., `glossary_search_glossary`, `fetch_fetch`, `aws_aws___search_documentation`).
  2. **Three MCP connection modes (`command` vs. `url`)**: `glossary` (`uv run python -m app.mcp_server`) and `fetch` (`uvx ...`) launch local child processes communicating over `stdio`, whereas `aws` (`"url": "https://knowledge-mcp.global.api.aws"`) connects to a remotely hosted server via Streamable HTTP without spawning a local process.
  3. **Context cost of adding MCP tools (Harness Tax)**: Prompt input tokens grew noticeably as more servers/tools were attached — `786` tokens with 1 tool (`glossary`), `2,136` tokens with 2 tools (`glossary` + `fetch`), and `6,247` tokens with 7 tools (`glossary` + `fetch` + 5 `aws` tools with detailed docstrings).
  4. **Windows App Control portability note**: On Windows with Application Control blocking unsigned `.exe` entry-point shims under `uvx`, configuring `"fetch"` with `"command": "uvx"` and `"args": ["--from", "mcp-server-fetch==2026.11.11", "python", "-m", "mcp_server_fetch", "--no-readability-js"]` invokes the signed `python.exe` interpreter directly while keeping `uvx`, the pinned version `==2026.11.11`, and `--no-readability-js` intact.
  5. **Quirk noticed**: Because `INSTRUCTIONS` in `app/mcp_agent.py` states *"End your answer with the relevant lecture number (Lecture N)"*, the agent appended `Lecture 1` even when answering general external queries in STEP 3 and STEP 4.

## Homework

<!-- Complete one of the Basic, Implementation, or Advanced levels. -->

- Level attempted (Basic / Implementation / Advanced) —
- What you did —
- Results —
- Observations and questions —
