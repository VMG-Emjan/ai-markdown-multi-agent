# Markdown Multi-Agent System

> 🇹🇷 **Türkçe sürüm:** Bu projenin Türkçe belgeli hâli [Releases → Türkçe sürüm](https://github.com/VMG-Emjan/ai-markdown-multi-agent/releases/tag/turkce) altında. *(A Turkish-language edition is available under Releases.)*

A local-first multi-agent framework defined entirely in Markdown files.
It needs no code, database or server; the agents are read and run by an AI coding assistant
(e.g. Claude Code).

## What Does It Do?

Each agent focuses on a single job, has measurable KPIs and runs in scheduled cycles
(heartbeat). Agents do not talk to each other directly; they write to and read from the
`journal/` folder, which serves as shared memory.

```
Human --> Orchestrator --> Agents --> Outputs
                              |
                              v
                     Journal (shared memory)
```

Each cycle has four steps: **read context → assess the situation → run a skill → write to the journal.**

The four pillars of the architecture:

1. **Specific goals** — every agent has at least 2 measurable KPIs.
2. **Focused skills** — every skill serves a goal; a skill that does not is deleted.
3. **Heartbeat** — a defined, predictable work cycle.
4. **Shared memory** — information flows between agents through `journal/`.

## Folder Structure

```
.
├── README.md
├── CONVENTIONS.md             Naming and structure rules
├── AGENT_REGISTRY.md          List of all agents
├── NEW_AGENT_BOOTSTRAP.md     Guide to creating a new agent
├── AGENT_CREATION_CHECKLIST.md Pre-activation checklist
│
├── agents/
│   ├── standard-agent/        Blank template (AGENT, HEARTBEAT, RULES, skills/)
│   ├── n8n-workflow-agent/    Example: n8n workflow design/validation
│   ├── make-workflow-agent/   Example: Make.com scenario design (approval-gated)
│   ├── site-analitik-agent/   Example: behavior analysis of a fictional website
│   ├── veri-analizi-agent/    Example: company list enrichment
│   └── rag-eval-agent/        Example: RAG evaluation agent definition (draft)
│
├── examples/podcast-agent/    Fully filled-in end-to-end example agent
├── knowledge/                 Static reference (brand, strategy, target audience) — blank template
├── journal/entries/           Living memory (YYYY-MM-DD_HHMM.md) — empty
├── orchestrator/              Coordination layer
└── templates/                 Journal, task and weekly review templates
```

The `MEMORY.md`, `outputs/` and `data/imports/` files created in agent folders at runtime
are not included in the repository (`.gitignore`).

## How to Add a New Agent

1. Copy the template: `cp -r agents/standard-agent agents/<agent-adi>`
   (lowercase, hyphen-separated name).
2. `AGENT.md`: one-sentence mission, 2–4 KPIs (baseline + target), non-goals, input/output contract.
3. `skills/`: one skill file per goal (copy from `skills/_SKILL_TEMPLATE.md`).
4. `HEARTBEAT.md`: run frequency, cycle steps, which skill runs when, escalation rules.
5. `RULES.md`: what it can / cannot do, hand-off rules to humans and the orchestrator.
6. Add a row to `AGENT_REGISTRY.md`.
7. Check with `AGENT_CREATION_CHECKLIST.md` and trigger the first cycle manually.

See `NEW_AGENT_BOOTSTRAP.md` for details.

## Security Notes

- Agents take outward-facing actions (email, publishing, deploy) only with explicit human approval.
- API keys, tokens or passwords are never written to any Markdown file; if needed,
  copy `.env.example` to `.env` and fill it in locally.
- Agents do not modify `knowledge/` files directly; they write their suggestions to the journal.
