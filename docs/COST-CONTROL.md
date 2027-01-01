# Cost control

Per-run API spend for every agent this repository runs. **Generated file — do not edit.** `scripts/cost_report.py` rewrites it from [`cost/ledger.jsonl`](cost/ledger.jsonl) after every agent run; any hand-edit is lost on the next run.

Last updated: **2027-01-01T15:17:08Z** · 214 runs recorded

## What these numbers are

Each row is one invocation of `anthropics/claude-code-action`. The figure is `total_cost_usd` from that run's own execution log — Claude Code's count of the tokens it actually used, priced at public list rates.

Three limits worth knowing before you act on a number:

1. **List price, not invoice.** Any negotiated rate makes the real bill lower. Use these to compare stages against each other, and the Anthropic Console for what was actually charged.
2. **Per stage, not per subagent.** Cost is attributable to one agent invocation. When `apply` spawns `site-reviewer`, that subagent's tokens roll into `apply`'s total. The per-model breakdown below is the only subagent signal available — a stage on Opus showing Sonnet spend is its subagents.
3. **Agents only.** The deterministic jobs — CI, the freshness check, the AdCP release watch, the refresh preflight — call no model and never appear here. That is the point of them.
4. **49 of these 214 rows were reconstructed** from GitHub Actions job logs by `scripts/backfill_cost.py`, covering runs from before the capture existed. Their costs are real — the action prints its result block to the log — but the logged form is reduced: **no token counts and no per-model breakdown**, so those cells are blank and those runs are absent from the *By model* table. Actions logs are kept 90 days, so this cannot be re-run indefinitely.

## Current month — 2027-01

**$13.4302** across 23 runs.

### By workflow

| Workflow | Runs | Unmeasured | Total | Mean/run |
| --- | --- | --- | --- | --- |
| Research Refresh | 22 | — | $12.7576 | $0.5799 |
| Claude PR Review | 1 | — | $0.6727 | $0.6727 |

### By stage

One row per agent. A refresh shard shows as `verify-0`, `verify-1`, … — they are separate invocations and are billed separately.

| Workflow | Stage | Tier | Runs | Unmeasured | Total | Mean/run |
| --- | --- | --- | --- | --- | --- | --- |
| Research Refresh | `apply` | opus | 1 | — | $10.1224 | $10.1224 |
| Claude PR Review | `review` | sonnet | 1 | — | $0.6727 | $0.6727 |
| Research Refresh | `discover` | sonnet | 1 | — | $0.3365 | $0.3365 |
| Research Refresh | `verify-11` | sonnet | 1 | — | $0.1599 | $0.1599 |
| Research Refresh | `verify-8` | sonnet | 1 | — | $0.1428 | $0.1428 |
| Research Refresh | `verify-9` | sonnet | 1 | — | $0.1284 | $0.1284 |
| Research Refresh | `verify-16` | sonnet | 1 | — | $0.1271 | $0.1271 |
| Research Refresh | `verify-0` | sonnet | 1 | — | $0.1270 | $0.1270 |
| Research Refresh | `verify-18` | sonnet | 1 | — | $0.1263 | $0.1263 |
| Research Refresh | `verify-13` | sonnet | 1 | — | $0.1232 | $0.1232 |
| Research Refresh | `verify-14` | sonnet | 1 | — | $0.1144 | $0.1144 |
| Research Refresh | `verify-7` | sonnet | 1 | — | $0.1133 | $0.1133 |
| Research Refresh | `verify-2` | sonnet | 1 | — | $0.1123 | $0.1123 |
| Research Refresh | `verify-17` | sonnet | 1 | — | $0.1096 | $0.1096 |
| Research Refresh | `verify-15` | sonnet | 1 | — | $0.1078 | $0.1078 |
| Research Refresh | `verify-4` | sonnet | 1 | — | $0.1059 | $0.1059 |
| Research Refresh | `verify-3` | sonnet | 1 | — | $0.1052 | $0.1052 |
| Research Refresh | `verify-12` | sonnet | 1 | — | $0.1046 | $0.1046 |
| Research Refresh | `verify-1` | sonnet | 1 | — | $0.1038 | $0.1038 |
| Research Refresh | `verify-10` | sonnet | 1 | — | $0.1035 | $0.1035 |
| Research Refresh | `verify-6` | sonnet | 1 | — | $0.1010 | $0.1010 |
| Research Refresh | `verify-5` | sonnet | 1 | — | $0.1005 | $0.1005 |
| Research Refresh | `verify-19` | sonnet | 1 | — | $0.0822 | $0.0822 |

