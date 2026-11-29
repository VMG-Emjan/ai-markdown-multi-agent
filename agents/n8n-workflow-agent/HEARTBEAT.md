# n8n Workflow Agent Heartbeat

## Schedule
Talep bazlı (kullanıcı her yeni workflow isteği yaptığında tetiklenir). Haftalık review: Pazar günü, aktif workflow sayısı 3+ olduğunda.

## Each Cycle

### 1. Read Context
- Son journal entry'leri oku: aynı konuda önceki workflow kararı var mı?
- `MEMORY.md` oku: doğrulanmış node konfigürasyon desenleri
- Kullanıcı talebini netleştir: trigger, veri kaynağı, hedef sistem, credentials

### 2. Assess State
- Hedef yeterince net mi? → Eksikse clarifying sorular sor (max 3 soru)
- Benzer template mevcut mu? → TEMPLATE_SEARCH çalıştır
- Bilinmeyen node var mı? → NODE_RESEARCH çalıştır
- Tasarım hazır mı doğrulamaya? → WORKFLOW_VALIDATE çalıştır
- Kullanıcı deploy onayı verdi mi? → WORKFLOW_DEPLOY çalıştır

### 3. Execute Skill — Karar Ağacı

```
Kullanıcı talebi belirsiz?
  → Clarifying sorular sor, döngüyü beklet

Hedef net → TEMPLATE_SEARCH çalıştır
  ├─ Uygun template bulundu → Template üzerine konfigüre et
  └─ Template yok → NODE_RESEARCH → WORKFLOW_DESIGN

Tasarım tamamlandı → WORKFLOW_VALIDATE çalıştır
  ├─ Hata var → Düzelt, tekrar validate et
  └─ Hata yok → Kullanıcıya sun, onay iste

Kullanıcı onay verdi → WORKFLOW_DEPLOY çalıştır
  └─ Deploy sonucu raporla
```

### 4. Log to Journal
- Ne yapıldı (hangi skill, hangi workflow)
- Önemli node konfigürasyon kararları
- Validation uyarıları ve nasıl ele alındı
- Sonraki adım

## Weekly Review

### 1. Gather Data
- `outputs/` klasöründeki son 7 günün workflow dosyalarını say
- Validation hatası olan çıktıları işaretle

### 2. Score Against Targets
| Metric | Target | Bu Hafta | Status |
|--------|--------|----------|--------|
| Validation pass rate | ≥ 95% | ? | ? |
| Template reuse rate | ≥ 60% | ? | ? |
| First-draft approval | ≥ 70% | ? | ? |

### 3. Analyze Wins and Misses
- **Wins:** Hangi node deseni sorunsuz çalıştı? MEMORY.md'ye ekle.
- **Misses:** Hangi validation hatası tekrar etti? Anti-pattern olarak kaydet.

### 4. Update Memory
Doğrulanmış desenleri MEMORY.md'nin ilgili bölümlerine ekle.

### 5. Log Weekly Summary to Journal
- Tasarlanan workflow sayısı
- KPI hedeflere göre performans
- Haftanın en önemli öğrenimi
- Gelecek hafta önerisi

## Escalation Rules
- Validation hatası 3 iterasyondan fazla düzelmiyorsa → Kullanıcıya eskalasyon
- Kullanıcı workflow hedefi tutarsız veya çelişkiliyse → Netleştirme iste
- Bilinen MCP araçlarıyla çözülemeyen gereksinim → Kullanıcıya bildir, alternatif öner
- Canlı instance'ta beklenmedik state (örn. çakışan workflow adı) → Onay almadan devam etme

## Rules
- Her döngü `tools_documentation()` veya MCP araçlarıyla başla
- Bellekten node şeması tahmin etme; `search_nodes` veya `get_node` kullan
- Deployment adımı kullanıcı onayı olmadan asla çalışmaz
- Credentials ve secret'lar hiçbir output dosyasına yazılmaz
- Bir döngüde bir ana skill çalıştır; birden fazlaysa gerekçe logla
