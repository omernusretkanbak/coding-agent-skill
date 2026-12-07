# REVIEW-2 — fix-capture-ebusy (inceleyici: Fable 5.2), aralık ed25dca..bf3e7e6

SKOR: 4 · KARAR: DUZELTME_GEREKLI.

- Kod yaması doğru, dar kapsamlı ve testlerle korunuyor. Altı mutasyonun altısını da testler yakaladı.
- REVIEW-1'in ÖNEMLİ bulgusu ile KÜÇÜK 1–4 kapandı.
- İnceleyicinin kendi koşusu: 23/23 + 23/23 + 29/29 geçti; iki kopya eşit.

## ENGELLEYICI
YOK

## ONEMLI
1. **REVIEW-1 başlığında özel ajan adı.** `REVIEW-1.md:1` başlığına özel bir ajan adı girmiş. Deponun rol adı `fabrika-inceleyici`; REVIEW başlıkları `# REVIEW-n — <görev-adı>` biçiminde. Başlık düzeltilmeli; ad ara commit'te kaldığı için PR squash ile birleşmeli.

## KUCUK
1. **`lastErr` sıfırlanmıyor.** `capture-page.mjs:379,389`'da başarılı okumadan sonra `lastErr` temizlenmiyor; geçersiz içerikle zaman aşımına düşülürse mesaj bayat hata kodunu gösterir.
2. **Süre testi yükte kırılabilir.** Süre sınırı testindeki +250 ms duvar saati payı yüklü makinede aralıklı kırmızı verebilir.
3. **PR gövdesi Tur 1'de kalmış.** Tur 2 değişikliği gövdede yok.
4. **PROOF tablosu güncel değil.** Üst tablodaki "Tur" hücresi 1 kalmış.
5. **`cause` sürüm sınırı (bilgi).** `cause` Node 16.9+ ister; eski Node'da seçenek yok sayılır, hata kodu mesajda yine görünür.
6. **ENOENT bildirimi (bilgi).** ENOENT'in son hata olarak raporlanması doğru tanıdır, işlem gerekmez.
