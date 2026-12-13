# İyi Çeviri

Claude'un İngilizce ile Türkçe arasında kelimeyi değil anlamı çevirmesi için bir skill. / A Claude skill for English↔Turkish translation that carries the meaning, not the words.

[Türkçe](#türkçe) · [English](#english)

---

## Türkçe

İyi Çeviri, Claude İngilizceden Türkçeye ya da Türkçeden İngilizceye her çeviri yaptığında devreye girer. Amacı, çevirinin hedef dilde baştan yazılmış gibi okunması ve kaynakla aynı şeyi söylemesidir. "-mekte olan", "tarafından", "sahip olmak", "…, ki bu da", iyelik zinciri, her cümlede "lütfen" ve "herhangi bir", "günün sonunda" gibi birebir deyimler, "50%", "3.5", "3 PM" gibi İngilizce biçimler ve "actually = aktüel", "billion = bilyon" gibi yanıltıcı benzerler gibi çeviri kokularını temizler. Hitabı (sen/siz) metnin türüne göre seçip sonuna kadar korur; inç, mil, Fahrenheit ve ABD ölçü bardağını okura göre dönüştürür; arayüz, altyazı, pazarlama, teknik ve hukuki metin için ayrı kurallar uygular. Türkçeden İngilizceye çeviride "Kolay gelsin", "Bilgilerinize sunarım" gibi kalıpları birebir çevirmez, "o" zamirinde cinsiyet tahmin etmez, "-miş" kipini korur.

[Doğal Yaz](https://github.com/grafideir/dogal-yaz) ve [Türkçe İmla](https://github.com/grafideir/turkce-imla) ile birlikte kullanmak için tasarlandı: İyi Çeviri kaynak dilden taşınan izlere, Doğal Yaz genel üsluba, Türkçe İmla yazıma bakar.

### İçerik

```
iyi-ceviri/
├── SKILL.md                 iş akışı, temel ilkeler, sen/siz tablosu, 28 kokunun kısa listesi, son kontrol
└── references/
    ├── kokular.md           28 çeviri kokusu (20 EN→TR, 8 TR→EN), önce/sonra örnekli
    ├── yerellestirme.md     tarih, sayı, para, birimler, kültürel göndermeler, deyim tabloları, metin türleri
    └── sozluk.md            yanıltıcı benzerler, bilişim ve sosyal medya terimleri, çevrilmeyecekler
tests/                       skill'li ve skill'siz karşılaştırma (bkz. tests/SONUC.md)
```

### claude.ai'ye kurulum
1. [Son sürüm sayfasından](https://github.com/grafideir/iyi-ceviri/releases/latest) `iyi-ceviri.zip` dosyasını indir. Açmana gerek yok.
2. claude.ai'de **Ayarlar → Yetenekler (Capabilities) → Skills** bölümünü aç.
3. **Skill yükle** ile zip dosyasını seç.

Sürüm sayfasında zip yoksa: repoyu indir, içindeki `iyi-ceviri` klasörünü zip'le ve onu yükle.

### Claude Code'a kurulum
Tüm projelerde kullanmak için:
```bash
git clone https://github.com/grafideir/iyi-ceviri.git
mkdir -p ~/.claude/skills
cp -r iyi-ceviri/iyi-ceviri ~/.claude/skills/
```
Sadece bir projede kullanmak için `iyi-ceviri` klasörünü o projedeki `.claude/skills/` içine kopyala.

### Test
Sekiz çeviri isteği (arayüz, müşteri e-postası, Instagram postu, tarif, deyimli konuşma, teknik metin, Türkçeden İngilizceye iş mesajı, rapor cümlesi) skill'li ve skill'siz çevrildi. Skill'siz çevirilerde 18 çeviri kokusu sayıldı, skill'lilerde 1. Skill'siz çeviri tarifte ABD ölçü bardağını "su bardağı" yaptı (tarif tutmaz), İngilizce mesajda "Deniz Hanım"ı "Ms. Deniz" diye yazdı ve "kolay gelsin"i çevirdi. Skill'li çevirinin kaçırdığı tek koku ("bir üst seviyeye taşımak") testten sonra listeye eklendi. Ayrıntı: [tests/SONUC.md](tests/SONUC.md).

### Lisans
MIT, bkz. [LICENSE](LICENSE).

---

## English

İyi Çeviri ("good translation") loads whenever Claude translates between English and Turkish. The goal is a translation that reads as if it had been written in the target language and says exactly what the source says. It removes translationese: Turkish calques of English structures ("-mekte olan", "tarafından", "sahip olmak" for *have*, ", ki bu da" for *which*, possessive chains), "lütfen" and "herhangi bir" in every sentence, word-for-word idioms ("günün sonunda" for *at the end of the day*), English number and time formats ("50%", "3.5", "3 PM") and false friends ("actually", "eventually", "billion"). It picks the informal or formal *you* (sen/siz) based on the type of text and sticks to it, converts inches, miles, Fahrenheit and US cups when the reader needs to act on them, and has separate rules for UI strings, subtitles, marketing, technical and legal text. Translating Turkish into English, it doesn't render set phrases like "Kolay gelsin" literally, doesn't guess a gender for the genderless "o", and keeps the hearsay sense of "-miş" ("apparently"). The skill's instructions are in Turkish.

It's designed to work alongside [Doğal Yaz](https://github.com/grafideir/dogal-yaz) and [Türkçe İmla](https://github.com/grafideir/turkce-imla): İyi Çeviri handles what leaks over from the source language, Doğal Yaz the overall style, Türkçe İmla the spelling.

### Install on claude.ai
1. Download `iyi-ceviri.zip` from the [latest release](https://github.com/grafideir/iyi-ceviri/releases/latest). No need to unzip it.
2. On claude.ai, open **Settings → Capabilities → Skills**.
3. Choose **Upload skill** and pick the zip.

If the release has no zip, download the repo, zip the inner `iyi-ceviri` folder and upload that.

### Install in Claude Code
```bash
git clone https://github.com/grafideir/iyi-ceviri.git
mkdir -p ~/.claude/skills
cp -r iyi-ceviri/iyi-ceviri ~/.claude/skills/
```

### Test
Eight translation requests (UI strings, a customer email, an Instagram post, a recipe, idiomatic speech, technical text, a Turkish-to-English work message, a report sentence) were run with and without the skill. We counted 18 instances of translationese without the skill and 1 with it. Without the skill, the recipe turned US cups into Turkish water glasses ("su bardağı") (the recipe wouldn't work), and the English message addressed "Deniz Hanım" as "Ms. Deniz" and translated "kolay gelsin" literally. The one pattern the skill missed ("take it to the next level") was added to the list after the test. Details: [tests/SONUC.md](tests/SONUC.md).

### License
MIT, see [LICENSE](LICENSE).
