# KANIT — fix-capture-ebusy

| Görev | Tür | Aralık | Tur | Yazar modeli |
|---|---|---|---|---|
| capture-page: DevToolsActivePort okumasında geçici EBUSY/EPERM/ENOENT dayanıklılığı | mantık | ed25dca..bu turun commit'i | 1–3 | sonnet |

Not: Kodu yazar (sonnet) yazar, commit'i orkestratör (Opus) atar; commit'teki `Co-Authored-By` satırı orkestratör modelidir.

## İddia
- [x] `waitForDevToolsActivePort` geçici `EBUSY`/`EPERM`/`ENOENT` okuma hatalarını yutar, 50 ms bekleyip yeniden dener ve sonunda portu döndürür.
- [x] Geçici olmayan hatalar (örn. `EACCES`) yutulmaz, hemen atılır.
- [x] `.claude` ve `.agents` altındaki `capture-page.mjs` ve `capture-page.selftest.mjs` kopyaları birebir aynıdır.
- [x] İşlevi içe aktarmak betiğin `main()`'ini koşturmaz (`isMainModule()` koruması).

## Önce
Kök neden: paralel test koşusunda gözlenen EBUSY; tarayıcı `DevToolsActivePort`'u yazarken (Windows'ta değiştir-yeniden adlandır) dosya varken `readFileSync` kısa süre `EBUSY`/`EPERM`/`ENOENT` atıp koşuyu düşürüyordu.

Yeni iki test eski kodda (işlev export edilmiyordu):
```
node --test --test-name-pattern="waitForDevToolsActivePort" .claude/skills/prove-it/scripts/capture-page.selftest.mjs
✖ waitForDevToolsActivePort: geçici EBUSY okuma hatalarını yutar ve yeniden dener
✖ waitForDevToolsActivePort: geçici olmayan okuma hatası (EACCES) hemen atılır
  TypeError: waitForDevToolsActivePort is not a function
ℹ tests 2  ℹ pass 0  ℹ fail 2  ℹ skipped 0        (çıkış kodu 1)
```

## Sonra
```
node --test .claude/skills/prove-it/scripts/capture-page.selftest.mjs   → tests 19, pass 19, fail 0, skipped 0 (çıkış 0)
node --test .agents/skills/prove-it/scripts/capture-page.selftest.mjs   → tests 19, pass 19, fail 0, skipped 0 (çıkış 0)
node --test tests/kur.test.mjs                                          → tests 29, pass 29, fail 0, skipped 0 (çıkış 0)
```
Dosya özetleri (`Get-FileHash`, SHA256):
- capture-page.mjs (.claude ve .agents, ikisi aynı): EDB625C85BD83CF1D400265FE14BBB3092BA947AA266EDBB4FF2681D89156914
- capture-page.selftest.mjs (.claude ve .agents, ikisi aynı): 789064B5CC810186501B9ED5DAAFD8CCE9F54709F682754715E5FD2F42FCFB04

## Test / Ölçüm
| Komut | Beklenen | Gerçek | Çıkış kodu | Sonuç |
|---|---|---|---|---|
| `node --test --test-name-pattern=waitForDevToolsActivePort <.claude selftest>` (eski kod) | 2 kırmızı | 2 fail (not a function) | 1 | PASS (kırmızı doğrulandı) |
| `node --test .claude/.../capture-page.selftest.mjs` | 19/19 | 19 pass, 0 skipped | 0 | PASS |
| `node --test .agents/.../capture-page.selftest.mjs` | 19/19 | 19 pass, 0 skipped | 0 | PASS |
| `node --test tests/kur.test.mjs` | tümü yeşil | 29 pass | 0 | PASS |
| `Get-FileHash` çift karşılaştırması | eşit | eşit (yukarıda) | 0 | PASS |

## Orkestratör doğrulaması
- [x] Orkestratör iki selftest kopyasını yeniden koştu. `.claude`: 19/19, atlanan 0, çıkış 0. `.agents`: 19/19, atlanan 0, çıkış 0. `tests/kur.test.mjs`: 29/29, çıkış 0.
- [x] `git diff --no-index --quiet` ile iki `scripts/` dizini birebir aynı (çıkış 0).
- [x] Diff okundu: yalnız `waitForDevToolsActivePort`, export satırı ve iki yeni birim test değişmiş.
- [x] PROOF'ta makineye özel yol ya da proje adı yok.

