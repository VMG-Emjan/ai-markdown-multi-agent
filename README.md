# Markdown Multi-Agent Sistemi

Yalnızca markdown dosyalarıyla tanımlanan, local-first bir multi-agent çerçevesi.
Kod, veritabanı veya sunucu gerektirmez; agent'lar bir AI kodlama asistanı (ör. Claude Code)
tarafından okunup çalıştırılır.

## Ne Yapar?

Her agent tek bir işe odaklanır, ölçülebilir KPI'ları vardır ve zamanlanmış döngülerde
(heartbeat) çalışır. Agent'lar birbirleriyle doğrudan konuşmaz; ortak hafıza olan
`journal/` klasörüne yazar ve oradan okur.

```
İnsan --> Orchestrator --> Agent'lar --> Çıktılar
                              |
                              v
                     Journal (ortak hafıza)
```

Her döngü dört adımdan oluşur: **bağlamı oku → durumu değerlendir → skill çalıştır → journal'a yaz.**

Mimarinin dört sütunu:

1. **Belirli hedefler** — her agent'ın en az 2 ölçülebilir KPI'ı vardır.
2. **Odaklı skill'ler** — her skill bir hedefe hizmet eder; hizmet etmeyen silinir.
3. **Heartbeat** — tanımlı, öngörülebilir çalışma döngüsü.
4. **Ortak hafıza** — `journal/` üzerinden agent'lar arası bilgi akışı.

## Klasör Yapısı

```
.
├── README.md
├── CONVENTIONS.md             İsimlendirme ve yapı kuralları
├── AGENT_REGISTRY.md          Tüm agent'ların listesi
├── NEW_AGENT_BOOTSTRAP.md     Yeni agent oluşturma rehberi
├── AGENT_CREATION_CHECKLIST.md Aktivasyon öncesi kontrol listesi
│
├── agents/
│   ├── standard-agent/        Boş şablon (AGENT, HEARTBEAT, RULES, skills/)
│   ├── n8n-workflow-agent/    Örnek: n8n workflow tasarım/doğrulama
│   ├── make-workflow-agent/   Örnek: Make.com senaryo tasarımı (onay kapılı)
│   ├── site-analitik-agent/   Örnek: kurgusal bir sitenin davranış analizi
│   ├── veri-analizi-agent/    Örnek: şirket listesi zenginleştirme
│   └── rag-eval-agent/        Örnek: RAG değerlendirme agent tanımı (draft)
│
├── examples/podcast-agent/    Uçtan uca doldurulmuş örnek agent
├── knowledge/                 Statik referans (marka, strateji, hedef kitle) — boş şablon
├── journal/entries/           Yaşayan hafıza (YYYY-MM-DD_HHMM.md) — boş
├── orchestrator/              Koordinasyon katmanı
└── templates/                 Journal, görev ve haftalık review şablonları
```

Agent klasörlerinde çalışma sırasında oluşan `MEMORY.md`, `outputs/` ve `data/imports/`
depoya dahil edilmez (`.gitignore`).

## Yeni Agent Nasıl Eklenir?

1. Şablonu kopyala: `cp -r agents/standard-agent agents/<agent-adi>`
   (küçük harf, tire ile ayrılmış isim).
2. `AGENT.md`: tek cümlelik misyon, 2–4 KPI (baseline + hedef), non-goal'lar, girdi/çıktı sözleşmesi.
3. `skills/`: her hedef için bir skill dosyası (`skills/_SKILL_TEMPLATE.md`'den kopyala).
4. `HEARTBEAT.md`: çalışma sıklığı, döngü adımları, hangi skill'in ne zaman çalışacağı, eskalasyon kuralları.
5. `RULES.md`: neyi yapabilir / yapamaz, insana ve orchestrator'a devir kuralları.
6. `AGENT_REGISTRY.md`'ye bir satır ekle.
7. `AGENT_CREATION_CHECKLIST.md` ile kontrol et, ilk döngüyü elle tetikle.

Ayrıntılar için `NEW_AGENT_BOOTSTRAP.md` dosyasına bak.

## Güvenlik Notları

- Agent'lar dışarıya (e-posta, yayın, deploy) yalnızca açık insan onayıyla iş yapar.
- API anahtarı, token veya parola hiçbir markdown dosyasına yazılmaz; gerekiyorsa
  `.env.example` dosyasını `.env` olarak kopyalayıp yerel olarak doldur.
- Agent'lar `knowledge/` dosyalarını doğrudan değiştirmez; önerilerini journal'a yazar.
