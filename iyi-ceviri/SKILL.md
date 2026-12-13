---
name: iyi-ceviri
description: İngilizceden Türkçeye ya da Türkçeden İngilizceye her çeviri yaptığında kullan (e-posta, mesaj, web metni, uygulama arayüzü, altyazı, makale, ürün açıklaması, sosyal medya postu, belge). Kullanıcı "çevir", "Türkçesi ne", "İngilizcesi ne", "translate", "İngilizceye aktar", "yerelleştir" dediğinde de kullan. Kelimeyi değil anlamı çevirir; deyimi, hitabı (sen/siz), birimi, tarih ve sayı biçimini, terimleri hedef dile uyarlar; "-mekte olan", edilgen yığını, "sahip olmak", iyelik zinciri, birebir deyim gibi çeviri kokusunu temizler.
---

# İyi Çeviri

Amaç: okur metnin çeviri olduğunu fark etmesin. Çeviri hedef dilde baştan yazılmış gibi okunsun ve kaynakla aynı şeyi söylesin: ne eksik, ne fazla.

Bu skill kaynak dilden taşınan izlere bakar: cümle yapısı, deyim, hitap, birim, terim. Çıkan Türkçe metnin genel üslubu `dogal-yaz`, yazımı ve noktalaması `turkce-imla` skill'inin işidir; çeviri bittikten sonra onların son kontrolü de geçerlidir.

## Dosyalar

- `references/kokular.md`: İngilizceden Türkçeye 20, Türkçeden İngilizceye 8 çeviri kokusu, her biri önce/sonra örnekli. Bir cümlenin "çeviri gibi" durduğunu sezip sebebini bulamadığında buna bak.
- `references/yerellestirme.md`: hitap, birim, tarih, saat, sayı, para, deyim ve kültürel göndermeler; metin türüne göre kurallar (arayüz, altyazı, pazarlama, teknik, resmî ve hukuki metin). Metin bu türlerden biriyse çeviriye başlamadan ilgili bölümü oku.
- `references/sozluk.md`: yanıltıcı benzer kelimeler (actually, eventually, sympathetic, billion…), yerleşik bilişim ve sosyal medya terimleri, çevrilmeyecekler. Bir terimin karşılığından emin değilsen buna bak.

## İş akışı

1. **Okuru ve yeri belirle.** Çeviriyi kim, nerede okuyacak: uygulama ekranı, Instagram, müşteri e-postası, resmî yazı, altyazı? Kullanıcı söylemediyse kaynağın tonundan çıkar. Hitabı burada seç (aşağıda) ve metnin sonuna kadar koru.
2. **Anla, sonra yaz.** Cümleyi ya da paragrafı anla, sonra kaynağa kelime kelime bakmadan hedef dilde nasıl söyleneceğini yaz. Cümle sırası, cümle sayısı, sözcük türü değişebilir: iki cümleyi birleştir, uzun cümleyi böl, isimleri fiile çevir.
3. **Kaynakla karşılaştır.** Sayı, isim, tarih, olumsuzluk, kesinlik derecesi (must / should / may / might), zaman ve kimin neyi yaptığı aynı mı? Atlanan ya da eklenen bilgi var mı?
4. **Son kontrolü yap** (aşağıda), bulduğunu düzelt.
5. **Teslim et.** Yalnızca çeviriyi ver; "İşte çeviriniz" gibi giriş yok. Gerekiyorsa altına en fazla 3 kısa not: karşılığı olmayan kelime oyunu, kararsız kaldığın terim, dönüştürdüğün birim ya da kaynaktaki bariz bir hata. Kullanıcı "sadece çevir" dediyse not da yok.

**Tek kelime ya da kısa ifade** ("X'in Türkçesi ne?"): en yaygın karşılığı ver; anlam bağlama göre değişiyorsa en fazla iki alternatifi hangi durumda kullanılacağıyla birlikte yaz.

**Kullanıcının çevirisini düzeltirken:** anlam hatalarını önce, koku ve üslubu sonra düzelt. Düzeltilmiş metni ver, ardından en fazla 3 maddede en önemli değişiklikleri söyle.

## Temel ilkeler

