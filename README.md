<div align="center">

<img src="docs/assets/logo.svg" alt="Markdown Multi-Agent System logo" width="120">

# Markdown Multi-Agent System

**A multi-agent framework you can read: every agent is a Markdown file.**

A local-first multi-agent framework defined entirely in Markdown files.<br />
It needs no code, database or server; the agents are read and run by an AI coding assistant (e.g. Claude Code).

[![Markdown](https://img.shields.io/badge/built%20with-Markdown-000000?style=flat-square&logo=markdown&logoColor=white)](CONVENTIONS.md)
[![Agents](https://img.shields.io/badge/agents-1%20template%20%2B%205%20examples-4493f8?style=flat-square)](AGENT_REGISTRY.md)
[![Runtime](https://img.shields.io/badge/runtime-Claude%20Code-d97757?style=flat-square)](docs/what-does-it-do.md)
[![Approval](https://img.shields.io/badge/outward%20actions-human%20approval-f4c430?style=flat-square)](docs/security-notes.md)

<sub>**English** · [Türkçe sürüm (Releases)](https://github.com/VMG-Emjan/ai-markdown-multi-agent/releases/tag/turkce) · *A Turkish-language edition is available under Releases.*</sub>

<a href="#get-started"><img alt="Get started" src="https://img.shields.io/badge/Get%20started-4493F8?style=for-the-badge" height="40"></a> <a href="docs/how-to-add-a-new-agent.md"><img alt="Add an agent" src="https://img.shields.io/badge/Add%20an%20agent-24292f?style=for-the-badge" height="40"></a> <a href="docs/security-notes.md"><img alt="Security notes" src="https://img.shields.io/badge/Security%20notes-24292f?style=for-the-badge" height="40"></a>

<br />

<img src="docs/assets/hero.svg" alt="The human sets priorities for the orchestrator, which runs agents on a heartbeat; agents write to journal/, which every agent reads." width="1000" />

<sub>Human → orchestrator → agents → outputs, with `journal/` as the shared memory.</sub>

<img src="docs/assets/readme/screen-tree.jpg" alt="Real tree listing of this repository: agents, examples, journal, knowledge, orchestrator and templates folders." width="800" />

<sub>Real output of a tree listing of this repository (depth 2).</sub>

</div>

## What Markdown Multi-Agent System does

Each agent focuses on a single job, has measurable KPIs and runs in scheduled cycles (heartbeat).
Agents do not talk to each other directly; they write to and read from the `journal/` folder.
Each cycle has four steps: **read context → assess the situation → run a skill → write to the journal.**

| Agent | What it is |
|---|---|
| [`standard-agent`](agents/standard-agent) | Blank template (AGENT, HEARTBEAT, RULES, skills/) |
| [`n8n-workflow-agent`](agents/n8n-workflow-agent) | Example: n8n workflow design/validation |
| [`make-workflow-agent`](agents/make-workflow-agent) | Example: Make.com scenario design (approval-gated) |
| [`site-analitik-agent`](agents/site-analitik-agent) | Example: behavior analysis of a fictional website |
| [`veri-analizi-agent`](agents/veri-analizi-agent) | Example: company list enrichment |
| [`rag-eval-agent`](agents/rag-eval-agent) | Example: RAG evaluation agent definition (draft) |
| [`examples/podcast-agent`](examples/podcast-agent) | Fully filled-in end-to-end example agent |

## Get started

```bash
git clone https://github.com/VMG-Emjan/ai-markdown-multi-agent.git
cd ai-markdown-multi-agent
cp -r agents/standard-agent agents/<agent-adi>
```

Fill in `AGENT.md`, `skills/`, `HEARTBEAT.md` and `RULES.md`, add a row to `AGENT_REGISTRY.md`, then open the
folder in Claude Code and trigger the first cycle manually. All seven steps: [How to Add a New Agent](docs/how-to-add-a-new-agent.md).

## Showcases

### A finished agent: podcast-agent

<img src="docs/assets/readme/podcast.svg" alt="podcast-agent has AGENT, HEARTBEAT, RULES and two skills; its four KPIs each have a baseline and a target." width="800" />

<img src="docs/assets/readme/screen-podcast-agent.jpg" alt="The first lines of examples/podcast-agent/AGENT.md with the mission, the KPI table and the skill table." width="800" />

<sub>The real file `examples/podcast-agent/AGENT.md` (first 46 lines).</sub>

### Add a new agent

<img src="docs/assets/readme/new-agent.svg" alt="Copy standard-agent, then fill in AGENT, skills, HEARTBEAT, RULES, the registry row and the checklist." width="800" />

<img src="docs/assets/readme/screen-new-agent.jpg" alt="Terminal: the standard-agent folder copied to agents/demo-agent and listed, followed by the head of its AGENT.md." width="800" />

<sub>Real output of step 1, run in a scratch copy of `agents/` (nothing in the repository changed).</sub>

### Shared memory through the journal

<img src="docs/assets/readme/journal.svg" alt="An agent writes an entry under journal/entries from the journal template; every agent reads the journal at the start of its cycle." width="800" />

<img src="docs/assets/readme/screen-journal.jpg" alt="The journal entry template with date, source, tags, what happened, why it matters, action items and related links." width="800" />

<sub>The real file `templates/JOURNAL_ENTRY.md`. `journal/entries/` ships empty.</sub>

## How it works

The four pillars: **specific goals** (at least 2 KPIs per agent), **focused skills** (each serves a goal),
**heartbeat** (a predictable cycle) and **shared memory** (`journal/`). The orchestrator
([`orchestrator/`](orchestrator)) holds identity and priorities. Details: [What Does It Do?](docs/what-does-it-do.md) ·
[Folder Structure](docs/folder-structure.md).

## Quality

- 6 agent folders under `agents/` plus 1 complete example (counted).
- Every agent has `AGENT.md`, `HEARTBEAT.md`, `RULES.md` and a `skills/` folder (see the tree above).
- No CI and no automated tests: the agents are Markdown instructions.

## Known limitations

- Agents run only inside an AI coding assistant; nothing runs on its own schedule unless you trigger or schedule it.
- `knowledge/` files are blank templates and `journal/entries/` is empty; you fill them for your project.
- `rag-eval-agent` is a draft definition.

## Documentation

| Page | Contents |
|---|---|
| [What Does It Do?](docs/what-does-it-do.md) | The flow, the cycle and the four pillars |
| [Folder Structure](docs/folder-structure.md) | The full tree |
| [How to Add a New Agent](docs/how-to-add-a-new-agent.md) | Seven steps |
| [Security Notes](docs/security-notes.md) | Approvals, secrets, knowledge files |
