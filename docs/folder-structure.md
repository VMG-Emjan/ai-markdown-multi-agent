[← Back to README](../README.md)

# Folder Structure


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
