[← Back to README](../README.md)

# What Does It Do?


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
