# Doğal Yaz

Claude'un yazdığı metinlerin yapay zekâ kokmaması için bir skill. / A Claude skill that keeps writing from sounding AI-generated.

[Türkçe](#türkçe) · [English](#english)

---

## Türkçe

Doğal Yaz, Claude'dan metin istediğin her seferinde devreye girer: e-posta, sosyal medya postu, video senaryosu, rapor, web metni. 29 evrensel ve 16 Türkçeye özgü yapay zekâ yazısı kalıbından kaçınır ("önem arz etmektedir", "söz konusu", "-mektedir" yığını, "Sonuç olarak" kapanışları gibi), türe göre ek kurallar uygular ve metni vermeden önce son kontrol yapar. Kendi verdiğin bir metni "insanlaştır" dediğinde de aynı listeyle düzeltir.

### İçerik

```
dogal-yaz/
├── SKILL.md                 iş akışı, kalıp listesi, son kontrol
├── THIRD_PARTY_LICENSE      humanizer'ın MIT lisans notu
└── references/
    ├── kaliplar.md          45 kalıp, her biri önce/sonra örnekli
    ├── turler.md            e-posta, sosyal medya, video senaryosu, rapor, web metni
    └── ses.md               kullanıcının sesi + insan eliyle yazılmış Türkçe örneklerden üslup ölçütü
tests/                       skill'li ve skill'siz karşılaştırma (bkz. tests/SONUC.md)
```

### claude.ai'ye kurulum
1. Repoyu indir (Code → Download ZIP) ve içindeki `dogal-yaz` klasörünü tek başına zip'le. Zip'in içinde doğrudan `dogal-yaz/SKILL.md` ve `dogal-yaz/references/` olmalı.
2. claude.ai'de **Ayarlar → Yetenekler (Capabilities) → Skills** bölümünü aç.
3. **Skill yükle** ile zip dosyasını seç.

### Claude Code'a kurulum
Tüm projelerde kullanmak için:
```bash
git clone https://github.com/Klaydeir/dogal-yaz.git
mkdir -p ~/.claude/skills
cp -r dogal-yaz/dogal-yaz ~/.claude/skills/
```
Sadece bir projede kullanmak için `dogal-yaz` klasörünü o projedeki `.claude/skills/` içine kopyala. Claude Code'u yeniden başlattığında skill yüklenir.

### Kendi sesini ekle
`references/ses.md` yazım tarzını tutar. Beğendiğin 3-5 kendi metnini Claude'a verip "bunlardan ses profilimi çıkar ve ses.md'ye yaz" demen yeterli.

### Test
Aynı 5 istek skill'li ve skill'siz yazdırıldı. Skill'siz metinlerde 6 emoji, 22 kalın yazı işareti ve "Umarım iyisinizdir", "kapsamında", "Sadece … değil" gibi kalıplar vardı; skill'li metinlerde hiçbiri yoktu. Ayrıntı: [tests/SONUC.md](tests/SONUC.md).

### Kaynak ve lisans
[Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) sayfasına ve MIT lisanslı [humanizer](https://github.com/blader/humanizer) skill'ine dayanır; Türkçeye özgü kalıplar ve tür kuralları bu repoya aittir. Lisans: MIT, bkz. [LICENSE](LICENSE).

---

## English

Doğal Yaz ("write naturally") loads whenever you ask Claude to write: emails, social posts, video scripts, reports, web copy. It avoids 29 general and 16 Turkish-specific AI-writing patterns, applies per-genre rules, and runs a final self-check before handing over the text. It also "humanizes" text you give it. The skill's instructions are in Turkish and it works for Turkish and English writing.

### Install on claude.ai
1. Download the repo (Code → Download ZIP) and zip the `dogal-yaz` folder on its own. It should contain `dogal-yaz/SKILL.md` and `dogal-yaz/references/` at its top level.
2. On claude.ai, open **Settings → Capabilities → Skills**.
3. Choose **Upload skill** and pick the zip.

### Install in Claude Code
For all projects:
```bash
git clone https://github.com/Klaydeir/dogal-yaz.git
mkdir -p ~/.claude/skills
cp -r dogal-yaz/dogal-yaz ~/.claude/skills/
```
For a single project, copy the `dogal-yaz` folder into that project's `.claude/skills/`. The skill loads the next time Claude Code starts.

### Add your own voice
`references/ses.md` holds the writing voice. Give Claude 3-5 texts you wrote and ask it to build your voice profile into that file.

### Credits and license
Based on [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and the MIT-licensed [humanizer](https://github.com/blader/humanizer) skill; the Turkish-specific patterns and genre rules are original to this repo. MIT licensed, see [LICENSE](LICENSE).
