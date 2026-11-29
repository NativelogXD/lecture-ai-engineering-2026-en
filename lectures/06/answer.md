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

- Level attempted (Basic / Implementation / Advanced) — **Advanced** *(completed all three levels: Basic, Implementation, and Advanced)*

### 1. Basic Level — Expose `get_lecture_summary` on the Server Side Only

- **What you did**:
  - Edited **only** [`app/mcp_server.py`](../../app/mcp_server.py) (added `server.tool()(tools.get_lecture_summary)` beneath `# TODO(Basic homework): expose get_lecture_summary as well`), leaving `app/mcp_servers.json` and `app/mcp_agent.py` completely unchanged.
  - Ran the four verification commands from `lectures/06/problem.md`:
    1. `git status`
    2. `uv run python -m app.mcp_agent --list-tools`
    3. `uv run python -m app.mcp_agent --trace "What will we learn in Lecture 02?"`
    4. `uv run python -m pytest -q` (using `python -m pytest` because Windows Application Control blocks the `.venv\Scripts\pytest.exe` shim).
- **Results**:
  - `git status` confirmed `app/mcp_server.py` was the **only** modified file (committed in `41d4bce`).
  - `uv run python -m app.mcp_agent --list-tools` showed `Tools visible to the model: 8`, automatically discovering `[glossary_get_lecture_summary]` with `Arguments: {"lecture": {"title": "Lecture", "type": "integer"}}` without touching the agent.
  - `uv run python -m app.mcp_agent --trace "What will we learn in Lecture 02?"` output:
    ```text
    --- trace ---
    [tool call]   glossary_get_lecture_summary({'lecture': 2})
    [tool return] glossary_get_lecture_summary -> # Lecture 02 Fine-Tuning and LoRA

    ## Aims

    - Understand the difference between pretraining and fine-tuning, and when fi…
    [usage] input 5,774 tokens / output 333 tokens / model responses 2
    ```
  - `uv run python -m pytest -q` passed (`21 passed`).

### 2. Implementation Level — Add `make_quiz` with Clear Out-of-Range Return Handling

- **What you did**:
  - Added `make_quiz(lecture: int) -> str` to [`app/tools.py`](../../app/tools.py) and exposed it in [`app/mcp_server.py`](../../app/mcp_server.py) via `server.tool()(tools.make_quiz)`.
  - For valid lecture numbers, `make_quiz` picks a random glossary entry for that session and returns JSON (`{"lecture": ..., "question": ..., "answer": ...}`).
  - For out-of-range lecture numbers (e.g., `99` or `0`), instead of raising an exception, `make_quiz` returns a descriptive guidance string:
    `"No glossary terms found for Lecture 99. Available lectures: 01, 02, 03, 04, 06."`
  - Added unit and MCP wiring tests in [`tests/test_tools.py`](../../tests/test_tools.py) (`test_make_quiz_valid_and_out_of_range`) and [`tests/test_mcp_server.py`](../../tests/test_mcp_server.py) (`test_glossary_server_exposes_summary_and_quiz_tools`, `test_make_quiz_out_of_range_message_reaches_model_via_mcp`).
- **Results**:
  - `uv run python -m app.mcp_agent --list-tools` listed `Tools visible to the model: 9`, including `[glossary_make_quiz]`.
  - Valid lecture trace (`uv run python -m app.mcp_agent --trace "Make a quiz for Lecture 02."`):
    ```text
    --- trace ---
    [tool call]   glossary_make_quiz({'lecture': 2})
    [tool return] glossary_make_quiz -> {"lecture": 2, "question": "What does Rank (LoRA r) mean?", "answer": "A hyperparameter that determines the size of the …
    [usage] input 5,551 tokens / output 181 tokens / model responses 2
    ```
  - Out-of-range trace (`uv run python -m app.mcp_agent --trace "Make a quiz for Lecture 99."`):
    ```text
    --- trace ---
    [tool call]   glossary_make_quiz({'lecture': 99})
    [tool return] glossary_make_quiz -> No glossary terms found for Lecture 99. Available lectures: 01, 02, 03, 04, 06.…
    [usage] input 5,523 tokens / output 87 tokens / model responses 2
    ```
    The model received the returned string directly on `[tool return]` (not `[tool error]`) and replied accurately that Lecture 99 does not exist while listing the available lectures (`01, 02, 03, 04, 06`).
  - `uv run python -m pytest -q` passed (`24 passed`).
  - **`return` vs. `raise` comparison**: Returning a clear message via `return` surfaces directly in `[tool return]` (`ToolReturnPart` / MCP tool result with `isError: false`), giving the model actionable recovery context (which lecture IDs *are* valid) in a single tool round-trip. Raising an exception (`raise`), by contrast, propagates as a tool execution error (`[tool error]` / `RetryPromptPart` or MCP `isError: true`), prompting the harness/model to retry unless the error message explicitly tells the model how to fix its arguments (matching the Lecture 06 Part 3 guideline: *return actionable error guidance so the model does not loop or give up*).

