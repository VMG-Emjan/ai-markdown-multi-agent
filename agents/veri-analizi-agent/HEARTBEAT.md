# Data Analysis Agent Heartbeat

## Schedule
On demand: triggered when a human puts a new company list into `data/imports/`.
Also a weekly review (review the skill quality).

## Each Cycle

### 1. Read Context
- Is there a new unprocessed list in `data/imports/`?
- Read the latest journal entries — what was left over from the last scan, what errored?
- Read `MEMORY.md` — which sources are reliable, what pitfalls exist.

### 2. Assess State
- Is there a list to process? If not → wait / do the weekly review.
- How many companies in the list? Split it into batches (e.g. 10 at a time) — so the context does not bloat.
- If there is a half-finished batch, continue from where it left off.

### 3. Execute Skill
Decision tree:
- There is a new list in `data/imports/` → run **web-recon** (company by company).
- List empty, no pending batch → weekly review (below).
- The skill keeps failing at the same point → stop, write to the journal, ask the human.

Execution: follow the `~/.claude/skills/web-recon/SKILL.md` flow. For each company:
website → contact → AI → LinkedIn → write the row. Output is a CSV in `outputs/`.

### 4. Log to Journal
- How many companies were scanned in this cycle, how many filled/missing.
- Which companies hit a captcha/login wall (manual list).
- Next step: remaining batch / report / skill improvement proposal.

## Weekly Review

### 1. Gather Data
- Collect the week's `outputs/` CSVs.

### 2. Score Against Targets
| Metric | Target | This Week | Status |
|--------|--------|-----------|--------|
| Filled-cell rate | ≥70% | | |
| Website accuracy (spot 10) | ≥85% | | |
| AI label accuracy (spot 10) | ≥90% | | |

### 3. Analyze Wins and Misses
- **Wins:** Which source/search pattern filled the most? → MEMORY.md.
- **Misses:** Which column was left empty most often, and why? → hypothesis to MEMORY.md.

### 4. Update Memory
Add the verified pattern to the relevant section of MEMORY.md.

### 5. Skill Improvement Loop
Recurring gap/error → propose a concrete change to the `web-recon` SKILL.md:
first write the reason to the journal, then edit, and note the change in the journal.

### 6. Log Weekly Summary to Journal
- Number of companies scanned, status against targets, biggest insight, recommendation for next week.

## Monthly Review
- Trend across 4 weekly reviews: is the filled-cell rate rising?
- Do the targets need adjusting?

## Escalation Rules
- KPI falling for 2+ consecutive weeks.
- The skill systematically cannot fill a column (e.g. phone) → a new source/skill is needed.
- A captcha/login wall keeps blocking the scan.
- The list is ambiguous/broken (company names cannot be read).

## Rules
- Read the journal before acting.
- One batch per cycle — split it for context control.
- Do not fabricate data; missing = empty + reason.
- Do not do work that does not serve the goal outside web-recon.