## Tur 2
REVIEW-1 (SKOR 4) bulgularına yanıt.

### İddia
- [x] Kalıcı `EBUSY`/`EPERM`/`ENOENT` zaman aşımında hata mesajı `son okuma hatası: <kod>` içerir ve özgün hata `cause` olarak bağlıdır; hiç okuma hatası olmadıysa mesaj eskisi gibidir. (ÖNEMLİ 1)
- [x] Yeniden deneme `EBUSY`, `EPERM` ve `ENOENT` için ayrı ayrı sınanır (her kod: iki hata, sonra port). (KÜÇÜK 1)
- [x] Kalıcı geçici hatada geçen süre `timeoutMs + 250 ms`'i aşmaz. (KÜÇÜK 2)
- [x] İki `scripts/` kopyası birebir aynıdır.

### Önce (davranışsal kırmızı)
Tur 2 testleri, yeniden denemesi kaldırılmış bir kopyaya karşı (catch hep `throw`; kopya worktree dışında):
```
node --test --test-name-pattern="waitForDevToolsActivePort" <mutant kopya>/capture-page.selftest.mjs
✖ geçici EBUSY okuma hatalarını yutar ve yeniden dener
✖ geçici EPERM okuma hatalarını yutar ve yeniden dener
✖ geçici ENOENT okuma hatalarını yutar ve yeniden dener
✖ kalıcı EBUSY zaman aşımında kodu mesajda ve cause içinde taşır, süreyi aşmaz
ℹ tests 6  ℹ pass 2  ℹ fail 4  ℹ skipped 0        (çıkış kodu 1)
```
Aynı testler Tur 1 koduna (7f18b22) karşı; yalnız kalıcı EBUSY testi kırmızı (mesajda kod yok, `cause` yok):
```
✖ kalıcı EBUSY zaman aşımında kodu mesajda ve cause içinde taşır, süreyi aşmaz
ℹ tests 6  ℹ pass 5  ℹ fail 1  ℹ skipped 0        (çıkış kodu 1)
```

### Sonra
```
node --test .claude/skills/prove-it/scripts/capture-page.selftest.mjs   → tests 23, pass 23, fail 0, skipped 0 (çıkış 0)
node --test .agents/skills/prove-it/scripts/capture-page.selftest.mjs   → tests 23, pass 23, fail 0, skipped 0 (çıkış 0)
node --test tests/kur.test.mjs                                          → tests 29, pass 29, fail 0, skipped 0 (çıkış 0)
git diff --no-index --quiet .claude/skills/prove-it/scripts .agents/skills/prove-it/scripts → çıkış 0
```
SHA256 (iki kopya aynı): capture-page.mjs a31a17dbcc404144164e69daf85bef8c39c6b865c8b6b2e42e1920a6054f6b1e; capture-page.selftest.mjs ca9be4717f4e27a5e7a8adf7c10becc84b1f579a9fbd989b0759980d08e3eced

### Orkestratör doğrulaması (Tur 2)
- [x] Orkestratör iki selftest kopyasını yeniden koştu: 23/23 ve 23/23, atlanan 0, çıkış 0. `tests/kur.test.mjs` 29/29.
- [x] `git diff --no-index --quiet` ile iki `scripts/` dizini birebir aynı (çıkış 0).
- [x] Diff okundu. `lastErr` saklanıyor. Zaman aşımı mesajına `son okuma hatası: <code>` ekleniyor ve hata `cause` olarak bağlanıyor. Hata yoksa mesaj eskisi gibi. Döngü zamanlaması değişmedi.
- [x] PROOF'ta makineye özel yol ya da proje adı yok.

### Kapsam dışı (ayrı iş)
- Yarım içeriğin (örn. `12`) geçerli port sayılması Tur 1 öncesinden var; bu turda düzeltilmedi, ayrı iş (REVIEW-1 KÜÇÜK 5).

## Tur 3
REVIEW-2 (SKOR 4) küçük bulgularına yanıt.

