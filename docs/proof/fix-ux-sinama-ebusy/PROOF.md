# KANIT — fix-ux-sinama-ebusy

| Görev | Tür | Aralık | Tur | Yazar modeli |
|---|---|---|---|---|
| senaryo-kos: DevToolsActivePort okumasında geçici EBUSY/EPERM/ENOENT dayanıklılığı | mantık | 31141c7..bu turun commit'i | 1 | sonnet |

Not: Kodu yazar (sonnet) yazar, commit'i orkestratör atar.

## İddia
- [x] `waitForDevToolsActivePort` (senaryo-kos.mjs) geçici `EBUSY`/`EPERM`/`ENOENT` okuma hatalarını yutar, 50 ms bekleyip yeniden dener ve sonunda portu döndürür.
- [x] Geçici olmayan hatalar (örn. `EACCES`) hemen atılır.
- [x] Kalıcı geçici hatada zaman aşımı mesajı ` (son okuma hatası: <kod>)` içerir, özgün hata `cause` olarak bağlıdır; hata yoksa mesaj eskisi gibidir ve `cause` yoktur. Toplam süre sınırı değişmedi.
- [x] Başarılı okumadan sonra bayat hata kodu raporlanmaz.
- [x] İşlev dışa açık (`export`); içe aktarma `main()`'i koşturmaz (`anaModulMu()` koruması; selftest dosyası modülü zaten içe aktarıp tarayıcısız testleri koşuyor).
- [x] `.claude` ve `.agents` altındaki `scripts/` dizinleri birebir aynıdır.
- [x] Kod capture-page'den içe aktarılmadı; işlev bu dosyada kendi başına durur.

## Önce
Kök neden: tarayıcı `DevToolsActivePort`'u yazarken (Windows'ta değiştir-yeniden adlandır) dosya varken `readFileSync` kısa süre `EBUSY`/`EPERM`/`ENOENT` atıp koşuyu düşürebiliyordu.

Yeni 7 test eski kodda (işlev dışa açık değildi):
```
node --test --test-name-pattern=waitForDevTools .claude/skills/ux-sinama/scripts/senaryo-kos.selftest.mjs
  TypeError: mod.waitForDevToolsActivePort is not a function   (7 test)
ℹ tests 7  ℹ pass 0  ℹ fail 7  ℹ skipped 0        (çıkış kodu 1)
```
Davranışsal kırmızı: worktree dışındaki geçici kopyada (`ux-sinama` dizini kopyalanıp catch içindeki `if (!GECICI_OKUMA_HATALARI.has(err?.code)) throw err;` satırı `throw err;` yapıldı, yani yeniden deneme kaldırıldı):
```
node --test --test-name-pattern=waitForDevTools <geçici kopya>/scripts/senaryo-kos.selftest.mjs
✖ geçici EBUSY / EPERM / ENOENT okuma hatalarını yutar ve yeniden dener (3 test)
✖ kalıcı EBUSY zaman aşımında kodu mesajda ve cause içinde taşır, süreyi aşmaz
✖ okuma başarılı ama içerik geçersizse bayat okuma hatası raporlanmaz
ℹ tests 7  ℹ pass 2  ℹ fail 5  ℹ skipped 0        (çıkış kodu 1)
```
(Geçen 2 test: EACCES hemen atılır; hata yokken eski mesaj.)

## Sonra
```
node --test .claude/skills/ux-sinama/scripts/senaryo-kos.selftest.mjs   → tests 61, pass 61, fail 0, cancelled 0, skipped 0 (çıkış 0)
node --test .agents/skills/ux-sinama/scripts/senaryo-kos.selftest.mjs   → tests 61, pass 61, fail 0, cancelled 0, skipped 0 (çıkış 0)
node --test tests/kur.test.mjs                                          → tests 29, pass 29, fail 0, skipped 0
git diff --no-index --quiet .claude/skills/ux-sinama/scripts .agents/skills/ux-sinama/scripts → çıkış 0
```
Koşular sıralı yapıldı; `Page.navigate` zaman aşımı yaşanmadı, yeniden koşu gerekmedi.

SHA256 (iki kopya aynı): senaryo-kos.mjs 27435cea7a27508b56fc565a844c746c1a894ece7379e14721750dca97cf801a; senaryo-kos.selftest.mjs b3e84b0fcbfb19f8ba79d482c0a414803dce8d9bbe79d77429de5c5ec82ab300

## Test / Ölçüm
| Komut | Beklenen | Gerçek | Çıkış kodu | Sonuç |
|---|---|---|---|---|
| `node --test --test-name-pattern=waitForDevTools <selftest>` (eski kod) | 7 kırmızı | 7 fail (not a function) | 1 | PASS (kırmızı doğrulandı) |
| aynı, yeniden denemesi kaldırılmış geçici kopya | davranışsal kırmızı | 5 fail, 2 pass | 1 | PASS |
| `node --test .claude/.../senaryo-kos.selftest.mjs` | tümü yeşil | 61/61, atlanan 0 | 0 | PASS |
| `node --test .agents/.../senaryo-kos.selftest.mjs` | tümü yeşil | 61/61, atlanan 0 | 0 | PASS |
| `node --test tests/kur.test.mjs` | tümü yeşil | 29/29 | 0 | PASS |
| `git diff --no-index --quiet` (iki scripts/) | eşit | eşit | 0 | PASS |

## Kapsam dışı
- Yarım içeriğin (örn. `12`) geçerli port sayılması (capture-page'de de ayrı iş olarak bırakıldı).

## Orkestratör doğrulaması
- [x] Orkestratör iki selftest kopyasını sırayla yeniden koştu: `.claude` 61/61, `.agents` 61/61, atlanan 0, çıkış 0. `tests/kur.test.mjs` 29/29.
- [x] `git diff --no-index --quiet` ile iki `ux-sinama/scripts/` dizini birebir aynı (çıkış 0).
- [x] Diff okundu: işlev `prove-it/capture-page.mjs`'teki birleşmiş halle aynı mantıkta. Geçici kod kümesi, `lastErr`, başarılı okumada temizleme, mesajda kod ve `cause`; işlev dışa açık. Kapsam dışı değişiklik yok.
- [x] Gizlilik taraması: kanıt dizininde ve iki `ux-sinama` kopyasında proje adı, özel ajan adı ya da makineye özel yol yok.