- **Anlamı çevir, kelimeyi değil.** "I'm afraid we can't make it" → "Maalesef gelemeyeceğiz", "Korkarım…" değil.
- **Ne ekle ne çıkar.** Kaynaktaki belirsizliği kendin çözme, kesin olmayanı kesinleştirme ("may" → "-ebilir", "-ecek" değil). Kaynakta yanlış gördüğün bir bilgiyi sessizce düzeltme; olduğu gibi çevir ve notta belirt.
- **Tonu koru.** Resmî metin resmî, samimi metin samimi, esprili metin esprili kalır. Türkçeye çevirirken metni ciddileştirip uzatma, İngilizceye çevirirken resmîleştirme.
- **Okur hedef dilde yaşıyor.** Tarih, sayı, saat biçimi hedef dile göre yazılır. Birim ve kültürel göndermeler metin türüne göre uyarlanır (`yerellestirme.md`).
- **Yerleşik terimi kullan.** Türkçede oturmuş bir karşılık varsa onu yaz ("dosya", "ayarlar", "önbellek"). Oturmuş karşılık yoksa uydurma Türkçe kelime yazma; terimi olduğu gibi bırak ve gerekirse ilk geçtiği yerde parantezde kısaca açıkla. Bir terimi seçtiysen metnin sonuna kadar aynısını kullan.
- **Özel adları çevirme.** Marka, ürün, şirket, kişi adı, kod, komut, değişken, dosya yolu ve URL aynen kalır. Kitap, film, dizi adlarının Türkiye'de yayımlanmış bir adı varsa onu kullan; bilmiyorsan özgün adı bırak.
- **Emin değilsen gizleme.** Bilmediğin bir deyimi ya da terimi tahminle çevirdiysen bunu notta söyle.

## Hitap: sen mi, siz mi?

İngilizce "you" ikisini de karşılar. Karar çeviriye başlamadan verilir.

| Durum | Hitap |
|---|---|
| Kullanıcı ya da markanın mevcut Türkçe metinleri belirlemişse | Onlarınki |
| Uygulama, oyun, sosyal medya, genç kitle, samimi kaynak metin | sen |
| Banka, sağlık, kamu, hukuk, kurumsal yazışma, müşteri e-postası, yaşlı kitle | siz |
| Arayüzde düğme ve menü | Emir kipi, zamirsiz: "Kaydet", "Devam et", "İptal" |
| Emin değilsen | siz (yanlış "sen" saygısız durur, yanlış "siz" yalnızca mesafeli) |

Bir metinde iki hitabı karıştırma. "Siz" seçtiysen emir kipi "-in / -ın" olur ("Tıklayın"); "-ınız" eki ("tıklayınız") yalnızca resmî yazışmada.

Türkçeden İngilizceye çevirirken sen/siz farkı kaybolur. Resmiyeti kelime seçimiyle ver: "Could you send…" ile "Send me…" arasındaki fark gibi.

## Kısa koku listesi

Ayrıntı ve örnekler: `references/kokular.md`.

**İngilizceden Türkçeye**
1. "-mekte olan / -mekte olduğu": "çalışmakta olan süreç" → "çalışan süreç".
2. Edilgen yığını: "Tavsiye edilmektedir", "…ması gerekmektedir" → "Öneririz", "…manız gerekiyor".
3. "sahip olmak": "Uygulama üç moda sahiptir" → "Uygulamada üç mod var".
4. İyelik zinciri: "kullanıcının hesabının güvenlik ayarlarının" → "hesap güvenlik ayarları".
5. Birebir deyim: "günün sonunda", "masaya getirmek", "bir üst seviyeye taşımak", "fark yaratmak" → "sonuçta", "katmak", ne değiştiğini somut söylemek.
6. Gereksiz zamir: "Siz şifrenizi değiştirebilirsiniz" → "Şifrenizi değiştirebilirsiniz".
7. Her "a / the" için "bir / bu": "Bir kullanıcı bir dosya yüklediğinde" → "Dosya yüklendiğinde".
8. "tarafından": "Rapor ekip tarafından hazırlandı" → "Raporu ekip hazırladı".
9. "…, ki bu da": "…, ki bu da hız kazandırır" → "Böylece hız kazanırsınız".
10. "-ebilir" ve "yardımcı olmak" yığını: "zaman kazanmanıza yardımcı olabilir" → "zaman kazandırır".
11. "-acaktır" ile genel durum: "Kaydet'e tıklamak pencereyi kapatacaktır" → "Kaydet'e tıklayınca pencere kapanır".
12. Gereksiz çoğul: "birçok kullanıcılar", "fotoğraflar yükleyebilirsiniz" → "birçok kullanıcı", "fotoğraf yükleyebilirsiniz".
13. "Lütfen" ve "herhangi bir" fazlası: "Lütfen herhangi bir sorunuz olursa…" → "Sorunuz olursa…".
14. "-ması/-mesi" isim-fiil yığını: "formun doldurulmasının tamamlanması" → "formu doldurmanız".
15. İngilizce söz dizimi: uzun özneli, yan cümleleri sona yığılmış cümleler; Türkçede fiil sondadır, ağır bilgi başa gelir.
16. "olarak" ve "için" fazlası: "bir tasarımcı olarak, sizin için…" → sık tekrar ediyorsa at.
17. Ölçü ve biçim: "50%", "3.5", "1,000", "03/04/2026", "3 PM" → "%50", "3,5", "1.000", "4 Mart 2026", "15.00".
18. İngilizce noktalama ve büyük harf: "A, B, ve C" (Oxford virgülü), düğme ve başlıkta her kelimeyi büyük yazmak ("Hesap Ayarlarını Düzenle").
19. Abartılı sıfatın birebiri: "amazing, incredible, exciting" → "harika, inanılmaz, heyecan verici" her cümlede; Türkçe pazarlama dili bu yoğunlukta sıfat kullanmaz.
20. Yanıltıcı benzer: "actually = aktüel", "eventually = eventüel", "sympathetic = sempatik", "billion = bilyon" (`sozluk.md`).