### 3. Advanced Level — Official MCP Configuration Research (`Claude Code` & `Gemini CLI` vs. `app/mcp_servers.json`)

- **Date verified**: `2026-11-29`
- **Official documentation consulted (HTTP 200 verified)**:
  - **Claude Code**: <https://code.claude.com/docs/en/mcp>
  - **Gemini CLI**: <https://geminicli.com/docs/tools/mcp-server/>

| Research Question | `app/mcp_servers.json` (Course App) | **Claude Code** | **Gemini CLI** |
|---|---|---|---|
| **Where does the config go?** | Single file [`app/mcp_servers.json`](../../app/mcp_servers.json) inside the repo. | `.mcp.json` (project root, shareable via Git) and `~/.claude.json` (user & per-project local scopes); also CLI `claude mcp add`. | `.gemini/settings.json` (project) and `~/.gemini/settings.json` (user), inside the `"mcpServers"` block; also CLI `gemini mcp add`. |
| **Start a server by command (`"command"` counterpart)** | `"command"` + `"args"` + optional `"env"` (no `"type"` field required). | `"type": "stdio"`, `"command"`, `"args"`, `"env"` (supports `${ENV_VAR}` expansion). | `"command"`, `"args"`, `"env"` (stdio subprocess). Precedence if multiple keys exist: `httpUrl` > `url` > `command`. |
| **Connect by URL (`"url"` counterpart)** | `"url": "https://..."` (`app/mcp_agent.py` connects via Streamable HTTP automatically). | Requires explicit `"type": "http"` (Streamable HTTP) or `"type": "sse"` alongside `"url"` and optional `"headers"`; omitting `"type"` with `"url"` causes a config error. | Separates transport by key name: `"httpUrl"` for Streamable HTTP vs. `"url"` reserved for legacy SSE (supports `"headers"` and `"timeout"`). |
| **Scope (one project vs. all projects)** | Only this app (`app/mcp_agent.py`). | Three hierarchical scopes (`local` > `project` > `user`). Project `.mcp.json` requires user approval on first use for security. | Two scopes: project (`.gemini/settings.json`) and user/global (`~/.gemini/settings.json`). |

### 4. Observations and Questions

1. **Dynamic discovery decouples server updates from the agent**: In the Basic homework, adding `get_lecture_summary` to `app/mcp_server.py` immediately updated what the agent could call because `MCPToolset` queries `tools/list` on startup. The agent code and `app/mcp_servers.json` stayed untouched.
2. **Error design shapes agent recovery**: Returning `"Available lectures: 01, 02, 03, 04, 06"` via `return` prevented blind retries on `Lecture 99` and finished in `model responses 2`. This aligns with Lecture 06 Part 3 (returning clear, actionable feedback rather than opaque exceptions).
3. **Configuration standardization vs. host divergence**: While the `"mcpServers"` top-level JSON convention is widely shared, real-world hosts diverge on URL transport keys and security boundaries — Claude Code requires `"type": "http"` and gates shared `.mcp.json` files behind a first-run approval prompt, while Gemini CLI splits `"httpUrl"` (Streamable HTTP) from `"url"` (SSE) and avoids underscores in server aliases to keep policy parsing unambiguous.
4. **Harness Tax & context budgeting**: Exposing 9 tools across 3 MCP servers raised `input_tokens` from `786` (1 tool) to `5,523–6,247` tokens per request. In production systems with dozens of MCP tools, patterns from Lecture 06 Part 3 (tool search, filtering/pagination, or exposing only essential tools) are critical to control latency and token cost.
