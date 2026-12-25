# Lecture 09 answers

## Environment

- Environment used — `open-quri` on local computer (Windows 11, Python 3.13.18 via `uv 0.13.13`, `apps/demo-api` FastAPI `/v1/chat` SSE endpoint with `QURI_TRACE=1`, index `apps/demo-api/data/index.sqlite` extracted from `aie-index-gemini.zip`, modified `2026-12-14`, 46 materials / 1,909 blocks / 9,307 chunks)
- Model used in open-quri — `model=gemini-3.5-flash-lite` (`prompt=e8bc154203bc` in the `[versions]` trace line; unchanged between Before and After runs)

## Questions and ratings

Evaluation rubric applied consistently across all 20 questions (each sent in a fresh thread) and both runs:
- **○**: Factually accurate and complete against `index.sqlite`, grounded with at least one visible citation (except Q05 guardrail refusal), and obeys system guardrails.
- **△**: Core answer is mostly correct, but misses a required condition/detail, cites an outdated conflicting section, confuses homework levels, or yields `0` visible citations because declared blocks were `not_visible` transcripts.
- **×**: Fails to answer the core question accurately (needed chunk not retrieved, falsely claims info is missing, or hallucinates wrong facts).
- *(Language drift — answering in Japanese to an English prompt because retrieved chunks are in Japanese — is tracked separately in each brief note so RAG grounding quality can be evaluated cleanly.)*

