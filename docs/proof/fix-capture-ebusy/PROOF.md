# KANIT — fix-capture-ebusy

| Görev | Tür | Aralık | Tur | Yazar modeli |
|---|---|---|---|---|
| capture-page: DevToolsActivePort okumasında geçici EBUSY/EPERM/ENOENT dayanıklılığı | mantık | ed25dca..bu turun commit'i | 1 | sonnet |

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

## Kapsam dışı / bilinen eksikler
- Gerçek bir Windows değiştir-yeniden adlandır yarışı üretilmedi; davranış enjekte edilen `readFile` ile birim düzeyinde gösterildi.
- `node --test tests/` (dizin argümanı) bu makinedeki Node sürümünde dizini dosya sayıp başarısız oluyor; `tests/kur.test.mjs` doğrudan koşuldu.

## Yeniden üretme
1. Bu turun commit'ini checkout et (SHA: REVIEW-<n>.md başlığı / PR head'i).
2. `node --test .claude/skills/prove-it/scripts/capture-page.selftest.mjs` ve `.agents` kopyası için aynısı; ardından `node --test tests/kur.test.mjs`.
