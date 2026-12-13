# Test: skill'li ve skill'siz karşılaştırma

Tarih: 2026-12-13. Model: Claude Sonnet. Aynı 8 çeviri isteği (`istekler.md`) iki ayrı oturumda yapıldı: biri skill olmadan (`skillsiz.md`), biri skill talimatlarıyla (`skilli.md`).

## Çeviri kokusu sayımı

| Koku | Skill'siz | Skill'li |
|---|---|---|
| Arayüzde "lütfen", "-acaktır", her kelimesi büyük düğme ("Değişiklikleri Kaydet") (1) | 3 | 0 |
| "şu anda", "herhangi bir", "iletişime geçmekten çekinmeyin", "geri dönüş yapacaktır" (2) | 4 | 0 |
| Abartılı sıfatın birebiri: "Muhteşem", "inanılmaz bir titizlikle" (3) | 2 | 0 |
| Birebir deyim: "günün sonunda" (5), "bir üst seviyeye taşıyacak" (3) | 2 | 1 (3. istekte, aşağıya bkz.) |
| "tarafından" (6) | 1 | 0 |
| Tarifte yanlış ölçü: "2 su bardağı" (≈400 ml, olması gereken 480 ml), "1 çay kaşığı" (5 ml'den küçük) (4) | 2 | 0 |
| TR→EN: kalıp sözün birebiri ("hope your work is going well"), yanlış hitap ("Ms. Deniz"), anlamsız "For your information.", "-miş" kipinin kaybı (7) | 4 | 0 |
| **Toplam** | **18** | **1** |

8. istekteki tuzaklarda (billion, eventually, actually, sensible, %, ondalık) iki çeviri de doğruydu: "1,2 milyar dolar", "sonunda", "aslında", "mantıklı / makul".

## Gözlemler

- **Arayüz (1):** skill'siz çeviri "lütfen"i, İngilizce büyük harf düzenini ve "silecektir" kalıbını taşıdı. Skill'li çeviri "tıklayınca … silinir" dedi ve seçtiği hitabı (siz) notta söyledi.
- **Müşteri e-postası (2):** skill'siz çeviri cümle cümle doğru ama dört kalıbın hepsini taşıdı. Skill'li çeviri dört kısa cümle: "Sorunuz olursa bize yazın."
- **Tarif (4):** skill'siz çeviri "su bardağı" ve "çay kaşığı" dedi; ikisi de ABD ölçüsünden küçük, tarif tutmaz. Skill'li çeviri ml verdi ve nedenini notta açıkladı.
- **Deyimler (5):** "piece of cake" ve "ball in their court" iki tarafta da doğru. "At the end of the day" skill'sizde "günün sonunda" kaldı, skill'lide "sonuçta"; "over the moon" skill'lide "etekleri zil çaldı".
- **TR→EN (7):** en büyük fark burada. Skill'siz çeviri "Deniz"i soyadı sanıp "Ms. Deniz" yazdı, "kolay gelsin"i çevirdi, "Bilgilerinize sunarım"ı tek başına "For your information." yaptı ve "iptal olmuş"taki duyulan bilgiyi kaybetti. Skill'li çeviri "Hi Deniz", "Apparently the meeting's been cancelled" yazdı, kalıpları attı.
- **Hata (3):** ilk denemede skill'li çeviri de "tarzını bir üst seviyeye taşıyacak" yazdı. Bu deyim skill'in listesinde yoktu; `kokular.md` 5. maddeye ve `SKILL.md` kısa listeye eklendi. İkinci denemede "bir adım öteye taşıyor" çıktı: daha doğal ama hâlâ kaynağa yakın. Pazarlama metninde ses tamamen oturmuyor; kullanıcının marka sesi verilirse daha iyi sonuç beklenir.
- **Notlar:** skill'li çeviri 8 istekten 4'ünde kısa not ekledi (hitap seçimi, birim dönüşümü, atılan kalıplar). Hiçbirinde "İşte çeviriniz" girişi yok.
