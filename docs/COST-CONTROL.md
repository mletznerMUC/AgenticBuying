# Cost control

Per-run API spend for every agent this repository runs. **Generated file — do not edit.** `scripts/cost_report.py` rewrites it from [`cost/ledger.jsonl`](cost/ledger.jsonl) after every agent run; any hand-edit is lost on the next run.

Last updated: **2026-12-02T01:56:46Z** · 169 runs recorded

## What these numbers are

Each row is one invocation of `anthropics/claude-code-action`. The figure is `total_cost_usd` from that run's own execution log — Claude Code's count of the tokens it actually used, priced at public list rates.

Three limits worth knowing before you act on a number:

1. **List price, not invoice.** Any negotiated rate makes the real bill lower. Use these to compare stages against each other, and the Anthropic Console for what was actually charged.
2. **Per stage, not per subagent.** Cost is attributable to one agent invocation. When `apply` spawns `site-reviewer`, that subagent's tokens roll into `apply`'s total. The per-model breakdown below is the only subagent signal available — a stage on Opus showing Sonnet spend is its subagents.
3. **Agents only.** The deterministic jobs — CI, the freshness check, the AdCP release watch, the refresh preflight — call no model and never appear here. That is the point of them.
4. **49 of these 169 rows were reconstructed** from GitHub Actions job logs by `scripts/backfill_cost.py`, covering runs from before the capture existed. Their costs are real — the action prints its result block to the log — but the logged form is reduced: **no token counts and no per-model breakdown**, so those cells are blank and those runs are absent from the *By model* table. Actions logs are kept 90 days, so this cannot be re-run indefinitely.

## Current month — 2026-12

**$10.3713** across 19 runs.

### By workflow

| Workflow | Runs | Unmeasured | Total | Mean/run |
| --- | --- | --- | --- | --- |
| Research Refresh | 18 | — | $10.1671 | $0.5648 |
| Claude PR Review | 1 | — | $0.2042 | $0.2042 |

### By stage

One row per agent. A refresh shard shows as `verify-0`, `verify-1`, … — they are separate invocations and are billed separately.

| Workflow | Stage | Tier | Runs | Unmeasured | Total | Mean/run |
| --- | --- | --- | --- | --- | --- | --- |
| Research Refresh | `apply` | opus | 1 | — | $8.3538 | $8.3538 |
| Claude PR Review | `review` | sonnet | 1 | — | $0.2042 | $0.2042 |
| Research Refresh | `verify-10` | sonnet | 1 | — | $0.1474 | $0.1474 |
| Research Refresh | `verify-7` | sonnet | 1 | — | $0.1367 | $0.1367 |
| Research Refresh | `verify-16` | sonnet | 1 | — | $0.1232 | $0.1232 |
| Research Refresh | `verify-8` | sonnet | 1 | — | $0.1092 | $0.1092 |
| Research Refresh | `verify-4` | sonnet | 1 | — | $0.1077 | $0.1077 |
| Research Refresh | `verify-15` | sonnet | 1 | — | $0.1070 | $0.1070 |
| Research Refresh | `verify-1` | sonnet | 1 | — | $0.1064 | $0.1064 |
| Research Refresh | `verify-0` | sonnet | 1 | — | $0.1062 | $0.1062 |
| Research Refresh | `verify-11` | sonnet | 1 | — | $0.1022 | $0.1022 |
| Research Refresh | `verify-12` | sonnet | 1 | — | $0.1009 | $0.1009 |
| Research Refresh | `verify-3` | sonnet | 1 | — | $0.1004 | $0.1004 |
| Research Refresh | `verify-6` | sonnet | 1 | — | $0.1001 | $0.1001 |
| Research Refresh | `verify-5` | sonnet | 1 | — | $0.0987 | $0.0987 |
| Research Refresh | `verify-2` | sonnet | 1 | — | $0.0960 | $0.0960 |
| Research Refresh | `verify-14` | sonnet | 1 | — | $0.0941 | $0.0941 |
| Research Refresh | `verify-9` | sonnet | 1 | — | $0.0921 | $0.0921 |
| Research Refresh | `verify-13` | sonnet | 1 | — | $0.0852 | $0.0852 |

### By model

From each run's per-model breakdown. Spend attributed to a model the stage was not configured with is subagent spend.