### By model

From each run's per-model breakdown. Spend attributed to a model the stage was not configured with is subagent spend.

| Model | Cost | Input tokens | Output tokens |
| --- | --- | --- | --- |
| `claude-opus-5-5` | $10.1221 | 2,436 | 171,979 |
| `claude-sonnet-5-5` | $2.9522 | 314 | 101,134 |
| `claude-haiku-5-5` | $0.3559 | 1,866,223 | 138,519 |

## By month

| Month | Runs | Unmeasured | Total | Largest workflow |
| --- | --- | --- | --- | --- |
| 2027-01 | 23 | — | $13.4302 | Research Refresh |
| 2026-12 | 41 | — | $21.4584 | Research Refresh |
| 2026-11 | 28 | — | $18.9842 | Research Refresh |
| 2026-10 | 32 | — | $25.3795 | Research Refresh |
| 2026-09 | 33 | — | $47.6272 | Research Refresh |
| 2026-08 | 57 | — | $83.6310 | Research Refresh |

## Recent runs (last 25)

| When (UTC) | Workflow | Stage | Tier | Cost | Turns | Tokens |
| --- | --- | --- | --- | --- | --- | --- |
| 2027-01-01 15:16 | Claude PR Review | `review` | sonnet | $0.6727 | 33 | 12,023 |
| 2027-01-01 15:15 | Research Refresh | `apply` | opus | $10.1224 | 425 | 165,157 |
| 2027-01-01 14:50 | Research Refresh | `discover` | sonnet | $0.3365 | 21 | 9,045 |
| 2027-01-01 14:48 | Research Refresh | `verify-18` | sonnet | $0.1263 | 18 | 4,408 |
| 2027-01-01 14:47 | Research Refresh | `verify-19` | sonnet | $0.0822 | 11 | 2,268 |
| 2027-01-01 14:46 | Research Refresh | `verify-17` | sonnet | $0.1096 | 12 | 3,898 |
| 2027-01-01 14:45 | Research Refresh | `verify-16` | sonnet | $0.1271 | 11 | 4,117 |
| 2027-01-01 14:45 | Research Refresh | `verify-15` | sonnet | $0.1078 | 7 | 3,135 |
| 2027-01-01 14:45 | Research Refresh | `verify-14` | sonnet | $0.1144 | 8 | 3,658 |
| 2027-01-01 14:44 | Research Refresh | `verify-13` | sonnet | $0.1232 | 16 | 4,602 |
| 2027-01-01 14:44 | Research Refresh | `verify-12` | sonnet | $0.1046 | 12 | 4,069 |
| 2027-01-01 14:43 | Research Refresh | `verify-11` | sonnet | $0.1599 | 17 | 5,253 |
| 2027-01-01 14:43 | Research Refresh | `verify-10` | sonnet | $0.1035 | 14 | 3,545 |
| 2027-01-01 14:42 | Research Refresh | `verify-9` | sonnet | $0.1284 | 16 | 4,616 |
| 2027-01-01 14:42 | Research Refresh | `verify-8` | sonnet | $0.1428 | 19 | 4,733 |
| 2027-01-01 14:41 | Research Refresh | `verify-7` | sonnet | $0.1133 | 15 | 3,955 |
| 2027-01-01 14:41 | Research Refresh | `verify-6` | sonnet | $0.1010 | 10 | 3,967 |
| 2027-01-01 14:40 | Research Refresh | `verify-5` | sonnet | $0.1005 | 11 | 3,755 |
| 2027-01-01 14:40 | Research Refresh | `verify-4` | sonnet | $0.1059 | 12 | 3,939 |
| 2027-01-01 14:39 | Research Refresh | `verify-2` | sonnet | $0.1123 | 16 | 4,045 |
| 2027-01-01 14:39 | Research Refresh | `verify-3` | sonnet | $0.1052 | 15 | 4,322 |
| 2027-01-01 14:38 | Research Refresh | `verify-0` | sonnet | $0.1270 | 13 | 4,093 |
| 2027-01-01 14:37 | Research Refresh | `verify-1` | sonnet | $0.1038 | 11 | 4,002 |
| 2026-12-16 02:32 | Claude PR Review | `review` | sonnet | $0.1108 | 11 | 2,137 |
| 2026-12-16 02:31 | Research Refresh | `apply` | opus | $8.8396 | 442 | 161,057 |

---

Ledger schema and the capture path are documented in [WORKFLOW.md](WORKFLOW.md#6-cost-control).
