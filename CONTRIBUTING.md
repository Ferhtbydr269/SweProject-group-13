# Katkı Rehberi (Takım İçi Çalışma Kuralları)

Bu dosya ekip olarak nasıl çalışacağımızı anlatır. **Lütfen ilk görevine başlamadan önce baştan sona oku.**

---

## 1. İlk kurulum (bir kere yapılır)

```bash
# 1) Git kimliğini kendi GitHub hesabınla ayarla (ÇOK ÖNEMLİ: katkıların sana yazılması için)
git config --global user.name "Ad Soyad"
git config --global user.email "github-hesabindaki@mail.com"

# 2) Repoyu klonla
git clone https://github.com/Ferhtbydr269/SweProject-group-13.git
cd SweProject-group-13
```

> ⚠️ E-posta adresin GitHub hesabına kayıtlı değilse commit'lerin profilinde **görünmez**. Kontrol: GitHub → Settings → Emails.

Gerekenler: **Git**, **Node.js 22 LTS**, bir editör (VS Code / Cursor), Claude.

---

## 2. Bir görev nasıl yapılır? (Adım adım)

```
Issue seç → Branch aç → Claude ile yap → Commit → Push → PR aç → Review → Merge → Done
```

1. **Board'dan görevini al.** [Project board](https://github.com/Ferhtbydr269/SweProject-group-13/projects)'da *Ready* sütunundaki sana atanmış issue'yu **In Progress**'e taşı.
   - Aynı anda **sadece 1 iş** In Progress'te olabilir (WIP limiti).
2. **main'i güncelle ve branch aç:**
   ```bash
   git checkout main
   git pull
   git checkout -b feature/12-login-api
   ```
3. **İşi yap.** Issue içinde "Claude için örnek prompt" bölümü var; Claude'a onu ve issue açıklamasını ver. Çıktıyı mutlaka **oku ve çalıştırıp dene**.
4. **Küçük ve anlamlı commit'ler at** (bir günde 1 dev commit yerine birkaç küçük commit daha iyi görünür):
   ```bash
   git add .
   git commit -m "feat(auth): add register endpoint (#12)"
   git push -u origin feature/12-login-api
   ```
5. **Pull Request aç.** GitHub'da "Compare & pull request" → açıklamaya `Closes #12` yaz → bir takım arkadaşını **reviewer** seç. Kartı **Review** sütununa taşı.
6. **Review:** Reviewer kodu/dokümanı okur, yorum yapar veya "Approve" verir. (Review yapmak da katkıdır — herkes haftada en az 1 PR incelesin.)
7. **Merge:** Onay gelince PR sahibi "Squash and merge" yapar. Issue otomatik kapanır, kart **Done**'a geçer.

---

## 3. İsimlendirme kuralları

### Branch
| Tür | Örnek |
|---|---|
| Yeni özellik | `feature/12-login-api` |
| Doküman | `docs/5-requirements` |
| Hata düzeltme | `fix/20-filter-bug` |
| Altyapı / ayar | `chore/3-ci-setup` |

### Commit mesajı ([Conventional Commits](https://www.conventionalcommits.org/))
```
<tür>(<alan>): <kısa açıklama> (#issue)
```
| Tür | Ne zaman |
|---|---|
| `feat` | Yeni özellik |
| `fix` | Hata düzeltme |
| `docs` | Doküman / rapor bölümü / diyagram |
| `test` | Test ekleme |
| `refactor` | Davranışı değiştirmeyen düzenleme |
| `chore` | Ayar, bağımlılık, CI |
| `style` | Biçim / CSS |

Örnekler: `feat(listing): add image upload with multer (#15)` · `docs(requirements): add FR-01..FR-10 (#5)`

---

## 4. Kanban kuralları (Explicit Policies)

| Sütun | Anlamı | Giriş kuralı | WIP |
|---|---|---|---|
| **Backlog** | Tüm işler | Issue açılmış olmalı | — |
| **Ready** | Bu hafta yapılacaklar | Pazartesi Replenishment'ta seçilir, sahibi atanır, kabul kriterleri yazılıdır | — |
| **In Progress** | Üzerinde çalışılıyor | Branch açılmış | **5** (kişi başı 1) |
| **Review** | PR açık, inceleme bekliyor | PR linki issue'ya bağlı | **3** |
| **Testing** | Çalışıyor mu kontrol ediliyor | Review onayı alındı | **3** |
| **Done** | Bitti | Definition of Done sağlandı | — |

### Definition of Done ✅
- [ ] Kabul kriterlerinin hepsi sağlandı
- [ ] PR en az **1 kişi** tarafından onaylandı
- [ ] Testler geçiyor (kod işlerinde)
- [ ] İlgili doküman / rapor bölümü güncellendi
- [ ] `main`'e merge edildi

**Takıldın mı?** Kartı olduğu yerde bırak, issue'ya `blocked` etiketi ekle ve WhatsApp grubuna yaz. Bloke işler standup'ta ilk konuşulur.

---

## 5. Haftalık ritim (Cadences)

| Gün | Toplantı | Süre | Amaç |
|---|---|---|---|
| **Pazartesi 20:00** | Replenishment | 20 dk | Backlog'dan Ready'ye iş çekmek, sahiplerini belirlemek |
| **Perşembe 20:00** | Kanban Standup | 10–15 dk | Board'u **sağdan sola** gezmek: ne bloke, ne bitmek üzere? |
| **Pazar 20:00** | Delivery Review + Retro | 30 dk | Haftada bitenleri göstermek, akış metriklerine bakmak, süreci iyileştirmek |

Her toplantıdan sonra not `docs/meetings/` altına eklenir ([şablon](docs/meetings/TEMPLATE.md)) ve katılım ekran görüntüsü alınır — **rapordaki "Meeting Information" ekine girecek.**

---

## 6. Claude ile çalışırken

- Claude'a **issue linkini/metnini + bu dosyayı + ilgili klasörü** ver ki kurallara uygun üretsin.
- Rapor bölümleri **İngilizce** yazılır (IEEE rapor dili). Takım içi dokümanlar Türkçe olabilir.
- Üretilen sayıları/teknolojileri diğer bölümlerle **tutarlı** tut (ör. eşzamanlı kullanıcı sayısı, şifreleme yöntemi: **bcrypt**). Şüphedeysen [README](README.md) ve [docs/03-requirements.md](docs/) esas alınır.
- `.env` dosyalarını, şifreleri, MongoDB bağlantı adresini **asla commit'leme**. Sadece `.env.example` commit'lenir.
- Kod çalışmıyorsa PR açma; önce çalıştır.
