# Agent Registry

The master list of all agents in this workspace. When you add a new agent, add a row here.

| Agent | Folder | Goals | Skills | Heartbeat | Status |
|-------|--------|-------|--------|-----------|--------|
| standard-agent | `agents/standard-agent/` | — (template) | `_SKILL_TEMPLATE` | — | Şablon (template; used by copying) |
| podcast-agent | `examples/podcast-agent/` | Downloads >2,000/episode, Completion >65%, Guest acceptance >50%, CTA clicks >4% | RESEARCH, EPISODE_PLANNING | Weekly (Monday) | Örnek |
| n8n-workflow-agent | `agents/n8n-workflow-agent/` | Validation pass ≥95%, Template reuse ≥60%, First-draft approval ≥70% | TEMPLATE_SEARCH, NODE_RESEARCH, WORKFLOW_DESIGN, WORKFLOW_VALIDATE, WORKFLOW_DEPLOY | On demand | Örnek |
| make-workflow-agent | `agents/make-workflow-agent/` | Module verification 100%, Validation pass ≥95%, Template reuse ≥60%, Unapproved external changes 0 | BROWSER_RESEARCH, CANVAS_AUTOMATION, TEMPLATE_SEARCH, MODULE_RESEARCH, SCENARIO_DESIGN, SCENARIO_VALIDATE, SCENARIO_DEPLOY | On demand | Örnek (browser only + approval gates) |
| site-analitik-agent | `agents/site-analitik-agent/` | Ad CTR 5%+, Section time 120s+, Tab abandonment <40% | CLICK_ANALYSIS, AD_PERFORMANCE, SECTION_TIME, VISIBILITY_ANALYSIS, WEEKLY_REPORT | Daily (after JSON export) | Örnek (fictional "Örnek Mağaza" site) |
| veri-analizi-agent | `agents/veri-analizi-agent/` | Filled cells ≥70%, Website accuracy ≥85%, AI label accuracy ≥90% | WEB_RECON | On demand + weekly review | Örnek |
| rag-eval-agent | `agents/rag-eval-agent/` | Reranked Recall@5 ≥0.80, MRR@10 ≥0.70, Abstention accuracy ≥0.80, trace_id 100% | INGEST, QUERY, EVALUATE, OBSERVE | On demand | Draft (the evaluation lab code is not in this repository) |

## Row Format

```
| [agent-adı] | agents/[agent-adı]/ | [Ölçülebilir hedefler] | [Skill listesi] | [Döngü sıklığı] | [Durum] |
```

Status values: `Şablon` (template), `Örnek` (example), `Draft`, `Active`, `Kapatıldı` (closed).