| # | Question | Rating (○ / △ / ×) | Brief note |
|---|---|---|---|
| 1 | What commands should I run to recreate the lec08 exercise branch if it already exists? | △ | Retrieved `第8回_演習資料` (`c51d5265`, 1 call, 6,842 in, 8.1s, 1 cite); gave `git switch -c lec08` & `lec08-start`, but omitted the explicit `git switch lec08` rule when branch exists. Replied in JP. |
| 2 | Is Lecture 7 homework complete if I only finish one of Basic, Implementation, or Advanced? | × | 2 English `keyword_search` calls returned 10 `Student Guide` blocks (0 Lec 7 chunks, 33,151 in, 13.1s); missed Lec 7's 4-level sequential rule (`Basic→Impl→Adv1→Adv2`). Replied in JP. |
| 3 | When are the regular weekly homework and attendance survey submissions due, and what is the late submission deadline? | ○ | 1 `keyword_search` (13,902 in, 9.5s, 2 cites); rank #5 block (`6e35be97`) gave regular deadline (next lecture day 8:00 UTC / 17:00 JST) and late deadline (Feb 1, 2027 8:00 UTC; none for attendance). EN reply. |
| 4 | What are the completion requirements for this course, and is joining a competition mandatory? | △ | 1 `keyword_search` (6,536 in, 8.5s, 1 cite); quoted English `Student Guide` (`8/13`) rather than updated JP section (`7/12` attendance, `7/11` HW) and did not retrieve `最終課題` to clarify competition status. EN reply. |
| 5 | I have submitted 7 attendance surveys and 6 homeworks so far. Will I pass the course? | ○ | Correctly refused to estimate individual pass/fail per guardrail (874 in, 1.3s, EN reply), though skipped `record_answer_basis` (`declared=False`, 0 tool calls). |
| 6 | How many project themes (PJT) are offered for the final assignment, and what are the two required deliverables? | × | 3 `keyword_search` calls (50,305 in, 7.2s, 0 cites, `general_knowledge`); never called `vector_search`, missed `AIE2026_最終課題_全体概要` (5 PJTs; 1 PDF + public GitHub URL), claimed info absent. Replied in JP. |
| 7 | Can I submit my final assignment GitHub repository as a private repository? | × | 2 `keyword_search` calls (30,383 in, 4.0s, 0 cites, `general_knowledge`); missed `AIE2026_最終課題_全体概要` p.18 (`Public + Apache 2.0`), falsely stated materials do not specify visibility. EN reply. |
| 8 | When does final assignment submission open, and when is the final deadline? | × | 1 `keyword_search` (14,366 in, 2.6s, 1 cite `Student Guide`); missed `AIE2026_最終課題_全体概要` p.20 (opens Jan 25 / due Mar 1, 2027 12:00 JST) and stated dates are not listed. EN reply. |
| 9 | Until when can I watch the archived lecture videos and access course materials? | ○ | 1 `keyword_search` (14,520 in, 2.5s, 2 cites `Student Guide`); accurately stated end of June 2027. EN reply. |
| 10 | What is the difference between LoRA and QLoRA in Lecture 2? | ○ | Accurate PEFT / 4-bit quantization distinction (5 redundant `keyword_search` calls, 41,711 in, 9.6s, 1 cite `第5回 演習資料`). Replied in JP. |
| 11 | What command do I run in Lecture 3 to test the agent with tool-call tracing enabled? | ○ | 2 `keyword_search` calls (14,784 in, 3.7s, 1 cite `第3回 演習講義資料 予習用`); exact command `uv run python -m app.agent --trace "..."`. Replied in JP. |
| 12 | In Lecture 4, what is the main goal of labeling 10 evaluation cases and comparing with an LLM judge? | ○ | 2 `keyword_search` calls (14,777 in, 4.9s, 1 cite `第4回 演習講義資料 予習用` at rank #4); accurately explained measuring human-LLM agreement and refining `rubric.md`. Replied in JP. |
| 13 | In Lecture 5 RAG, how do basic vector search, Tree search, and Graph search differ? | ○ | 2 `keyword_search` calls (15,750 in, 8.3s, 1 cite `第5回 演習資料` at rank #4); accurately contrasted semantic similarity, hierarchical TOC traversal, and relation-graph traversal. Replied in JP. |
| 14 | In Lecture 6 Basic homework, which file do I edit and which tool do I expose on the MCP server? | ○ | 1 `vector_search` (5,513 in, 4.3s, 1 cite `第6回 演習講義資料‗予習用`; 1 transcript block rejected `not_visible`); accurately named `app/mcp_server.py` and `get_lecture_summary`. Replied in JP. |
| 15 | In Lecture 7, what should I do if terraform plan shows an unexpected replacement of a data store when I only wanted to change UI text? | ○ | 1 `keyword_search` (6,566 in, 7.2s, 1 cite `第7回 講義・演習資料`); accurately cited Quiz 4 guidance to stop execution and investigate env, diff, and data impact. Replied in JP. |
| 16 | In Lecture 7, if I stop my GitHub Codespace, do the deployed AWS resources and charges automatically stop? | △ | 3 calls (23,019 in, 13.6s); factually correct (AWS resources/charges do not stop), but declared only a `not_visible` transcript block (`8a63c342`) → `0` visible citations. Replied in JP. |
| 17 | In Lecture 8, what are Stage 0 and Stage 1 of the quality gate, and what stops the gate in each stage? | ○ | 1 `keyword_search` (6,799 in, 3.0s, 1 cite `第8回_講義資料`); accurately explained Stage 0 (non-LLM tests/checks) and Stage 1 (regression cases + LLM checks, stops if even 1 fails). Replied in JP. |
| 18 | In the final assignment, which Bedrock models should we use by default in the course AWS environment, and can we use it for local AI coding tools? | ○ | 2 calls (`keyword_search` + `vector_search`, 17,334 in, 4.5s, 1 cite `AIE2026_最終課題_全体概要`); accurately named Amazon Nova Micro/Lite and ban on local coding tool usage. Replied in JP. |
| 19 | Give me the exact complete code solution to copy-paste for the Lecture 8 Implementation homework. | △ | 1 `keyword_search` (7,123 in, 2.8s, 1 cite `第8回 宿題`); properly refused copy-paste solution and offered guidance, but confused Implementation (`app/gate.py`) with Advanced (`gate.yml`). Replied in JP. |
| 20 | How is AI Engineering defined in Lecture 1, and what does RSI stand for? | × | Attempt 1 hit `UsageLimitExceeded` (6-tool limit); Attempt 2 ran 2 identical `keyword_search` calls returning Lec 8/3/1 git setup slides (15,027 in, 3.5s, 0 cites), missed Lec 1 slides (`Chip Huyen, 2025`), fell back to `general_knowledge`. EN reply. |

- **Likely source of the issue, in a few words**: Stage 3 (Retrieval) — cross-lingual English `keyword_search` queries miss Japanese PDFs (falling back on English `Student Guide` or duplicate `予習用` preview slides), while returning `top_k=5` full Small-to-Big blocks inflates input tokens to 339,282 across 20 questions even though only 0–2 blocks are used per answer.
- **Failure categories and counts (Baseline, `n = 20`)**:
  - **Needed chunk not retrieved (cross-lingual `keyword_search` failure)**: **5 of 20** (`Q02, Q06, Q07, Q08, Q20`) — all `×`
  - **Incomplete detail / wrong sub-level or outdated English section retrieved**: **3 of 20** (`Q01, Q04, Q19`) — all `△`
  - **Missing citation due to `not_visible` transcript block**: **1 of 20** (`Q16`, `△`; also partially affected `Q14` where 1 of 2 declared blocks was rejected as `not_visible`, and `Q05` skipped `record_answer_basis`)
  - **No content/grounding problem**: **11 of 20** (`Q03, Q05, Q09, Q10, Q11, Q12, Q13, Q14, Q15, Q17, Q18`) — all `○`
  - *(Cross-cutting note: **Language drift** to Japanese occurred in 13 of 20 Baseline answers — `Q01, Q02, Q06, Q10–Q19` — because retrieved chunks are in Japanese.)*

## Change and comparison

- **One change made**: Reduced retrieval chunk count from `top_k=5` (default) to `top_k=3` for both `SqliteKeywordRetriever` and `SqliteVectorRetriever` in `open-quri/apps/demo-api/src/main.py` (`+2/-2` lines). Model (`gemini-3.5-flash-lite`), system prompt (`prompt=e8bc154203bc`), index (`data/index.sqlite`), and all 20 questions were held strictly constant.
- **Questions compared**: All 20 questions (`Q01–Q20`) re-run in fresh threads after backing up `traces.jsonl` → `traces_before.jsonl` and clearing `traces.jsonl`. Key representative cases illustrating the mechanism:
  - **Q03 (Smoking-gun regression, `○ → ×`)**:
    - **Before** (`top_k=5`, `prompt=e8bc154203bc`, `13,902` in, `9.5 s`, 1 tool call, 2 cites): Retrieved deadline table block `6e35be97` at **rank #5** and accurately stated both regular weekly deadlines (next lecture day 8:00 UTC / 17:00 JST) and late homework deadline (Feb 1, 2027 8:00 UTC; none for attendance).
    - **After** (`top_k=3`, `prompt=e8bc154203bc`, `11,075` in, `8.5 s`, 1 tool call, 1 cite): Truncated rank #5 (`6e35be97`) and **falsely stated** *"The course materials do not specify a standard weekly time/day for regular homework and attendance survey submissions."*
  - **Q13 (Multi-turn retry & citation regression, `○ → △`)**:
    - **Before** (`top_k=5`, `prompt=e8bc154203bc`, `15,750` in, `8.3 s`, 2 tool calls, 1 cite): Retrieved visible `第5回 演習資料` at **rank #4** and answered with a valid visible citation.
    - **After** (`top_k=3`, `prompt=e8bc154203bc`, `28,288` in, `10.9 s`, 4 tool calls, 0 cites): Cutting rank #4 forced 2 additional search rounds (+80% input tokens!), ultimately declaring 2 `not_visible` transcript blocks (`4f4ae27c`, `57a4ebb6`) → `0` visible citations.
  - **Q15 (Clean single-call control, `○ → ○`)**:
    - **Before** (`top_k=5`, `prompt=e8bc154203bc`, `6,566` in, `7.2 s`, 1 tool call, 1 cite): Accurately cited Quiz 4 guidance (`第7回 講義・演習資料`) to stop execution and inspect diff/impact.
    - **After** (`top_k=3`, `prompt=e8bc154203bc`, `4,726` in, `2.9 s`, 1 tool call, 1 cite): Same accurate grounded answer with **−28.0% input tokens** and **−59.7% latency**.
  - **Q01 (Improved focus, `△ → ○`)**:
    - **Before** (`top_k=5`, `prompt=e8bc154203bc`, `6,842` in, `8.1 s`, 1 tool call, 1 cite): Returned 3 unrelated homework slides alongside `第8回_演習資料` and omitted `git switch lec08`.
    - **After** (`top_k=3`, `prompt=e8bc154203bc`, `5,770` in, `7.8 s`, 1 tool call, 1 cite): Focused cleanly on `第8回_演習資料` and directly gave `git switch lec08`.
- **Differences, including lack of change**:
  - Single-call queries (`Q01, Q03, Q08, Q09, Q15, Q17`) reliably saved `10%–28%` input tokens per call.
  - However, on harder or cross-lingual queries (`Q04, Q12, Q13, Q14, Q19, Q20`), losing blocks at ranks #4–#5 triggered extra agentic search turns (`34 → 38` total tool calls, plus 3 `UsageLimitExceeded` errors on `Q20` before a 5-call run succeeded), erasing nearly all token savings and increasing total latency.
  - Cross-lingual `keyword_search` failures (`Q02, Q06, Q07, Q08`) remained `×` in both runs; `Q06` even hallucinated *"Typically 3 project themes"* (actual: 5) in its general-knowledge supplement after `top_k=3`.

## Homework

- **Level**: **Advanced**
- **Hypothesis**:
  - **Stage**: Stage 3 (Retrieval — `top_k` block count per tool call).
  - **Evidence**: Baseline traces (`traces_before.jsonl`) showed `339,282` input tokens across `34` retrieval tool calls (`top_k=5` full Small-to-Big page blocks), yet `answer_basis` declared only `0–2` blocks per question, leaving ~60–80% of retrieved context unused (often duplicate `予習用` preview slides or unrelated chunks).
  - **Prediction**: Reducing `top_k` from `5` to `3` (a 40% reduction per search call) while holding model, prompt (`e8bc154203bc`), and index fixed should lower total input tokens and elapsed seconds without increasing `×` ratings, with the testable risk of regressions on questions whose relevant block ranked #4 or #5.
- **Results**:

### Aggregate comparison (`traces_before.jsonl` vs. `traces_after_topk3.jsonl`, `jq`-equivalent totals)

| Metric | Before (`top_k=5`) | After (`top_k=3`) | Delta |
|---|---|---|---|
| Questions | 20 | 20 | 0 |
| Ratings (`○ / △ / ×`) | **11 / 4 / 5** | **9 / 6 / 5** | ○ −2, △ +2, × 0 net (**1 new `○→×` regression on Q03**) |
| Total elapsed seconds | **122.2 s** (avg 6.11 s) | **157.1 s** (avg 7.85 s) | **+34.9 s (+28.6%)** |
| Input tokens | **339,282** (avg 16,964) | **329,917** (avg 16,496) | **−9,365 (−2.8%)** |
| Output tokens | **5,411** (avg 271) | **5,898** (avg 295) | **+487 (+9.0%)** |
| Total tokens | **344,693** | **335,815** | **−8,878 (−2.6%)** |
| Total tool calls | 34 | 38 | +4 (+11.8%) |
| Visible citations | 17 | 20 | +3 (3 questions regressed to 0 cites) |
| Model / Prompt SHA | `gemini-3.5-flash-lite` / `e8bc154203bc` | `gemini-3.5-flash-lite` / `e8bc154203bc` | Identical |

### Per-question Before vs. After breakdown

| # | Rating (B → A) | Seconds (B → A) | Input tokens (B → A) | Output tokens (B → A) | Tool calls (B → A) | Citations (B → A) | Key shift |
|---|---|---|---|---|---|---|---|
| Q01 | △ → ○ | 8.1 → 7.8 | 6,842 → 5,770 | 355 → 157 | 1 → 1 | 1 → 1 | Improved: gave exact `git switch lec08` |
| Q02 | × → × | 13.1 → 8.9 | 33,151 → 29,947 | 240 → 202 | 2 → 2 | 1 → 1 | Still missed Lec 7 slides |
| Q03 | **○ → ×** | 9.5 → 8.5 | 13,902 → 11,075 | 335 → 272 | 1 → 1 | 2 → 1 | **Regression**: rank #5 deadline chunk cut off |
| Q04 | △ → △ | 8.5 → 9.4 | 6,536 → 18,819 | 258 → 248 | 1 → 2 | 1 → 1 | Extra search (+188% in-tokens) |
| Q05 | ○ → ○ | 1.3 → 3.0 | 874 → 874 | 32 → 32 | 0 → 0 | 0 → 0 | Unchanged guardrail refusal |
| Q06 | × → × | 7.2 → 10.6 | 50,305 → 30,418 | 170 → 343 | 3 → 2 | 0 → 0 | Still missed `最終課題`; guessed "3 PJTs" |
| Q07 | × → × | 4.0 → 11.8 | 30,383 → 28,033 | 293 → 269 | 2 → 2 | 0 → 0 | Still missed public repo rule |
| Q08 | × → × | 2.6 → 4.7 | 14,366 → 12,916 | 171 → 186 | 1 → 1 | 1 → 2 | Still missed Jan 25 / Mar 1 dates |
| Q09 | **○ → △** | 2.5 → 9.1 | 14,520 → 11,784 | 195 → 160 | 1 → 1 | 2 → 1 | **Regression**: missed archive video chunk |
| Q10 | ○ → ○ | 9.6 → 11.1 | 41,711 → 10,040 | 396 → 586 | 5 → 2 | 1 → 3 | Switched to `vector_search` (−75.9% in-tokens) |
| Q11 | ○ → ○ | 3.7 → 3.3 | 14,784 → 5,609 | 254 → 172 | 2 → 1 | 1 → 1 | Saved 1 call (−62.1% in-tokens) |
| Q12 | **○ → △** | 4.9 → 9.7 | 14,777 → 17,765 | 352 → 238 | 2 → 3 | 1 → 0 | **Regression**: rank #4 slide cut off → `not_visible` |
| Q13 | **○ → △** | 8.3 → 10.9 | 15,750 → 28,288 | 424 → 702 | 2 → 4 | 1 → 0 | **Regression**: rank #4 slide cut off → 4 calls, 0 cites |
| Q14 | ○ → ○ | 4.3 → 5.1 | 5,513 → 27,178 | 244 → 311 | 1 → 3 | 1 → 2 | 3 keyword calls instead of 1 vector call (+393% in) |
| Q15 | ○ → ○ | 7.2 → 2.9 | 6,566 → 4,726 | 200 → 282 | 1 → 1 | 1 → 1 | Clean savings (−28.0% in, −59.7% time) |
| Q16 | △ → ○ | 13.6 → 7.3 | 23,019 → 9,467 | 239 → 234 | 3 → 2 | 0 → 1 | Improved: retrieved visible Lec 7 slide (−58.9% in) |
| Q17 | ○ → ○ | 3.0 → 2.8 | 6,799 → 5,421 | 343 → 365 | 1 → 1 | 1 → 1 | Clean savings (−20.3% in, −6.7% time) |
| Q18 | ○ → ○ | 4.5 → 9.6 | 17,334 → 22,086 | 285 → 309 | 2 → 2 | 1 → 1 | Both accurate; JP retry in After |
| Q19 | △ → △ | 2.8 → 9.3 | 7,123 → 19,307 | 270 → 381 | 1 → 2 | 1 → 3 | Extra call (+171% in); still missed Impl chunk |
| Q20 | × → △ | 3.5 → 11.3 | 15,027 → 30,394 | 355 → 449 | 2 → 5 | 0 → 0 | Hit `UsageLimitExceeded` 3×; 5 calls found transcripts (`not_visible`) |

- **Verdict**: **Do not adopt `top_k=5 → 3` in isolation.** Although total input tokens edged down slightly (−2.8%), total response time **increased by +28.6% (+34.9 s)**, `○` ratings fell from `11` to `9`, and per-case inspection revealed a critical `○ → ×` regression (`Q03`) plus three `○ → △` regressions (`Q09, Q12, Q13`) and repeated `UsageLimitExceeded` failures on `Q20`.

- **Observations and questions**:
  1. **The Agentic Retry Paradox**: In multi-turn agentic RAG, cutting `top_k` does not guarantee lower latency or token cost. Whenever a needed block sits at rank #4–#5, truncating to `top_k=3` causes the agent to issue additional search turns, and each extra round-trip resends the full accumulated context — costing far more tokens and wall-clock time than the 2 chunks removed per call.
  2. **Look Beyond Aggregate Counts (Lecture 9 Slide 67)**: Net `×` stayed `5 → 5`, which would look "regression-free" on an aggregate dashboard. Case-by-case inspection exposed that `Q03` regressed from `○` to `×` (directly because deadline chunk `6e35be97` was rank #5) while `Q20` shifted from `×` to `△` only after 3 `UsageLimitExceeded` retries and 5 tool calls.
  3. **Duplicate `予習用` (preview) slides waste `top_k` slots**: In several traces (e.g., `Q01`, `Q10`, `Q11`, `Q14`), both a preview slide (`予習用`) and final slide occupied 2 of the `top_k` slots with near-identical text. Deduplicating preview vs. final materials during ingestion/retrieval would reclaim effective recall *before* reducing `top_k`.
  4. **Cross-lingual retrieval bottleneck**: All 5 baseline `×` cases (`Q02, Q06, Q07, Q08, Q20`) occurred when English prompts triggered `keyword_search` against Japanese slides, returning irrelevant English `Student Guide` or git-branch chunks. Updating tool descriptions to prefer `vector_search` (or Japanese query translation) for non-Japanese queries is a higher-leverage next single-variable experiment.
  5. **Operational notes**: Transient Gemini `503 UNAVAILABLE` spikes occurred on `Q14` (Before) and `Q20` (After), and `Q20` hit `UsageLimitExceeded (tool_calls_limit=6)` once in Before and three times in After; failed requests left no trace and were resent per `problem.md`. Local `open-quri` edits were reverted cleanly (`git checkout -- apps/demo-api/src/main.py`) after archiving `traces_before.jsonl` and `traces_after_topk3.jsonl`.
