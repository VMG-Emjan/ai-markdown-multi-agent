# Agent Registry

Bu çalışma alanındaki tüm agent'ların ana listesi. Yeni agent eklediğinde buraya bir satır ekle.

| Agent | Folder | Goals | Skills | Heartbeat | Status |
|-------|--------|-------|--------|-----------|--------|
| standard-agent | `agents/standard-agent/` | — (şablon) | `_SKILL_TEMPLATE` | — | Şablon (kopyalanarak kullanılır) |
| podcast-agent | `examples/podcast-agent/` | İndirme >2.000/bölüm, Tamamlama >%65, Konuk kabul >%50, CTA tıklama >%4 | RESEARCH, EPISODE_PLANNING | Haftalık (Pazartesi) | Örnek |
| n8n-workflow-agent | `agents/n8n-workflow-agent/` | Validation pass ≥%95, Template reuse ≥%60, İlk taslak onayı ≥%70 | TEMPLATE_SEARCH, NODE_RESEARCH, WORKFLOW_DESIGN, WORKFLOW_VALIDATE, WORKFLOW_DEPLOY | Talep bazlı | Örnek |
| make-workflow-agent | `agents/make-workflow-agent/` | Modül doğrulama %100, Validation pass ≥%95, Template reuse ≥%60, Onaysız dış değişiklik 0 | BROWSER_RESEARCH, CANVAS_AUTOMATION, TEMPLATE_SEARCH, MODULE_RESEARCH, SCENARIO_DESIGN, SCENARIO_VALIDATE, SCENARIO_DEPLOY | Talep bazlı | Örnek (yalnız tarayıcı + onay kapıları) |
| site-analitik-agent | `agents/site-analitik-agent/` | Reklam CTR %5+, Bölüm süresi 120s+, Sekme terk <%40 | CLICK_ANALYSIS, AD_PERFORMANCE, SECTION_TIME, VISIBILITY_ANALYSIS, WEEKLY_REPORT | Günlük (JSON export sonrası) | Örnek ("Örnek Mağaza" kurgusal sitesi) |
| veri-analizi-agent | `agents/veri-analizi-agent/` | Dolu hücre ≥%70, Website isabeti ≥%85, AI etiketi doğruluğu ≥%90 | WEB_RECON | Talep bazlı + haftalık review | Örnek |
| rag-eval-agent | `agents/rag-eval-agent/` | Reranked Recall@5 ≥0.80, MRR@10 ≥0.70, Abstention doğruluğu ≥0.80, trace_id %100 | INGEST, QUERY, EVALUATE, OBSERVE | Talep bazlı | Draft (değerlendirme laboratuvarı kodu bu depoda yok) |

## Satır Formatı

```
| [agent-adı] | agents/[agent-adı]/ | [Ölçülebilir hedefler] | [Skill listesi] | [Döngü sıklığı] | [Durum] |
```

Durum değerleri: `Şablon`, `Örnek`, `Draft`, `Active`, `Kapatıldı`.
