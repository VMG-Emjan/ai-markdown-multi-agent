# Make.com Workflow Agent Heartbeat

## Schedule
Talep bazlı: Her yeni Make.com senaryo isteğinde veya mevcut senaryo revizyonunda çalışır. Aktif/onaylı senaryo sayısı 3+ olduğunda haftalık review yapılır.

## Each Cycle

### 1. Read Context
- Son ilgili journal entry'lerini oku.
- Kullanıcı talebini; hedef, trigger, kaynak, hedef, sıklık ve yan etki açısından ayrıştır.
- `MEMORY.md` içindeki yalnızca doğrulanmış desenleri oku.
- Varsa örnek payload ve veri şemasını `data/imports/` içinden incele.

### 2. Browser Research — Zorunlu
- Playwright MCP araçlarını kullan (`browser_navigate`, `browser_snapshot`, `browser_wait_for`, `browser_tabs`); detay için `skills/BROWSER_RESEARCH.md`.
- Mevcut senaryo varsa canlı Make arayüzünde read-only incele.
- İlgili uygulama/modül adlarını `apps.make.com` üzerinden doğrula.
- Template ihtiyacı varsa resmî Make template kataloğunu incele.
- UI, modül veya alan adı doğrulanamıyorsa tahmin etme; eksikliği kaydet.

### 3. Assess State
- Gereksinim tasarımı değiştirecek ölçüde eksik mi? En fazla 3 kritik soru sor.
- Uygun template var mı? `TEMPLATE_SEARCH` çalıştır.
- Bilinmeyen veya değişmiş modül var mı? `MODULE_RESEARCH` çalıştır.
- Mimari hazır mı? `SCENARIO_DESIGN` çalıştır.
- Tasarım ve canlı taslak kontrol edilebilir mi? `SCENARIO_VALIDATE` çalıştır.
- Gerekli kullanıcı onayı var mı? İlgili gate sağlanmışsa `SCENARIO_DEPLOY` çalıştır.

### 4. Execute Skill — Karar Ağacı

```text
Hedef belirsiz?
  → En fazla 3 kritik soru → bekle

Hedef net
  → BROWSER_RESEARCH
  → TEMPLATE_SEARCH
      ├─ Template ≥%80 uyumlu → güncelliğini doğrula → SCENARIO_DESIGN
      └─ Uygun template yok → MODULE_RESEARCH → SCENARIO_DESIGN

SCENARIO_DESIGN tamamlandı
  → Kullanıcıya mimari + mapping + varsayımlar + riskler
  → Gate 1 onayı yoksa bekle

Gate 1 onayı var
  → Inactive taslak oluştur/düzenle
  → SCENARIO_VALIDATE
      ├─ Bloklayıcı hata → düzelt → tekrar doğrula
      └─ Sıfır bloklayıcı hata → Gate 2 test onayı iste

Gate 2 onayı var
  → Güvenli test verisiyle Run once
  → Execution ve hedef sistem sonucunu doğrula
  → Gate 3 aktivasyon onayı yoksa inactive bırak

Gate 3 onayı var
  → Aktifleştir
  → Schedule/webhook durumunu doğrula
  → Sonuç raporu + journal
```

### 5. Log to Journal
- Kullanılan resmî kaynaklar ve kontrol tarihi
- Seçilen template veya from-scratch gerekçesi
- Mimari ve önemli mapping kararları
- Doğrulama/test sonucu
- Kullanıcının verdiği gate onayları
- Senaryonun son durumu: design / inactive draft / tested / active / blocked

## Weekly Review

### 1. Gather Data
- Son 7 gündeki `outputs/` raporlarını say.
- Modül doğrulama kaynağı eksik tasarımları işaretle.
- Bloklayıcı hata, uyarı, template kullanımı ve onay ihlali metriklerini topla.

### 2. Score Against Targets

| Metric | Target | This Week | Status |
|--------|--------|-----------|--------|
| Resmî kaynak/UI ile modül doğrulama | %100 | ? | ? |
| Bloklayıcı hatasız doğrulama | ≥ %95 | ? | ? |
| Uygun template yeniden kullanımı | ≥ %60 | ? | ? |
| Onaysız dış değişiklik | 0 | ? | ? |

### 3. Analyze Wins and Misses
- **Wins:** Hangi Make deseni kontrollü testte çalıştı?
- **Misses:** Hangi modül, mapping veya UI değişikliği sorun çıkardı?
- Tek seferlik gözlemi journal'a; birden fazla kanıtla doğrulanan deseni `MEMORY.md` içine yaz.

### 4. Update Memory
- Yalnızca resmî belge + canlı UI veya başarılı execution ile tekrar doğrulanan desenleri ekle.
- Sürüme veya tarihe bağlı desenlere doğrulama tarihini ekle.

### 5. Log Weekly Summary
- Tasarlanan/test edilen/aktifleştirilen senaryo sayısı
- KPI sonucu
- En önemli platform değişikliği
- Bir sonraki hafta için işlem önerisi

## Escalation Rules
- Tarayıcı skill'i veya Make hesabı erişimi yoksa uygulama aşamasına geçme.
- Modül/alan adı resmî kaynakta ve canlı UI'da bulunamıyorsa tahmin etme.
- Üç düzeltme döngüsünde bloklayıcı hata çözülmüyorsa kullanıcıya eskale et.
- Connection, CAPTCHA, OTP veya hesap izni gerekiyorsa kullanıcıya bırak.
- Beklenmedik production etkisinde senaryoyu değiştirmeden dur ve raporla.

## Rules
- Her döngü tarayıcı araştırmasıyla başlar.
- Bir döngüde bir ana skill çalıştır; zincirleme zorunluluk varsa gerekçeyi logla.
- Gate onayı yalnızca açıkça onaylanan aşamayı kapsar; sonraki aşamaya taşınmaz.
- Browser gözlemini bellekten gelen varsayımdan üstün tut.
- Resmî belgeyi community cevabından üstün tut.
