# site-analitik-agent Heartbeat

## Schedule
Günlük (analiz talebi geldiğinde veya yeni JSON export yüklendiğinde).
Haftalık rapor: her Pazartesi sabahı.

## Her Döngü

### 1. Veriyi Oku
- `data/imports/` klasöründe en son `site_analytics_*.json` dosyasını bul
- `MEMORY.md`'yi oku — önceki döngü bulguları ve pattern'lar
- `journal/entries/` içinde son 3 girişi tara

### 2. Durumu Değerlendir
Aşağıdaki soruları yanıtla:
- En fazla tıklama hangi elemanlarda?
- Hangi reklam en yüksek CTR aldı?
- Hangi bölümde en fazla / en az süre geçirildi?
- Kaç kez sekme değiştirildi ve ne kadar sonra geri dönüldü?
- Scroll derinliği ortalama kaç?

### 3. Skill Karar Ağacı
```
Yeni JSON yüklendi mi?
├── EVET → Kaç satır veri var?
│   ├── < 10 tıklama → SECTION_TIME.md çalıştır (en az veri gerektirir)
│   ├── 10-50 tıklama → CLICK_ANALYSIS.md çalıştır
│   ├── > 50 tıklama → AD_PERFORMANCE.md çalıştır
│   └── Pazartesi + > 100 tıklama → WEEKLY_REPORT.md çalıştır
└── HAYIR → "Veri bekleniyor" journal girişi yaz, döngüyü bitir
```

### 4. Journal'a Yaz
Her döngü sonunda `journal/entries/YYYY-MM-DD_HHMM.md` oluştur:
- Bu döngüde ne yapıldı
- En önemli 1-2 bulgu
- Bir sonraki döngü için öneri

## Haftalık Review (Her Pazartesi)

### 1. Veri Topla
- Son 7 günün tüm `outputs/*.md` dosyalarını oku
- Trend: reklam CTR artıyor mu / azalıyor mu?
- Trend: bölüm süreleri değişiyor mu?

### 2. KPI Karşılaştır
| Metrik | Hedef | Bu Hafta | Durum |
|--------|-------|----------|-------|
| Reklam CTR | %5+ | ? | ? |
| Ürünler bölüm süresi | 120s+ | ? | ? |
| Sepete ekleme | 10+ | ? | ? |
| Sekme terk oranı | <%40 | ? | ? |
| Scroll derinliği | %60+ | ? | ? |

### 3. Pattern Analizi
- **Kazananlar:** Hangi reklam / bölüm iyi performans gösterdi? → MEMORY.md'ye ekle
- **Kaybedenler:** Hangi element görmezden gelindi? → Öneri üret

### 4. MEMORY.md Güncelle
Doğrulanmış her pattern'ı MEMORY.md'nin ilgili bölümüne ekle.

### 5. Haftalık Rapor Yaz
`outputs/YYYY-MM-DD_site-analitik-agent_haftalik.md` oluştur.

## Eskalasyon Kuralları
- 2 hafta üst üste tüm reklam CTR < %1 → insan onayıyla reklam içeriği güncelle
- Sekme terk oranı > %80 → insan escalation: sayfa hızı veya tasarım sorunu olabilir
- JSON verisi 0 tıklama içeriyorsa → tracker.js entegrasyonunu kontrol et
- Bölüm verisi tutarsızsa (negatif süre vb.) → veri kalitesi sorunu, logla
