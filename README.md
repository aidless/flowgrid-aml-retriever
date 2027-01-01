# flowgrid-aml-retriever

[![CI](https://github.com/aidless/flowgrid-aml-retriever/actions/workflows/checks.yml/badge.svg)](https://github.com/aidless/flowgrid-aml-retriever/actions/workflows/checks.yml)

> Repository: `flowgrid-aml-retriever` · service name: `just-agent` · package `1.1.0` · HTTP banner `aml-retriever/1.1`.

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[中文说明](README.zh-CN.md) · [API contract](docs/API_CONTRACT.md) ·
[Evaluation methodology](docs/EVAL.md) · [Failure modes](docs/FAILURE_MODES.md) ·
[Data lifecycle](docs/DATA_LIFECYCLE.md)

## STATUS: WORK-IN-PROGRESS — not A yet

Submitted to the Agent Memory Leaderboard (Text Memory · Open-source / Academic Methods) as a first-time entry. There is no official score. This file will not invent one. Local synthetic Recall and MRR are not that score.

Still open:

- No official leaderboard score. The entry is unscored.
- LoCoMo-style and DeepSeek notes below cite datasets that are not in this clone. `scripts/run_eval.py` does not reproduce them.
- Current `DEFAULT_FLAGS` enable `ebbinghaus_decay` and `consolidation_dedup`. The historical L12 row in the table below was not measured with that flag set.

## Problem

just-agent guarantees a synchronous Add (the write is stored and searchable before success) and a Search that returns ranked source evidence for exactly one `user_id`.
It does not generate an answer, does not delete older evidence when a fact changes, and has no official Agent Memory Leaderboard score.
The tests lock that contract; other numbers in this repository are development evidence only.

## Offline demo (no server)

No API key and no third-party package. The database stays in memory. This path does not start HTTP.

```bash
git clone https://github.com/aidless/flowgrid-aml-retriever.git
cd flowgrid-aml-retriever
python3 examples/demo_add_search.py
```

![Add/Search terminal demo](docs/assets/demo.gif)

The demo adds three messages, prints two searches, and checks that a second user gets zero hits.

## Tests and CI

pytest collects 264 tests in `tests/` (unittest discover reports Ran 260 when the four Ollama tests are a class-level skip).

- [`.github/workflows/checks.yml`](.github/workflows/checks.yml) — Python 3.10 and 3.12. First `python -m unittest discover -s tests` (no extra packages), then `python -m pytest tests`.
- [`.github/workflows/ci.yml`](.github/workflows/ci.yml) — Python 3.12, `python -m pytest tests`, a mutation control that must fail on a corrupted test file, and gitleaks.

```bash
python3 examples/demo_add_search.py
python3 -m unittest discover -s tests
python3 -m pytest tests -q
./scripts/run_tests.sh
```

`./scripts/run_tests.sh` is the environment check, the unit suite, a CLI self-check, and 31 HTTP smoke checks. It does not run the ablation unless you pass `--with-eval`. Pytest is optional for a fresh clone; the demo and unittest need only the standard library and SQLite FTS5. `pytest.ini` sets `testpaths = tests` so `examples/test_*.py` are not part of the count.

## HTTP server (separate path)

Python 3.10 or newer (the checks workflow runs 3.10 and 3.12) with SQLite FTS5. No `pip install` for the server itself.

```bash
./scripts/serve.sh
```

The process listens on `127.0.0.1:8080` and uses `./aml.db`. Contract checks against a throwaway server:

```bash
python3 scripts/smoke_api.py
```

### Add a memory

```bash
curl -sS http://127.0.0.1:8080/add \
  -H 'Content-Type: application/json' \
  -d '{
    "request_id": "req-1",
    "user_id": "user-1",
    "session_id": "session-1",
    "messages": [
      {
        "role": "user",
        "timestamp": 1785945600000,
        "content": "The launch date moved to August 14, 2026."
      }
    ]
  }'
```

Successful `Add` responses are returned only after the memory is durable and
searchable:

```json
{
  "success": true,
  "request_id": "req-1",
  "user_id": "user-1",
  "session_id": "session-1"
}
```

### Search for evidence

```bash
curl -sS http://127.0.0.1:8080/search \
  -H 'Content-Type: application/json' \
  -d '{
    "query": "When is the launch?",
    "user_id": "user-1",
    "top_k": 10
  }'
```

```json
{
  "data": [
    {
      "id": "...",
      "content": "The launch date moved to August 14, 2026.",
      "score": 12.34,
      "created_at": "2026-08-05T16:00:00Z",
      "view": "message",
      "source_message_ids": ["..."],
      "evidence_flags": ["lexical"]
    }
  ]
}
```

`score` in the sample is a response-shape placeholder, not a measured result. `view`, `source_message_ids`, and `evidence_flags` provide optional provenance.
Set `AML_INCLUDE_PROVENANCE=0` to omit them.

## What it does

- Synchronously persists each `Add` request before returning success.
- Makes newly added memories immediately searchable.
- Enforces strict retrieval isolation by `user_id`.
- Replays duplicate `(request_id, user_id)` writes idempotently.
- Preserves every original message and links derived views back to source IDs.
- Combines SQLite FTS5, Chinese character n-grams, exact entities, numbers,
  dates, temporal signals, adjacency, reciprocal-rank fusion, and deduplication.
- Applies guarded temporal supersession as a soft ranking signal; older evidence
  remains stored and retrievable.
- Falls back to content/anchor-derived event times when a message has no
  timestamp (`temporal_fallback`), and prefixes returned evidence with a
  day-level event date when the query has temporal context
  (`content_timestamp_prefix`, gated by `has_temporal_context`) so the answer
  model can use it on temporal questions without altering stored text.
- Runs with Python's standard library and SQLite FTS5, with no third-party
  Python package in the default path.

## Architecture

```text
HTTP Add/Search
      │
      ▼
Contract validation and field mapping
      │
      ▼
Memory service
  ├─ user isolation
  ├─ idempotency
  └─ deletion lifecycle
      │
      ▼
Evidence retriever
  ├─ original messages
  ├─ sliding windows
  ├─ session segments
  ├─ FTS5 and deterministic features
  └─ fusion, temporal reranking, provenance, deduplication
      │
      ▼
Ranked source evidence — no answer generation
```

The HTTP wrapper is intentionally separate from the retrieval engine. Protocol
changes remain in `api.py` and `server.py`; storage and ranking stay independently
testable.

## Docker

```bash
docker build -t flowgrid-aml-retriever:local .

# Verify FTS5 and the full test suite inside the image
docker run --rm flowgrid-aml-retriever:local \
  python -c "import sqlite3; sqlite3.connect(':memory:').execute('create virtual table t using fts5(x)'); print('FTS5 OK')"
docker run --rm flowgrid-aml-retriever:local \
  python -m unittest discover -s tests
docker run --rm flowgrid-aml-retriever:local \
  python scripts/smoke_api.py

# Persistent service
docker run --rm -p 8080:8080 \
  -v "$PWD/data:/data" \
  -e AML_DB_PATH=/data/aml.db \
  flowgrid-aml-retriever:local
```

The container runs as a non-root user and exposes an unauthenticated `/health`
endpoint. Bearer, Token, and `X-Api-Key` authentication are available for Add,
Search, statistics, and deletion endpoints.

## Retrieval pipeline

1. **Persist original evidence.** Messages are stored unchanged, with stable
   IDs and request-level idempotency.
2. **Build multiple views.** Message, sliding-window, and session-segment views
   provide different recall surfaces without replacing the source messages.
3. **Generate candidates.** FTS5 retrieval uses Latin tokens, numbers, dates,
   and Chinese unigrams/bigrams; optional answer choices can contribute query
   terms.
4. **Score deterministic signals.** Exact substrings, token coverage, entities,
   numbers, dates, recency, and neighboring context contribute independent
   evidence.
5. **Handle updates conservatively.** A newer near-duplicate receives a soft
   boost only when the query is temporal and explicit update language is
   present. The earlier evidence is demoted, never deleted.
6. **Fuse and deduplicate.** Weighted reciprocal-rank fusion combines lexical
   and feature ranks before deterministic tie-breaking.

All ranking controls live in `RetrieverConfig` and can be disabled independently
for ablation.

## What this proves — and what it does not

**This repo proves (on its synthetic + local proxy evaluation):**

- The two required operations (`Add` / user-isolated `Search`) are implemented and
  **deterministically testable**: 254 unit tests, 31 HTTP contract smoke checks, and
  a CLI end-to-end self-check all pass, with zero third-party Python dependencies on
  the default path.
- Retrieval isolation by `user_id`, request-level idempotency, and the deletion
  lifecycle hold under the shipped tests.
- The deterministic, evidence-first pipeline reaches **Recall@20 = 0.9983 (0.9948–1.0000)
  and MRR = 0.7785 (0.7427–0.8020)** on the synthetic mixed suite, and lifts
  locomo10-proxy Recall@20 from 0.8958 to 0.9014 with MRR 0.6186→0.6203 (v1.1→v1.2).
- A query-type-aware recency weight (v1.3) lifts locomo10-proxy MRR to 0.6324 and
  synthetic L9 MRR to 0.7281 with Recall unchanged — the code-level change is present
  in `config.py` / `retriever.py` and the measurement is documented in
  `aml_retriever/evaluation/harness.py`.

**This repo does *not* prove:**

- Any **official leaderboard score**. It is submitted but "has not yet received an
  official evaluation score"; every number above is development evidence.
- That the retrieval is **semantically robust**. The default path is lexical and
  deterministic; semantically distant paraphrases (especially temporal paraphrases)
  remain the documented main weakness.
- That guarded supersession **resolves truth**. It is a soft ranking signal; conflicting
  and historical evidence remains stored and retrievable by design.
- Any **horizontal scale** property. SQLite is single-node; WAL + retries + a read pool
  handle the evaluated concurrency shape only.
- That the v1.2/v1.3 **real-data gains generalize**. locomo10 is not vendored (the repo
  contains synthetic fixtures and handwritten examples only); the locomo10-proxy and
  end-to-end numbers come from an external dataset + a DeepSeek endpoint and are not
  recomputable from this repository alone.

## Reproduce the reported numbers

**Fully recomputable from this repo** (no network, no external data):

```bash
# 254 unit tests + CLI self-check + 31 HTTP smoke
./scripts/run_tests.sh

# synthetic evaluation (medium/mixed, 3 seeds) — reproduces the R@20/MRR table
python3 scripts/run_eval.py \
  --scale medium --difficulty mixed --suite classic \
  --seeds 20260806,20260807,20260808 --top-k 100
# reports land in the ignored eval_out/ (CSV + REPORT_*.md); same seed => same data
```

**Not recomputable from this repo alone** (external inputs, stated honestly):

- `locomo10.json` (1977-query real-data proxy) is **not vendored**; the R@20/R@100/MRR
  rows that reference it come from an external run and are marked development evidence.
- The end-to-end DeepSeek scores (0.6229 vs 0.5724) require a live endpoint + the
  297-item stratified sample, not shipped here.

## Evaluation

The table is a historical local run of the synthetic `classic` suite (medium, mixed, seeds 20260806–20260808, `top_k=100`) via `scripts/run_eval.py`. It is not an official score. The L11 and L12 rows match because that run did not include today's extra default flags `ebbinghaus_decay` and `consolidation_dedup`. This repository has no re-measurement of the current flag set, so the L12 row is not the current default. Limits: [docs/FAILURE_MODES.md](docs/FAILURE_MODES.md) and [docs/EVAL.md](docs/EVAL.md).

`classic`, medium, mixed difficulty, seeds 20260806–20260808, `top_k=100`:

| Configuration | Recall@20 mean (range) | Recall@100 | MRR mean (range) |
| --- | ---: | ---: | ---: |
| L5 baseline (`L5_plus_weighted_rrf`) | 0.9948 (0.9870–1.0000) | 1.0000 | 0.6728 (0.6631–0.6791) |
| L9 guarded supersession (`L9_guarded_supersession`) | 0.9948 (0.9870–1.0000) | 1.0000 | 0.6948 (0.6854–0.7004) |
| historical L11 snapshot (`L11_v12_production`) | 0.9983 (0.9948–1.0000) | 1.0000 | 0.7785 (0.7427–0.8020) |
| historical L12 snapshot, not today's flags (`L12_v13_production`) | 0.9983 (0.9948–1.0000) | 1.0000 | 0.7785 (0.7427–0.8020) |

Unverified external notes, not rerun from this clone (`locomo10.json` is not in the tree; `scripts/run_eval.py` does not produce these figures): a LoCoMo-style note says v1.2 moved Recall@20 from 0.8958 to 0.9014, Recall@100 from 0.9540 to 0.9580, and MRR from 0.6186 to 0.6203 (1977 queries, `top_k=100`). A DeepSeek note (flash answers, pro judge, 297-item sample) says 0.6229 vs 0.5724, with a later gated-prefix note of +1.35 pp on that same local sample. A further note says a code-level recency weight (plain queries 2.0 instead of 8.0) moved locomo10 MRR from 0.6203 to 0.6324 and a synthetic L9 MRR from 0.6854 to 0.7281. Treat every one of those as an unscored local note.

`preference_role_boost` was enabled briefly and then turned back off after paired same-sample checks (slices 50/100/200, bit-identical with the flag off) showed the apparent gain was sample variance. It stays off. None of this is an official score.

Reproduce a run with:

```bash
python3 scripts/run_eval.py \
  --scale medium \
  --difficulty mixed \
  --suite classic \
  --seeds 20260806,20260807,20260808 \
  --top-k 100
```

Generated reports are written to the ignored `eval_out/` directory. See
[docs/EVAL.md](docs/EVAL.md) for metric definitions, controls, known regressions,
and the full ablation history.

## Privacy and deletion

- Memory content is never written to service logs.
- Searches are scoped to exactly one `user_id`.
- `/health` and `/stats` never return memory content.
- Configuration rendering redacts authentication secrets.
- `delete-user` removes messages, views, FTS rows, request records, and session
  cursors for one user.
- `purge --yes` clears the complete database.

```bash
python3 -m aml_retriever.cli delete-user --db ./aml.db --user user-1
python3 -m aml_retriever.cli purge --db ./aml.db --yes
```

For file-backed SQLite, remove the database together with its `-wal` and `-shm`
files when destroying an instance. See [docs/DATA_LIFECYCLE.md](docs/DATA_LIFECYCLE.md).

The repository contains synthetic fixtures and handwritten examples only; it
does not contain leaderboard evaluation data.

## Known limitations

- The default retrieval path is lexical and deterministic. Semantically distant
  paraphrases, especially temporal paraphrases, remain the main weakness.
- Guarded supersession is a ranking signal, not truth resolution. Conflicting
  and historical evidence remains available by design.
- Chinese tokenization uses character unigrams and bigrams rather than a
  language model or full morphological segmenter.
- SQLite is a single-node backend. WAL mode, retries, and a read pool handle the
  evaluated concurrency shape, but the implementation is not horizontally
  distributed.
- Synthetic evaluation supports controlled comparison. It is not an official score. See [docs/FAILURE_MODES.md](docs/FAILURE_MODES.md).

## Repository layout

```text
aml_retriever/
  api.py          Add/Search contract and memory service
  server.py       HTTP transport
  retriever.py    storage, candidate generation, scoring, and reranking
  views.py        message, window, and session-segment views
  features.py     deterministic feature extraction
  config.py       configuration and ablation flags
  store.py        lexical baseline retained for regression testing
  cli.py          service, data, and self-check commands
  evaluation/     synthetic datasets, metrics, and ablation harness
scripts/
  serve.sh        local service launcher
  run_tests.sh    complete local verification
  smoke_api.py    HTTP contract smoke suite
  run_eval.py     reproducible ablation runner
  run_scan.py     parameter scan runner
docs/
  API_CONTRACT.md
  EVAL.md
  FAILURE_MODES.md
  DATA_LIFECYCLE.md
Dockerfile
config.example.json
```

## Project boundary

just-agent is an independent, self-contained leaderboard implementation focused on
deterministic, evidence-first memory retrieval. It applies ideas of provenance,
temporal state, conflict preservation, and user isolation. It provides retrieval
evidence only and does not generate final answers.

## License

Licensed under the [MIT License](LICENSE).

## 验收题库与复算

`eval/cases.jsonl` 是 20 条可执行验收题，覆盖九个模块的关键口径：`store` 分词、
`features` 索引串与意图门控（时间 / current-value / 时间上下文）、`views` 窗口起点、
`temporal_fallback` 绝对时间与分级兜底链、无年份月日锚点、`config` 默认旗标计数、
`evaluation/metrics` 分位与 Recall@k 口径、合成数据集规模、消融阶梯档数、
`api` 契约校验（含必抛 `ApiError` 的负例）、`engine` 用户隔离，以及三处文档口径
（`docs/API_CONTRACT.md` / `README.md` / `docs/EVAL.md`）。16 条 `expr` + 1 条
`raises` 都是**真调本仓库 API** 现算，期望值不是抄文档：

```bash
python3 eval/run_cases.py            # 20/20 cases passed
python3 eval/run_cases.py --save     # 顺带把结果写进 eval/run-report.json
python3 eval/run_cases.py --selftest # 篡改第一条期望值，必须变红（19/20，证明这套题会失败）
```

**数字如何复算**：`eval/run-report.json` 里每条 case 都带 `id` / `axis` / `detail`，
把 `detail` 与 `cases.jsonl` 的 `verify` 代码一起看，就能从源码复现该数字（例如
`MET-01` 的 `99.01` 就是 `metrics.percentile(list(range(1, 101)), 99)` 的返回值）；
`--save` 重跑一次即可重建整份报告，不需要手工抄数。数值比较对 int/float 留 1e-9
容差，字符串比较走 strip 后全等，其余按字面。

**失败归因**：`run_cases.py` 不只报通过率，失败时按 `axis` 汇总（例如
`store/分词: 1 条 —— STORE-01`），直接指出是哪个模块的哪个口径坏了；`--selftest`
走的就是这条路径——它把第一条改成不可能的值，必须红成 19/20，红了才说明这套题不是装饰。
