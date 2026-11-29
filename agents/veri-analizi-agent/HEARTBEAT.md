# Veri Analizi Agenti Heartbeat

## Schedule
Talep bazlı: insan `data/imports/`'a yeni şirket listesi koyduğunda tetiklenir.
Ayrıca haftalık review (skill kalitesini gözden geçir).

## Each Cycle

### 1. Read Context
- `data/imports/` içinde işlenmemiş yeni liste var mı?
- Son journal entry'lerini oku — geçen taramada ne kaldı, ne hata verdi?
- `MEMORY.md` oku — hangi kaynak güvenilir, hangi tuzaklar var.

### 2. Assess State
- İşlenecek liste var mı? Yoksa → bekle / haftalık review yap.
- Liste kaç şirket? Batch'i böl (ör. 10'arlı) — bağlam şişmesin.
- Yarım kalmış batch varsa kaldığı yerden devam et.

### 3. Execute Skill
Karar ağacı:
- `data/imports/`'ta yeni liste var → **web-recon** çalıştır (şirket şirket).
- Liste boş, bekleyen batch yok → haftalık review (aşağı).
- Skill tekrar tekrar aynı yerde hata veriyor → durdur, journal'a yaz, insana sor.

Çalıştırma: `~/.claude/skills/web-recon/SKILL.md` akışını izle. Her şirket için
website → iletişim → AI → LinkedIn → satır yaz. Çıktı `outputs/`'a CSV.

### 4. Log to Journal
- Bu döngüde kaç şirket tarandı, kaç dolu/eksik.
- Hangi şirketler captcha/giriş duvarı verdi (manuel liste).
- Sonraki adım: kalan batch / rapor / skill iyileştirme önerisi.

## Weekly Review

### 1. Gather Data
- Haftanın `outputs/` CSV'lerini topla.

### 2. Score Against Targets
| Metric | Target | This Week | Status |
|--------|--------|-----------|--------|
| Dolu hücre oranı | ≥%70 | | |
| Website isabeti (spot 10) | ≥%85 | | |
| AI etiketi doğruluğu (spot 10) | ≥%90 | | |

### 3. Analyze Wins and Misses
- **Wins:** Hangi kaynak/arama kalıbı en çok doldurdu? → MEMORY.md.
- **Misses:** Hangi sütun en çok boş kaldı, neden? → hipotez MEMORY.md.

### 4. Update Memory
Doğrulanan kalıbı MEMORY.md ilgili bölüme ekle.

### 5. Skill İyileştirme Döngüsü
Tekrarlayan boşluk/hata → `web-recon` SKILL.md'ye somut değişiklik öner:
önce journal'a gerekçe yaz, sonra düzenle, değişikliği journal'a not düş.

### 6. Log Weekly Summary to Journal
- Taranan şirket sayısı, hedeflere karşı durum, en büyük içgörü, sonraki hafta önerisi.

## Monthly Review
- 4 haftalık review trendi: dolu hücre oranı artıyor mu?
- Hedef ayarı gerekiyor mu?

## Escalation Rules
- KPI 2+ hafta üst üste düşüyor.
- Skill bir sütunu (ör. telefon) sistematik dolduramıyor → yeni kaynak/skill lazım.
- Captcha/giriş duvarı taramayı sürekli engelliyor.
- Liste belirsiz/bozuk (şirket adları okunamıyor).

## Rules
- Acting öncesi journal oku.
- Döngü başına bir batch — bağlam kontrolü için böl.
- Veri uydurma; eksik = boş + gerekçe.
- web-recon dışında hedefe hizmet etmeyen iş yapma.
