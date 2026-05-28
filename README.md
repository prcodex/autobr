# autobr

> Auto-tuner for `m3xabr-core`'s expertise prompts. Reads the evaluator log, clusters real-world failures, drafts minimal additive rules, replays them against a regression set, opens a PR if the change measurably improves the cluster without regressing anything else.

**Status: discussion-opener.** This README is the spec. No code yet. Issues and PRs against this document are how we figure out whether the design is right before any line of Python gets written.

**Companion to:** [`prcodex/M3XABR_NEW`](https://github.com/prcodex/M3XABR_NEW). autobr does not fork m3xabr-core — it imports it as a library and operates on its expertise files as data.

---

## Why this exists

m3xabr-core was deliberately built as an **expertise-composed** agent: a small always-loaded kernel + scope filter, and 9 conditionally-loaded expertise modules (fiscal, monetary, electoral, political, market intel, etc.). The router picks 1–3 expertises per query; the per-query system prompt comes out at 2,300–6,000 tokens vs ~6,800 for the older monolithic soul.

That architecture was a bet that **small focused modules beat one big prompt** for both signal quality and maintainability. But maintenance still happens by hand: when the evaluator flags a low-scoring response, someone has to read the rubric breakdown, decide *which* expertise was at fault, draft a corrective rule, paste it into the right file, and commit. That's the loop autobr automates.

The production sibling (live M3xA) has an older equivalent — a cron that watches `#issue` reports in Telegram and surfaces patches for `#approve`/`#reject`. It works, but the architectural mismatch hurts: with a monolithic soul, every proposed edit risks regressing unrelated domains, every patch is hand-rolled Python, and there's no replay test gate. m3xabr-core's expertise composition removes those frictions — autobr is the tool that exploits them.

---

## What makes this possible (and why now)

Four properties of m3xabr-core that turn soul-tuning from a craft into a tractable engineering problem:

1. **Granular targets.** Each query records *which expertises were loaded* by the router. When the evaluator scores a response 5.2, we know — deterministically — which file(s) likely caused it. There is no "the soul scored low somewhere" ambiguity.
2. **An evaluator that already speaks the right language.** [`config/evaluator_prompt.md`](https://github.com/prcodex/M3XABR_NEW/blob/HEAD/config/evaluator_prompt.md) outputs structured 6-dim scores (grounding, citation, clarity, completeness, no_fabrication, format_compliance) + `improvement_hint` in pt-BR + a `regen_recommended` flag. The spec even explicitly says *"logar o problema para correção do soul"* when score < 5.0. Feedstock is being generated already.
3. **Small, replayable units.** Each expertise is 500–900 tokens. Swap one, replay 50 historical queries through the synthesizer + evaluator, measure the mean-score delta. Cheap enough to run on every candidate edit.
4. **Git as the audit trail.** Reversibility is free (`git revert`), every soul change is a diffable commit, PRs give human-in-the-loop approval ergonomics that don't require any custom UI.

Production M3xA has none of these cleanly. m3xabr-core has all four. That's the gap autobr fills.

---

## What this is *not*

Important upfront, because the word "fine-tune" overloads heavily:

- **Not model fine-tuning.** No LoRA, no adapters, no training data pipeline. The output is *text edits to markdown files*.
- **Not a runtime actor.** Does not sit in the request path. Does not add latency. Runs as a cron + CLI.
- **Not a fork of m3xabr-core.** Imports it as a library; operates on its repo as a checkout. m3xabr-core stays pure.
- **Not a soul *editor* (yet).** Only ADDS rules. Modifying or removing existing rules is more dangerous and intentionally out-of-scope for v1.
- **Not autonomous.** Every change goes through a PR (or a Telegram approval card). The "auto" in autobr means *the proposal and replay are automated*; the merge is not.

Calling it "auto-prompt-engineering" would be more honest than "fine-tuning," but the function it serves is the same: closing the loop between user feedback and system behavior without making a human do the proposal-drafting toil.

---

## The loop

```mermaid
flowchart TD
    EV[m3xabr-core evaluator<br/>scores every response 6-dim]
    EV -->|score < 7.0| LOG[(autobr eval_log<br/>SQLite)]

    LOG -->|weekly cron| CLU[Stage 1 — cluster<br/>group failures by<br/>expertise ∩ failure_dim<br/>N ≥ threshold]

    CLU --> PRO[Stage 2 — propose<br/>Haiku reads expertise<br/>+ N failure examples<br/>drafts 1 additive rule]

    PRO --> REP[Stage 3 — replay<br/>apply diff to working copy<br/>rerun synthesizer + evaluator<br/>on cluster + 50-query regression set]

    REP -->|cluster mean ↑ AND<br/>zero regression| PR[Stage 4 — PR<br/>open against m3xabr-core<br/>title · diff · evidence · scores]

    REP -->|fails gate| SHELF[shelved<br/>logged with reason]

    PR -->|human reviews & merges| TRIAL[Stage 5 — trial<br/>7-day monitoring window<br/>credit eval scores to merged change]

    TRIAL -->|score regression > 0.3| REV[Stage 6 — auto-revert<br/>open revert PR<br/>notify human]
    TRIAL -->|no regression| ARCH[archived as stable]

    classDef new fill:#ccfbf1,stroke:#14b8a6,stroke-width:1.5px;
    classDef ext fill:#ede9fe,stroke:#8b5cf6,stroke-width:1px;
    classDef done fill:#f3f4f6,stroke:#9ca3af;
    class EV ext;
    class CLU,PRO,REP,PR,TRIAL,REV new;
    class LOG,SHELF,ARCH done;
```

### Stage 1 — Cluster

**Input:** evaluator log entries where `score < 7.0`, with their `expertises_loaded`, `rubric_scores`, and `improvement_hint`.

**Method:** group by `(expertise, primary_failure_dim)`. For each group with ≥ N entries, embed the improvement_hints with Voyage and run k-means (k ≈ √N). Each resulting micro-cluster is a candidate problem.

**Default thresholds (configurable):**
- `min_cluster_size`: 5 (start conservative — m3xabr-core may not be high-volume)
- `lookback_window`: 7 days
- `primary_failure_dim`: the rubric dimension with the lowest score on each entry

**Output:** `clusters.json` — list of `{cluster_id, expertise, failure_dim, n_examples, representative_hints[], example_queries[5]}`.

### Stage 2 — Propose

For each cluster, Haiku is given:
- The current contents of the implicated expertise file
- The cluster's 5 representative examples (query + response excerpt + rubric_scores + improvement_hint)
- The autobr proposer system prompt (see [`config/proposer_prompt.md`](#) — to be authored)

The proposer prompt enforces strict additive discipline:
- Output exactly one new rule
- ≤ 2 lines
- Match the existing file's style (heading conventions, bullet syntax, language)
- Reference the failure mode, not the fix mechanics
- Never modify or delete existing content

**Output:** a unified diff against the expertise file + a one-line summary + the cluster_id.

### Stage 3 — Replay (the gate)

This is the load-bearing safety mechanism.

For each candidate diff:
1. Apply the diff to a working copy of the expertise file
2. Replay the m3xabr-core pipeline (synthesizer + evaluator) on:
   - The N cluster queries (must improve mean score)
   - A 50-query regression set, sampled monthly from successful queries that loaded any overlapping expertise
3. Compute:
   - `cluster_mean_delta`: mean score change on cluster queries
   - `regression_count`: queries where score dropped by > 0.3
   - `regression_severity`: max single-query drop

**Gate (configurable):** `cluster_mean_delta ≥ +0.5` AND `regression_count == 0`.

Candidates that fail are shelved with the gate values logged. Repeated failure of the same cluster is a signal that the problem isn't an additive-rule problem — surfaces to a human review queue.

### Stage 4 — PR

For green candidates, autobr opens a PR against the m3xabr-core repo:

- **Title:** `soul: <one-line summary> (cluster #<id>)`
- **Body:**
  - Cluster evidence (5 example queries with their rubric scores)
  - The candidate diff
  - Replay results table: `cluster_mean_delta`, `regression_count`, full per-query before/after scores
  - autobr's confidence (a function of cluster size, replay sample size, mean delta)
  - Revert instructions (`autobr revert <proposal_id>` or just `git revert <sha>`)
- **Labels:** `autobr-proposal`, `expertise-<name>`, `cluster-<id>`
- **Assignee:** repo owner

### Stage 5 — Trial

Once merged, autobr records `{proposal_id, commit_sha, merge_time, baseline_mean_score, trial_window_end = merge_time + 7d}`.

During the trial window, every new evaluator log entry that loaded the modified expertise is "credited" to this proposal. autobr maintains a rolling mean score for the cluster's failure dimension on this expertise.

### Stage 6 — Auto-revert (optional, default ON)

If during the trial window the rolling mean drops by > 0.3 vs `baseline_mean_score`:
- autobr opens a revert PR: `revert soul: cluster #<id> regressed (-X score over Y queries)`
- Notifies the human via the same channel (PR comment + optional Telegram ping)
- Marks the proposal as `reverted_for_regression` in history

The revert PR can be closed manually if the regression is a false alarm (e.g. coincides with a corpus shift unrelated to the rule).

---

## Repo layout (proposed)

```
autobr/
├── README.md                  ← this file (the spec, pre-code)
├── pyproject.toml
├── LICENSE
├── autobr/
│   ├── __init__.py
│   ├── cli.py                 # autobr propose | replay | apply | revert | log
│   ├── ingest.py              # tail m3xabr-core's evaluator log → autobr store
│   ├── cluster.py             # weekly clustering job
│   ├── proposer.py            # Haiku-driven candidate drafting
│   ├── replay.py              # rerun pipeline against cluster + regression set
│   ├── pr_writer.py           # gh CLI subprocess wrapper
│   ├── trial.py               # rolling-window monitoring, revert trigger
│   ├── store.py               # SQLite schema + queries
│   └── schemas.py             # cross-stage data contracts
├── config/
│   ├── proposer_prompt.md     # the Haiku system prompt for drafting rules
│   ├── thresholds.yaml        # min_cluster_size, gate values, trial window
│   └── targets.yaml           # which m3xabr-core repo + files autobr may edit
├── tests/
│   ├── test_cluster.py
│   ├── test_proposer.py
│   ├── test_replay.py
│   └── fixtures/              # canned eval logs, sample expertises
└── tools/
    ├── seed_from_m3xa_logs.py # bootstrap from production M3xA logs
    └── golden_regression.py   # sample/refresh the 50-query regression set
```

### Dependencies

- `m3xabr-core` — installed as a library (`pip install -e ../M3XABR_NEW`). autobr imports `Pipeline`, `Evaluator`, and the actor backends to do replays. **No vendor SDK imports outside the backends** — same discipline as m3xabr-core.
- `anthropic` SDK (via m3xabr-core backends) — Haiku for proposer, Sonnet for synth-replay, Haiku for eval-replay
- `voyageai` (via m3xabr-core backends) — embedding improvement_hints for clustering
- `PyYAML`, `click`, `rich` — config, CLI, console output
- `gh` CLI (subprocess) — opening PRs against m3xabr-core
- `sqlite3` (stdlib) — store

### Public CLI surface (intended)

```bash
autobr ingest                  # tail evaluator log → store (cron job)
autobr cluster                 # run weekly clustering (cron)
autobr propose [--cluster N]   # generate candidate diffs for clusters
autobr replay <proposal_id>    # rerun pipeline test, update gate decision
autobr pr <proposal_id>        # open PR for a green proposal
autobr apply <proposal_id>     # direct merge (bypasses PR — for trusted edits)
autobr revert <proposal_id>    # revert a merged proposal
autobr log [--since 30d]       # journal of proposals + their outcomes
autobr status                  # active trials, pending proposals, shelved candidates
```

---

## Cost envelope (back-of-envelope)

Sonnet replay is the dominant cost. Conservative estimate:
- 50 regression queries + ~5–10 cluster queries per proposal ≈ 60 queries
- Per query: ~3K system prompt tokens + ~500 query tokens + ~1K response = ~4.5K tokens at Sonnet pricing ($3/$15 per Mtoken)
- ≈ 270K tokens per replay run ≈ **~$1/proposal**
- Plus Haiku evaluator on the same 60 responses: ~30K tokens at $1/$5 ≈ $0.10
- Plus Haiku proposer: ~5K tokens per cluster ≈ $0.01

At 3–5 proposals/week, **~$5/week** in replay costs. Negligible.

(Numbers shift if the regression set grows or if Sonnet pricing changes. The `cost_estimate` field on each proposal makes this auditable.)

---

## Bootstrapping problem (genuine open question)

m3xabr-core is fresh. The evaluator log may be sparse for weeks. autobr needs feedstock.

**Three options worth discussing:**

1. **Synthetic golden queries.** Hand-write 100–200 high-quality pt-BR queries spanning the 9 expertises. Run them through m3xabr-core to seed the eval log. Pro: fast; con: doesn't surface real user failure modes.
2. **Replay M3xA production logs.** The live M3xA system has ~months of real Brazilian-macro queries. Adapt them to m3xabr-core's input format, replay, log. Pro: real failure modes; con: requires translating logs across two architectures.
3. **Wait for organic usage.** Defer autobr until the eval log naturally accumulates. Pro: cleanest signal; con: timeline unknown.

Default proposal: **option 2** (replay production logs) + **option 1** (small synthetic seed for coverage gaps), explicitly avoid option 3 (defeats the point of having autobr ready).

---

## Open questions for discussion

These are the design decisions worth resolving before writing code. Reply in GitHub issues or PRs against this README.

### 1. Approval surface: PR-only, Telegram-only, or both?
- **PR-only:** audit trail is immaculate, GitHub's UI does the heavy lifting, matches m3xabr-core's repo style. But requires opening a browser to approve.
- **Telegram-only:** matches existing `#approve`/`#reject` muscle memory from M3xA. But weaker audit trail, no diff view inside Telegram.
- **Both (PR canonical, Telegram notification):** PR is the source of truth; Telegram pings link to the PR with a one-line summary and approve/reject deep-links. My lean.

### 2. Auto-revert: ON by default, OFF by default, or manual-only?
- **ON:** matches the spirit of "the loop closes." Risk: a flapping signal causes thrash.
- **OFF / manual-only:** safer; but defers the whole point of trial mode.
- **ON with cooldown:** can only auto-revert once per cluster per 30 days; otherwise escalates to human. My lean.

### 3. Edit scope: additive-only forever, or eventually modify/remove?
- **Additive only:** safest, simplest, never accidentally deletes important rules. Risk: expertise files bloat over time with dead rules.
- **Add now, prune later (manual-only):** ship additive in v1, add a `autobr prune --interactive` command in v2 that surfaces rules with no triggering evidence in the last 90 days.
- **Full edit:** dangerous; needs much stronger replay gate. Out of scope for v1.

### 4. Cluster threshold floor
- m3xabr-core may be low-volume. `min_cluster_size = 5` over a 7-day window may produce zero clusters for weeks.
- Options: dynamic threshold (drop floor if zero clusters in a 30-day window, with explicit warning), or accept the silence (only act on real patterns).

### 5. Replay regression-set construction
- Sampling 50 queries from "successful" history (score ≥ 8) gives a stable baseline.
- Risk: the same 50 queries get easier over time as edits make them passable, hiding genuine regressions elsewhere.
- Mitigation: refresh 10% of the regression set monthly (rotate out and re-sample); track per-query historical scores so unexpected jumps are visible.

### 6. Multi-expertise failures
- If a query loaded `fiscal_analysis` AND `monetary_analysis` AND scored low on `citation`, both expertises are implicated. How does the cluster get assigned?
- Option A: count it toward both clusters; if both produce proposals, sequential application (apply the higher-confidence first, re-evaluate before the second).
- Option B: only count toward the expertise whose isolated topic dominates the query (use classifier output).
- Option C: punt to human; surface as "multi-expertise failure cluster" needing manual triage.

### 7. Confidence in proposals
- What goes into the autobr confidence number on each PR?
- Candidates: cluster size, mean improvement_hint cosine similarity (homogeneity), replay mean delta, regression breadth, proposal length (shorter = more confident).
- Need a transparent formula so a human reviewer can interrogate it.

### 8. Naming
- `autobr` (auto Brazil) ties strongly to the Brazil scope of m3xabr-core's current single instance.
- m3xabr-core's architecture is domain-agnostic (the docs say "this instance is locked to Brazil"). If we ever spin a US/EU sibling, `autobr` reads oddly.
- Alternatives: `autotune-prompts`, `m3x-soultuner`, `expertise-tuner`. Keep `autobr` for now; rename if/when the scope expands.

---

## What success looks like

After 3 months of autobr running:
- The 9 expertise files have collectively grown by ~20–40 lines (mostly in `fiscal_analysis`, `monetary_analysis`, `institutional_source_briefing` — the highest-traffic ones).
- Mean evaluator score on rolling 7-day window has improved by ≥ 0.5 points without any human writing a soul edit by hand.
- The `autobr log` shows a journal of ~20 proposals: most merged, a few reverted, a few shelved at the replay gate.
- Zero rules in any expertise file are there "just in case" — every line is traceable to a cluster of real user failures.

If after 3 months **none** of those things are true, autobr is dead architecture and we delete it. The deletion is also a successful outcome — it tells us the manual loop was good enough.

---

## Status & next steps

This README is the **only** artifact right now. There is no code.

The proposed sequence:
1. **Discussion phase (this README).** Issues + PRs against this document. Resolve the eight open questions above. ETA: a week or two of async back-and-forth.
2. **Skeleton + schemas + tests-first.** `autobr/schemas.py`, `tests/fixtures/` with canned eval logs, end-to-end test of the loop on fake data. No real API calls. ETA: 2 days.
3. **Stage 1 + 2 (cluster + propose).** Real Haiku calls, real m3xabr-core import. Manual replay (operator runs `autobr replay` and reads the table). ETA: 2 days.
4. **Stage 3 (replay gate).** Automated. Real Sonnet calls. Cost monitoring. ETA: 1 day.
5. **Stage 4 (PR writer).** `gh` subprocess. Templates. ETA: ½ day.
6. **Stage 5 + 6 (trial + auto-revert).** Rolling-window logic. Notifier. ETA: 1 day.
7. **Cron wiring + deployment.** Wherever m3xabr-core is deployed. ETA: ½ day.

Total ETA from green-light to first real PR opened against m3xabr-core: **~1 week of focused work** after design is settled.

---

## Why this README exists, not code

Two reasons.

**One,** the design decisions matter more than the implementation. Cluster threshold, gate strictness, edit scope, approval flow — get these wrong and the working code is wrong code. Writing the README first forces the questions into the open before they're calcified in implementation.

**Two,** autobr only makes sense if the m3xabr-core community (initially: Pedro + whoever else picks this up) agrees the loop is the right shape. A README is a cheap way to find out. A working prototype that solves the wrong problem is expensive.

If after a week of discussion the answer is "this is overengineered for the actual problem," that's a successful outcome too — we'll have learned something cheap.
