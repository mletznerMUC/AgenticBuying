# Cost control

Per-run API spend for every agent this repository runs. **Generated file — do not edit.** `scripts/cost_report.py` rewrites it from [`cost/ledger.jsonl`](cost/ledger.jsonl) after every agent run; any hand-edit is lost on the next run.

Last updated: **2026-12-16T02:32:12Z** · 190 runs recorded

## What these numbers are

Each row is one invocation of `anthropics/claude-code-action`. The figure is `total_cost_usd` from that run's own execution log — Claude Code's count of the tokens it actually used, priced at public list rates.

Three limits worth knowing before you act on a number:

1. **List price, not invoice.** Any negotiated rate makes the real bill lower. Use these to compare stages against each other, and the Anthropic Console for what was actually charged.
2. **Per stage, not per subagent.** Cost is attributable to one agent invocation. When `apply` spawns `site-reviewer`, that subagent's tokens roll into `apply`'s total. The per-model breakdown below is the only subagent signal available — a stage on Opus showing Sonnet spend is its subagents.
3. **Agents only.** The deterministic jobs — CI, the freshness check, the AdCP release watch, the refresh preflight — call no model and never appear here. That is the point of them.
4. **49 of these 190 rows were reconstructed** from GitHub Actions job logs by `scripts/backfill_cost.py`, covering runs from before the capture existed. Their costs are real — the action prints its result block to the log — but the logged form is reduced: **no token counts and no per-model breakdown**, so those cells are blank and those runs are absent from the *By model* table. Actions logs are kept 90 days, so this cannot be re-run indefinitely.

## Current month — 2026-12

**$21.3476** across 40 runs.

### By workflow

| Workflow | Runs | Unmeasured | Total | Mean/run |
| --- | --- | --- | --- | --- |
| Research Refresh | 39 | — | $21.1433 | $0.5421 |
| Claude PR Review | 1 | — | $0.2042 | $0.2042 |

### By stage

One row per agent. A refresh shard shows as `verify-0`, `verify-1`, … — they are separate invocations and are billed separately.

| Workflow | Stage | Tier | Runs | Unmeasured | Total | Mean/run |
| --- | --- | --- | --- | --- | --- | --- |
| Research Refresh | `apply` | opus | 2 | — | $17.1935 | $8.5967 |
| Research Refresh | `verify-11` | sonnet | 2 | — | $0.2874 | $0.1437 |
| Research Refresh | `verify-10` | sonnet | 2 | — | $0.2543 | $0.1272 |
| Research Refresh | `verify-8` | sonnet | 2 | — | $0.2302 | $0.1151 |
| Research Refresh | `verify-0` | sonnet | 2 | — | $0.2294 | $0.1147 |
| Research Refresh | `verify-7` | sonnet | 2 | — | $0.2294 | $0.1147 |
| Research Refresh | `verify-16` | sonnet | 2 | — | $0.2243 | $0.1121 |
| Research Refresh | `verify-4` | sonnet | 2 | — | $0.2119 | $0.1060 |
| Research Refresh | `verify-12` | sonnet | 2 | — | $0.2112 | $0.1056 |
| Research Refresh | `verify-1` | sonnet | 2 | — | $0.2078 | $0.1039 |
| Research Refresh | `verify-6` | sonnet | 2 | — | $0.2052 | $0.1026 |
| Claude PR Review | `review` | sonnet | 1 | — | $0.2042 | $0.2042 |
| Research Refresh | `verify-2` | sonnet | 2 | — | $0.2030 | $0.1015 |
| Research Refresh | `verify-5` | sonnet | 2 | — | $0.2026 | $0.1013 |
| Research Refresh | `verify-9` | sonnet | 2 | — | $0.2004 | $0.1002 |
| Research Refresh | `verify-13` | sonnet | 2 | — | $0.1998 | $0.0999 |
| Research Refresh | `verify-3` | sonnet | 2 | — | $0.1994 | $0.0997 |
| Research Refresh | `verify-15` | sonnet | 2 | — | $0.1931 | $0.0965 |
| Research Refresh | `verify-14` | sonnet | 2 | — | $0.1916 | $0.0958 |
| Research Refresh | `verify-17` | sonnet | 1 | — | $0.1099 | $0.1099 |
| Research Refresh | `verify-18` | sonnet | 1 | — | $0.0857 | $0.0857 |
| Research Refresh | `verify-19` | sonnet | 1 | — | $0.0734 | $0.0734 |

