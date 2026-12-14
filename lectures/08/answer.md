# Lecture 08 answers

## Exercise

<!-- Leave incomplete steps blank. -->

- STEP 1–3 decisions (pass / fail):
  - **Restored / `new-rule` run (`instructions_sha`: `28311a20723b`, exit code `0`):** **Pass** — Stage 0 `31 passed, 1 warning in 3.69s`; Stage 1 passed 3/3 regression cases (`lec01-5steps`, `lec02-lora`, `lec03-loop`) with `pass_rate: 1.00`, `citation_rate: 1.00`, `search_error_rate: 0.00`, `requests_per_question: 2.33`, latency mean `4.2 s` (median `3.4 s`, max `6.3 s`).
  - **STEP 2 `no-citations` run (`instructions_sha`: `189ff346c6ad`, exit code `1`):** **Fail** — Stage 0 still passed (`31 passed, 1 warning in 17.50s`), because `TestModel` cannot detect prompt-induced regressions in live citations. Stage 1 stopped the change: 3/3 regression cases failed (`Citation ✗`, `Expected lecture ✗`, `Cited pages ✗`) while `Search ✓` and `No search error ✓` stayed green (`pass_rate: 0.00`, `citation_rate: 0.00`, `search_error_rate: 0.00`, `requests_per_question: 2.33`, latency mean `4.1 s`, median `4.0 s`, max `5.3 s`).
  - **STEP 3 restoration:** `git restore app/agent.py` returned `git diff app/agent.py` to empty (length `0`), restoring `instructions_sha` to `28311a20723b`.
- Why STEP 2 failed, based on the runs and traces:
  - Comparing the two MLflow runs (`new-rule` vs. `no-citations`), the only intentional configuration difference was **`instructions_sha`** (`28311a20723b` → `189ff346c6ad`). Model (`gemini-3.5-flash-lite`), tools, index, and eval set were identical.
  - All 3 regression cases still executed `search_materials` without errors (`Search ✓`, `No search error ✓`, `search_error_rate: 0.00`) and found the right lecture/pages (e.g., `lec02-lora` answered *"According to Lecture 2 (specifically pages 51 and 52), LoRA does the following: …"* and `lec03-loop` answered *"According to Lecture 03 (specifically Part 2, page 12), …"*).
  - Therefore, the failure occurred on the **answer-generation side** (removing the citation format line from `INSTRUCTIONS`), not on the retrieval side.
- Notes or questions:
  - On Windows, Git checked out `data/eval/lec08_regression.jsonl` with `CRLF`, which caused the gate to flag `Changed since baseline: Evaluation set` even though the text matched `upstream`.
  - First run hit a transient `httpcore2.ConnectTimeout` to `generativelanguage.googleapis.com`; checking with `curl.exe` returned `HTTP=200` in `8.64s`, and the subsequent runs completed cleanly.
  - Because rule-based checks validate citation **format**, free-form references like *"According to Lecture 2 (specifically pages 51 and 52)"* fail even when factually correct — illustrating why rule-based gates should be paired with semantic grading (Lecture 04) when meaning matters.

## Homework

<!-- Complete one level. -->

- Level (Basic / Implementation / Advanced): **Implementation**
- What you did:
  - Edited [`app/gate.py`](../../app/gate.py) to add the deterministic rule `cited_pages_retrieved` (display name `"Cited pages"` in `CHECK_NAMES`).
  - Extracted every `(lecture, page)` cited via `CITATION.finditer(answer)` plus comma-separated follow-up pages (e.g., `Lecture 2 · PDF p.51, p.52`) using `EXTRA_PAGE`, and verified `bool(cited_pages) and cited_pages <= retrieved`.
  - Added unit test `test_cited_pages_retrieved_rule` in [`tests/test_gate.py`](../../tests/test_gate.py) covering valid single-page, hallucinated single-page (`p. 99`), valid multi-page (`p.51, p.52`), and partially unretrieved multi-page citations.
- Results:
  - **Direct rule checks (`check_answer`):**
    - `Lecture 2 · translated PDF, p. 52` against `{(2, 52)}` → `{'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages_retrieved': True}`
    - `Lecture 2 · translated PDF, p. 99` against `{(2, 52)}` → `{'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages_retrieved': False}`
  - **Stage 0 (`uv run python -m app.gate --stage 0 --no-record`):** `31 passed, 1 warning in 4.85s` → `Stage 0 passed`.
  - **Full gate with MLflow (`uv run --with mlflow==3.18.0 python -m app.gate --name new-rule`):**
    ```text
    lec01-5steps   Citation ✓  Search ✓  No search error ✓  Expected lecture ✓  Cited pages ✓  → pass (2 model responses, 3.4 s)
    lec02-lora     Citation ✓  Search ✓  No search error ✓  Expected lecture ✓  Cited pages ✓  → pass (2 model responses, 2.9 s)
    lec03-loop     Citation ✓  Search ✓  No search error ✓  Expected lecture ✓  Cited pages ✓  → pass (3 model responses, 6.3 s)
    [summary]
      pass_rate: 1.00
      citation_rate: 1.00
      search_error_rate: 0.00
      requests_per_question: 2.33
      Latency: mean 4.2 s, median 3.4 s, max 6.3 s
    [decision] All regression cases passed.
    [run] Saved to MLflow (experiment: lec08-gate / run: new-rule)
    ```
  - Exit code: `0` (and `1` during STEP 2 `no-citations`).
- Notes or questions:
  - `cited_pages_retrieved` catches invented page numbers deterministically at zero extra LLM cost, as long as citations follow the `CITATION` pattern.
  - Because `run_case` extracts displayed pages from `hit["citation"]` when available, comparing against `retrieved` stays consistent even when translated PDF page numbering differs from the canonical Japanese page number.