### İddia
- [x] Okuma başarılı ama içerik geçersizken `lastErr` temizlenir; zaman aşımı mesajı bayat "son okuma hatası" taşımaz, `cause` yoktur. (KÜÇÜK 1)
- [x] Süre sınırı testi yük altında kararlıdır: duvar saati payı +1000 ms ve okuma sayısı `timeoutMs/50 + 2` ile sınırlı. (KÜÇÜK 2)
- [x] PROOF üst tablosunda "Tur" hücresi 1–3. (KÜÇÜK 4)
- [x] İki `scripts/` kopyası birebir aynıdır.

### Önce (kırmızı, kod bf3e7e6)
`capture-page.mjs` bf3e7e6 ile birebir aynıyken (`git show` + `diff` eşit), yeni test:
```
node --test --test-name-pattern="bayat" capture-page.selftest.mjs
✖ waitForDevToolsActivePort: okuma başarılı ama içerik geçersizse bayat okuma hatası raporlanmaz
  operator: 'doesNotMatch'
ℹ tests 1  ℹ pass 0  ℹ fail 1  ℹ skipped 0        (çıkış kodu 1)
```

### Sonra (yeşil)
Düzeltme: içerik ayrıştırılmadan önce `lastErr = undefined`.
```
node --test --test-name-pattern="bayat" capture-page.selftest.mjs   → tests 1, pass 1, fail 0 (çıkış 0)
node .claude/skills/prove-it/scripts/capture-page.selftest.mjs      → tests 24, pass 24, fail 0, skipped 0 (çıkış 0)
node .agents/skills/prove-it/scripts/capture-page.selftest.mjs      → tests 24, pass 24, fail 0, skipped 0 (çıkış 0; üçüncü koşu)
node --test tests/kur.test.mjs                                      → tests 29, pass 29, fail 0, skipped 0 (çıkış 0)
cmp (capture-page.mjs ve capture-page.selftest.mjs, iki kopya)      → eşit (çıkış 0)
```
Not: `.agents` kopyasının ilk iki koşusunda tarayıcılı testlerden biri ya da ikisi ("izolasyon...", "--media...", "temizlik...") makine yüküyle `Page.navigate` zaman aşımına düştü (makinede eşzamanlı çok sayıda tarayıcı süreci vardı). Dosya `.claude` kopyasıyla bayt bayt aynı ve o kopya geçti; her koşuda başarısız olan test değişti; üçüncü koşu 24/24. Yük kaynaklı kararsızlık, bu turun değişikliğiyle ilgisiz.

SHA256 (iki kopya aynı): capture-page.mjs 2e4287748bbffdaece8835213befc322ae13354f176fa1c9658b48bba107de3d; capture-page.selftest.mjs 1aeb2f5801020b36ee1ed9d7970fd3255c06215948eef0a6fa47b827a4653ccc

### Orkestratör doğrulaması (Tur 3)
- [x] `.claude` selftest: 24/24, atlanan 0, çıkış 0. `tests/kur.test.mjs`: 29/29, çıkış 0.
- [x] `.agents` selftest ilk koşuda 22/24 verdi (2 tarayıcılı test, makinede ~29 tarayıcı süreci açıkken). Aynı dosyayla hemen ardından yapılan koşu 24/24, çıkış 0. Dosya `.claude` kopyasıyla birebir aynı ve o kopya aynı koşuda yeşildi; bu düşüş yük kaynaklı kararsızlık. Yazar da aynı kararsızlığı gördü.
- [x] `git diff --no-index --quiet` ile iki `scripts/` dizini birebir aynı (çıkış 0).
- [x] Diff okundu: başarılı okumadan sonra `lastErr = undefined` (tek satır) ve testler.
- [x] Gizlilik taraması: kanıt dizininde ve iki `scripts/` kopyasında proje adı, özel ajan adı ya da makineye özel yol yok.

## Kapsam dışı / bilinen eksikler
- Gerçek bir Windows değiştir-yeniden adlandır yarışı üretilmedi; davranış enjekte edilen `readFile` ile birim düzeyinde gösterildi.
- `node --test tests/` (dizin argümanı) bu makinedeki Node sürümünde dizini dosya sayıp başarısız oluyor; `tests/kur.test.mjs` doğrudan koşuldu.

## Yeniden üretme
1. Bu turun commit'ini checkout et (SHA: REVIEW-<n>.md başlığı / PR head'i).
2. `node --test .claude/skills/prove-it/scripts/capture-page.selftest.mjs` ve `.agents` kopyası için aynısı; ardından `node --test tests/kur.test.mjs`.