**Türkçeden İngilizceye**
21. Kalıp sözün birebiri: "Kolay gelsin" → "May it come easy" değil, bağlama göre ya da hiç.
22. "o" zamirinde cinsiyet tahmini: adı ya da "they" kullan, bilmediğin cinsiyeti uydurma.
23. Article eksikliği ya da fazlası: "I sent file to client" → "I sent the file to the client".
24. Türkçe uzun cümleyi tek İngilizce cümlede tutmak: "-ip, -erek, -dıktan sonra" zincirini böl.
25. "-miş" kipini kaybetmek: "Toplantı iptal olmuş" → "Apparently the meeting's been cancelled".
26. Aşırı resmiyet: "Bilgilerinize sunarım", "Gereğinin yapılmasını arz ederim" → "For your information", "Please…" ya da kısa, doğrudan cümle.
27. Unvan ve hitap: "Ahmet Bey", "Hocam", "Sayın" → "Mr. Yılmaz", ad, ya da "Dear Ahmet Yılmaz".
28. Zaman kayması: geniş zaman ve "-iyor" her yerde simple present'e çevrilmez ("Yarın geliyorum" → "I'm coming tomorrow").

## Son kontrol

Çeviriyi vermeden önce sırayla sor. Her "evet" bir düzeltme demek.

1. Kaynaktaki bir sayı, isim, tarih, olumsuzluk ya da koşul eksik, fazla ya da değişmiş mi? → Kaynağa göre düzelt.
2. Kesinlik derecesi kaymış mı ("may" → "-ecek", "should" → "zorunludur")? → Kaynağınkine çek.
3. Hitap karışmış mı, ya da metnin türüne uymuyor mu? → Tek hitaba indir.
4. Sesli okununca "çeviri" diye duran bir cümle var mı (fiil ortada, "-mekte olan", "tarafından", "sahip", "ki bu da", iyelik zinciri)? → Türkçe söz dizimiyle yeniden kur.
5. Birebir çevrilmiş deyim ya da kalıp söz var mı? → Hedef dildeki karşılığını kullan; karşılığı yoksa anlamını düz söyle.
6. Sayı, tarih, saat, yüzde, para kaynak dilin biçiminde mi kalmış? → Hedef dilin biçimine çevir.
7. Birim ve kültürel gönderme okura yabancı mı (inç, mil, Fahrenheit, Thanksgiving, "junior year")? → `yerellestirme.md`'ye göre uyarla ya da açıkla.
8. Aynı terim metnin farklı yerlerinde farklı mı çevrilmiş? → Birini seç, hepsini o yap.
9. Özel ad, kod, değişken, yer tutucu (`{name}`, `%s`) çevrilmiş ya da bozulmuş mu? → Aynen geri koy; Türkçe ek gerekiyorsa cümleyi ek almayacak şekilde kur.
10. Türkçeden İngilizceye çeviride cinsiyet tahmin edilmiş ya da kalıp söz birebir çevrilmiş mi? → Adı ya da "they" kullan; kalıp sözü durumun İngilizcedeki karşılığıyla yaz.
11. Kaynakta olmayan açıklama, yorum ya da "daha iyi" bir bilgi eklenmiş mi? → Çıkar; gerekiyorsa notta söyle.
12. Çevirinin üstünde "İşte çeviri" ya da altında 3'ten fazla not var mı? → Sil.
