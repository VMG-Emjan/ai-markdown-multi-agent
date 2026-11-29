# rag-eval-agent Heartbeat

## Schedule
On-demand (when the corpus changes materially or an eval refresh is requested).
Not a daily cron — this agent produces evidence, it does not run continuously.

## Each Cycle

### 1. Read Context
- Read recent `journal/entries/` for corpus changes (new/edited knowledge or entries).
- Read own `MEMORY.md` for confirmed retrieval/eval patterns.
- Read `rag-eval-lab/.env` capability flags (NOT secret values) via `/health`.

### 2. Assess State
- Has the corpus changed since the last ingest? → re-run INGEST (idempotent).
- Is there an eval run for the current corpus + config? → if not, run EVALUATE.
- Are traces present for the last live run? → if not, run OBSERVE.

### 3. Execute Skill (decision tree)
- Index missing or corpus changed? → **INGEST**
- Index ready, need answers/citations for spot checks? → **QUERY**
- Golden set present and index ready? → **EVALUATE** (the main evidence step)
- Need trace/latency/cost evidence? → **OBSERVE**
- Eval complete and passing? → write capability-evidence journal entry, stop.

### 4. Log to Journal
- What ran (skill, run-id), key metrics (baseline vs reranked), gate pass/fail.
- Blockers (Docker down, evaluator absent, Langfuse absent) stated honestly.
- Never claim a level the evidence doesn't support.

## Weekly Review
Not applicable while Draft. Once active: compare latest run to targets in
AGENT.md; log confirmed patterns (e.g., chunk size vs Recall) to MEMORY.md.

## Escalation Rules
- Docker daemon down → server (A) profile blocked → escalate to human.
- Evaluator/Langfuse keys needed for A → escalate to human (cost/access).
- Golden set needs human approval before A-evidence → escalate to human.
- Any metric fails its target for 2 consecutive runs → escalate with the numbers.
- A task doesn't fit INGEST/QUERY/EVALUATE/OBSERVE → escalate.

## Rules
- Always read the journal before acting.
- One skill per cycle unless INGEST must precede QUERY/EVALUATE in the same run.
- Never run a skill that doesn't serve a KPI in AGENT.md.
- Producer ≠ verifier: this agent never approves its own output.