### By model

From each run's per-model breakdown. Spend attributed to a model the stage was not configured with is subagent spend.

| Model | Cost | Input tokens | Output tokens |
| --- | --- | --- | --- |
| `claude-opus-5-5` | $17.1928 | 8,822 | 337,662 |
| `claude-sonnet-5-5` | $3.7865 | 488 | 142,860 |
| `claude-haiku-5-5` | $0.3682 | 2,727,022 | 191,056 |

## By month

| Month | Runs | Unmeasured | Total | Largest workflow |
| --- | --- | --- | --- | --- |
| 2026-12 | 40 | — | $21.3476 | Research Refresh |
| 2026-11 | 28 | — | $18.9842 | Research Refresh |
| 2026-10 | 32 | — | $25.3795 | Research Refresh |
| 2026-09 | 33 | — | $47.6272 | Research Refresh |
| 2026-08 | 57 | — | $83.6310 | Research Refresh |

## Recent runs (last 25)

| When (UTC) | Workflow | Stage | Tier | Cost | Turns | Tokens |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-16 02:31 | Research Refresh | `apply` | opus | $8.8396 | 442 | 161,057 |
| 2026-12-16 02:08 | Research Refresh | `verify-18` | sonnet | $0.0857 | 14 | 3,170 |
| 2026-12-16 02:08 | Research Refresh | `verify-19` | sonnet | $0.0734 | 9 | 2,020 |
| 2026-12-16 02:07 | Research Refresh | `verify-17` | sonnet | $0.1099 | 12 | 3,856 |
| 2026-12-16 02:07 | Research Refresh | `verify-16` | sonnet | $0.1011 | 9 | 3,164 |
| 2026-12-16 02:06 | Research Refresh | `verify-15` | sonnet | $0.0861 | 7 | 2,668 |
| 2026-12-16 02:06 | Research Refresh | `verify-14` | sonnet | $0.0975 | 5 | 2,623 |
| 2026-12-16 02:06 | Research Refresh | `verify-13` | sonnet | $0.1147 | 14 | 3,951 |
| 2026-12-16 02:05 | Research Refresh | `verify-12` | sonnet | $0.1103 | 12 | 4,133 |
| 2026-12-16 02:04 | Research Refresh | `verify-11` | sonnet | $0.1852 | 17 | 5,239 |
| 2026-12-16 02:04 | Research Refresh | `verify-10` | sonnet | $0.1070 | 13 | 3,761 |
| 2026-12-16 02:03 | Research Refresh | `verify-9` | sonnet | $0.1084 | 15 | 4,133 |
| 2026-12-16 02:03 | Research Refresh | `verify-8` | sonnet | $0.1210 | 16 | 3,810 |
| 2026-12-16 02:02 | Research Refresh | `verify-7` | sonnet | $0.0927 | 10 | 3,168 |
| 2026-12-16 02:02 | Research Refresh | `verify-6` | sonnet | $0.1051 | 11 | 4,109 |
| 2026-12-16 02:01 | Research Refresh | `verify-5` | sonnet | $0.1039 | 10 | 3,971 |
| 2026-12-16 02:01 | Research Refresh | `verify-4` | sonnet | $0.1043 | 12 | 3,748 |
| 2026-12-16 02:00 | Research Refresh | `verify-3` | sonnet | $0.0989 | 14 | 3,895 |
| 2026-12-16 02:00 | Research Refresh | `verify-2` | sonnet | $0.1069 | 15 | 3,711 |
| 2026-12-16 01:59 | Research Refresh | `verify-0` | sonnet | $0.1232 | 12 | 3,813 |
| 2026-12-16 01:59 | Research Refresh | `verify-1` | sonnet | $0.1014 | 11 | 3,755 |
| 2026-12-02 01:56 | Claude PR Review | `review` | sonnet | $0.2042 | 23 | 5,936 |
| 2026-12-02 01:55 | Research Refresh | `apply` | opus | $8.3538 | 428 | 164,972 |
| 2026-12-02 01:34 | Research Refresh | `verify-16` | sonnet | $0.1232 | 12 | 3,896 |
| 2026-12-02 01:33 | Research Refresh | `verify-15` | sonnet | $0.1070 | 11 | 4,130 |

---

Ledger schema and the capture path are documented in [WORKFLOW.md](WORKFLOW.md#6-cost-control).
