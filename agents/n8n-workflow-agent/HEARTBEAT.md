# n8n Workflow Agent Heartbeat

## Schedule
On demand (triggered every time the user makes a new workflow request). Weekly review: on Sunday, when there are 3+ active workflows.

## Each Cycle

### 1. Read Context
- Read the latest journal entries: is there a previous workflow decision on the same topic?
- Read `MEMORY.md`: verified node configuration patterns
- Clarify the user request: trigger, data source, target system, credentials

### 2. Assess State
- Is the goal clear enough? → If not, ask clarifying questions (max 3 questions)
- Does a similar template exist? → Run TEMPLATE_SEARCH
- Is there an unknown node? → Run NODE_RESEARCH
- Is the design ready for validation? → Run WORKFLOW_VALIDATE
- Has the user given deploy approval? → Run WORKFLOW_DEPLOY

### 3. Execute Skill — Decision Tree

```
User request unclear?
  → Ask clarifying questions, put the cycle on hold

Goal clear → Run TEMPLATE_SEARCH
  ├─ Suitable template found → Configure on top of the template
  └─ No template → NODE_RESEARCH → WORKFLOW_DESIGN

Design complete → Run WORKFLOW_VALIDATE
  ├─ Errors → Fix, validate again
  └─ No errors → Present to the user, request approval

User gave approval → Run WORKFLOW_DEPLOY
  └─ Report the deploy result
```

### 4. Log to Journal
- What was done (which skill, which workflow)
- Important node configuration decisions
- Validation warnings and how they were handled
- Next step

## Weekly Review

### 1. Gather Data
- Count the workflow files from the last 7 days in the `outputs/` folder
- Flag outputs that have validation errors

### 2. Score Against Targets
| Metric | Target | This Week | Status |
|--------|--------|----------|--------|
| Validation pass rate | ≥ 95% | ? | ? |
| Template reuse rate | ≥ 60% | ? | ? |
| First-draft approval | ≥ 70% | ? | ? |

### 3. Analyze Wins and Misses
- **Wins:** Which node pattern worked without problems? Add it to MEMORY.md.
- **Misses:** Which validation error recurred? Record it as an anti-pattern.

### 4. Update Memory
Add verified patterns to the relevant sections of MEMORY.md.

### 5. Log Weekly Summary to Journal
- Number of workflows designed
- Performance against KPI targets
- The most important learning of the week
- Recommendation for next week

## Escalation Rules
- If a validation error is not fixed after more than 3 iterations → Escalate to the user
- If the user's workflow goal is inconsistent or contradictory → Request clarification
- A requirement that cannot be solved with the known MCP tools → Notify the user, suggest an alternative
- Unexpected state on the live instance (e.g. a conflicting workflow name) → Do not proceed without approval

## Rules
- Start every cycle with `tools_documentation()` or the MCP tools
- Do not guess node schemas from memory; use `search_nodes` or `get_node`
- The deployment step never runs without user approval
- Credentials and secrets are not written to any output file
- Run one main skill per cycle; if more than one, log the reason