| Model | Cost | Input tokens | Output tokens |
| --- | --- | --- | --- |
| `claude-opus-5-5` | $8.3535 | 6,479 | 170,322 |
| `claude-sonnet-5-5` | $1.8432 | 240 | 70,410 |
| `claude-haiku-5-5` | $0.1746 | 1,302,371 | 88,696 |

## By month

| Month | Runs | Unmeasured | Total | Largest workflow |
| --- | --- | --- | --- | --- |
| 2026-12 | 19 | — | $10.3713 | Research Refresh |
| 2026-11 | 28 | — | $18.9842 | Research Refresh |
| 2026-10 | 32 | — | $25.3795 | Research Refresh |
| 2026-09 | 33 | — | $47.6272 | Research Refresh |
| 2026-08 | 57 | — | $83.6310 | Research Refresh |

## Recent runs (last 25)

| When (UTC) | Workflow | Stage | Tier | Cost | Turns | Tokens |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-02 01:56 | Claude PR Review | `review` | sonnet | $0.2042 | 23 | 5,936 |
| 2026-12-02 01:55 | Research Refresh | `apply` | opus | $8.3538 | 428 | 164,972 |
| 2026-12-02 01:34 | Research Refresh | `verify-16` | sonnet | $0.1232 | 12 | 3,896 |
| 2026-12-02 01:33 | Research Refresh | `verify-15` | sonnet | $0.1070 | 11 | 4,130 |
| 2026-12-02 01:33 | Research Refresh | `verify-14` | sonnet | $0.0941 | 8 | 2,958 |
| 2026-12-02 01:32 | Research Refresh | `verify-12` | sonnet | $0.1009 | 10 | 3,768 |
| 2026-12-02 01:32 | Research Refresh | `verify-13` | sonnet | $0.0852 | 6 | 2,385 |
| 2026-12-02 01:31 | Research Refresh | `verify-10` | sonnet | $0.1474 | 18 | 5,131 |
| 2026-12-02 01:31 | Research Refresh | `verify-11` | sonnet | $0.1022 | 13 | 3,722 |
| 2026-12-02 01:30 | Research Refresh | `verify-8` | sonnet | $0.1092 | 14 | 4,236 |
| 2026-12-02 01:30 | Research Refresh | `verify-9` | sonnet | $0.0921 | 12 | 3,146 |
| 2026-12-02 01:29 | Research Refresh | `verify-7` | sonnet | $0.1367 | 19 | 5,356 |
| 2026-12-02 01:29 | Research Refresh | `verify-6` | sonnet | $0.1001 | 11 | 3,688 |
| 2026-12-02 01:28 | Research Refresh | `verify-5` | sonnet | $0.0987 | 11 | 3,573 |
| 2026-12-02 01:28 | Research Refresh | `verify-4` | sonnet | $0.1077 | 13 | 4,188 |
| 2026-12-02 01:27 | Research Refresh | `verify-3` | sonnet | $0.1004 | 11 | 3,695 |
| 2026-12-02 01:27 | Research Refresh | `verify-2` | sonnet | $0.0960 | 13 | 3,333 |
| 2026-12-02 01:26 | Research Refresh | `verify-0` | sonnet | $0.1062 | 10 | 3,520 |
| 2026-12-02 01:26 | Research Refresh | `verify-1` | sonnet | $0.1064 | 11 | 3,989 |
| 2026-11-15 13:43 | Claude PR Review | `review` | sonnet | $0.1406 | 15 | 3,097 |
| 2026-11-15 13:42 | Research Refresh | `apply` | opus | $3.6928 | 177 | 53,868 |
| 2026-11-15 13:34 | Research Refresh | `verify-2` | sonnet | $0.1055 | 12 | 3,662 |
| 2026-11-15 13:34 | Research Refresh | `verify-3` | sonnet | $0.0581 | 7 | 1,470 |
| 2026-11-15 13:33 | Research Refresh | `verify-1` | sonnet | $0.1252 | 15 | 3,960 |
| 2026-11-15 13:33 | Research Refresh | `verify-0` | sonnet | $0.0911 | 8 | 3,054 |

---

Ledger schema and the capture path are documented in [WORKFLOW.md](WORKFLOW.md#6-cost-control).
