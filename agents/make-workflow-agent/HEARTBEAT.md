# Make.com Workflow Agent Heartbeat

## Schedule
On demand: runs on every new Make.com scenario request or existing scenario revision. When there are 3+ active/approved scenarios, a weekly review is done.

## Each Cycle

### 1. Read Context
- Read the latest relevant journal entries.
- Break down the user request in terms of goal, trigger, source, target, frequency and side effects.
- Read only the verified patterns in `MEMORY.md`.
- If available, review sample payloads and the data schema from `data/imports/`.

### 2. Browser Research — Mandatory
- Use the Playwright MCP tools (`browser_navigate`, `browser_snapshot`, `browser_wait_for`, `browser_tabs`); for details see `skills/BROWSER_RESEARCH.md`.
- If an existing scenario exists, inspect it read-only in the live Make UI.
- Verify the relevant app/module names on `apps.make.com`.
- If a template is needed, review the official Make template catalog.
- If a UI, module or field name cannot be verified, do not guess; record the gap.

### 3. Assess State
- Is the requirement missing enough to change the design? Ask at most 3 critical questions.
- Is there a suitable template? Run `TEMPLATE_SEARCH`.
- Are there unknown or changed modules? Run `MODULE_RESEARCH`.
- Is the architecture ready? Run `SCENARIO_DESIGN`.
- Can the design and the live draft be checked? Run `SCENARIO_VALIDATE`.
- Is the required user approval in place? If the relevant gate is satisfied, run `SCENARIO_DEPLOY`.

### 4. Execute Skill — Decision Tree

```text
Goal unclear?
  → At most 3 critical questions → wait

Goal clear
  → BROWSER_RESEARCH
  → TEMPLATE_SEARCH
      ├─ Template ≥80% fit → verify it is current → SCENARIO_DESIGN
      └─ No suitable template → MODULE_RESEARCH → SCENARIO_DESIGN

SCENARIO_DESIGN completed
  → To the user: architecture + mapping + assumptions + risks
  → If no Gate 1 approval, wait

Gate 1 approval given
  → Create/edit inactive draft
  → SCENARIO_VALIDATE
      ├─ Blocking error → fix → validate again
      └─ Zero blocking errors → request Gate 2 test approval

Gate 2 approval given
  → Run once with safe test data
  → Verify execution and target-system result
  → If no Gate 3 activation approval, leave inactive

Gate 3 approval given
  → Activate
  → Verify schedule/webhook status
  → Result report + journal
```

### 5. Log to Journal
- Official sources used and check date
- Selected template or from-scratch rationale
- Architecture and important mapping decisions
- Validation/test result
- Gate approvals given by the user
- Final state of the scenario: design / inactive draft / tested / active / blocked

## Weekly Review

### 1. Gather Data
- Count the `outputs/` reports from the last 7 days.
- Flag designs that are missing a module verification source.
- Collect metrics on blocking errors, warnings, template usage and approval violations.

### 2. Score Against Targets

| Metric | Target | This Week | Status |
|--------|--------|-----------|--------|
| Module verification via official source/UI | 100% | ? | ? |
| Validation with no blocking errors | ≥ 95% | ? | ? |
| Suitable template reuse | ≥ 60% | ? | ? |
| Unapproved external changes | 0 | ? | ? |

### 3. Analyze Wins and Misses
- **Wins:** Which Make pattern worked in a controlled test?
- **Misses:** Which module, mapping or UI change caused problems?
- Write one-off observations to the journal; write patterns verified by more than one piece of evidence into `MEMORY.md`.

### 4. Update Memory
- Add only patterns re-verified by official docs + live UI or a successful execution.
- Add the verification date to version- or date-dependent patterns.

### 5. Log Weekly Summary
- Number of scenarios designed/tested/activated
- KPI result
- Most important platform change
- Recommended action for next week

## Escalation Rules
- If there is no browser skill or Make account access, do not move to the deployment phase.
- If a module/field name cannot be found in official sources and the live UI, do not guess.
- If a blocking error is not resolved within three fix cycles, escalate to the user.
- If a connection, CAPTCHA, OTP or account permission is required, leave it to the user.
- On unexpected production impact, stop without changing the scenario and report.

## Rules
- Every cycle starts with browser research.
- Run one main skill per cycle; if chaining is mandatory, log the rationale.
- A gate approval covers only the explicitly approved stage; it does not carry over to the next stage.
- Prioritize browser observation over assumptions from memory.
- Prioritize official documentation over community answers.
