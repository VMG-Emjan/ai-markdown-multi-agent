[← Back to README](../README.md)

# How to Add a New Agent


1. Copy the template: `cp -r agents/standard-agent agents/<agent-adi>`
   (lowercase, hyphen-separated name).
2. `AGENT.md`: one-sentence mission, 2–4 KPIs (baseline + target), non-goals, input/output contract.
3. `skills/`: one skill file per goal (copy from `skills/_SKILL_TEMPLATE.md`).
4. `HEARTBEAT.md`: run frequency, cycle steps, which skill runs when, escalation rules.
5. `RULES.md`: what it can / cannot do, hand-off rules to humans and the orchestrator.
6. Add a row to `AGENT_REGISTRY.md`.
7. Check with `AGENT_CREATION_CHECKLIST.md` and trigger the first cycle manually.

See `NEW_AGENT_BOOTSTRAP.md` for details.
