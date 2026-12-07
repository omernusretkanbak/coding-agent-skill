# REVIEW-1 — fix-capture-ebusy (inceleyici: Fable 5.2), aralık ed25dca..bbb6a98

SKOR: 4 · KARAR: DUZELTME_GEREKLI.

Yama doğru ve dar kapsamlı; iki kopya eşit. Testler 19/19 + 19/19 + 29/29 geçti; mutasyonlar iddiayı doğruluyor. Tek ÖNEMLİ bulgu, kalıcı EBUSY/EPERM'in yanıltıcı bir zaman aşımı mesajının arkasında kaybolması.

## ENGELLEYICI
YOK

## ONEMLI
1. **Kalıcı okuma hatası zaman aşımında kayboluyor.** `capture-page.mjs:376-388` (iki kopyada da):
   - Kalıcı `EBUSY`/`EPERM`, zaman aşımında "DevToolsActivePort dosyası zaman aşımına uğradı (tarayıcı başlamamış olabilir)" mesajına dönüşüyor; hata kodu ve özgün mesaj kayboluyor.
   - Windows'ta gerçek erişim reddi çoğunlukla `EPERM` olarak gelir. Yamadan önce bu hata hemen ve açık koduyla düşüyordu; artık tarayıcı başlamış ve dosya varken "tarayıcı başlamamış olabilir" diye raporlanıyor. "Gerçek hatayı yutmamalı" gereksinimi bu yolda karşılanmıyor.
   - Düzeltme: `waitForPageTarget`'taki `lastErr` kalıbı. Catch'te `lastErr` saklanır; zaman aşımı mesajına `son okuma hatası: <code>` eklenir ya da hata `cause` olarak bağlanır. Kalıcı EBUSY için mesajda kodu arayan bir test eklenir.

## KUCUK
1. **Üç kodun yalnız biri sınanıyor.** Yeniden deneme yalnız `EBUSY` ile test ediliyor; `EPERM` ya da `ENOENT` kümeden çıkarılsa hiçbir test kırmızıya dönmez. Üç kod tek testte döngüyle sınanmalı.
2. **Zaman aşımı sınırı testsiz.** Kalıcı geçici hatanın zaman aşımına düştüğünü ve sürenin `timeoutMs`'i aşmadığını sınayan bir test yok.
3. **"Önce" kırmızısı davranıştan gelmiyor.** PROOF'taki kırmızı, export eksikliğinden (`is not a function`) çıkıyor. Yeniden deneme kaldırılmış kodla alınan davranışsal kırmızı eklenmeli.
4. **Model bilgisi tutarsız görünüyor.** Commit `Co-Authored-By: Claude Opus 5.5` diyor, PROOF yazar modelini `sonnet` diyor. Commit'i orkestratör (Opus) atar, kodu yazar (Sonnet) yazar; bu ayrım PROOF'ta açıkça yazılmalı.
5. **Yarım içerik geçerli port sayılıyor.** Yamadan önce de var, kapsam dışı: yarım içerik `12` geçerli port sayılıyor. Ayrı iş.
