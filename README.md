# grafideir-skills

Claude için yazdığım skill'ler. / Claude skills I've written.

[Türkçe](#türkçe) · [English](#english)

## Skill'ler / Skills

| Skill | Ne yapar / What it does |
|---|---|
| [insan-gibi-yaz](skills/insan-gibi-yaz/SKILL.md) | Her metin isteğinde devreye girer; 29 evrensel ve 16 Türkçeye özgü yapay zekâ yazısı kalıbından kaçınır, türe göre (e-posta, post, video senaryosu, rapor) kural uygular, son kontrol yapar. [Test sonuçları](tests/insan-gibi-yaz/SONUC.md) / Loads on every writing request; avoids 29 general and 16 Turkish-specific AI-writing patterns, applies per-genre rules, runs a final self-check. |

```
skills/insan-gibi-yaz/
├── SKILL.md                 iş akışı, kalıp listesi, son kontrol
└── references/
    ├── kaliplar.md          45 kalıp, her biri önce/sonra örnekli
    ├── turler.md            e-posta, sosyal medya, video senaryosu, rapor, web metni
    └── ses.md               kullanıcının kendi yazım tarzı
```

---

## Türkçe

### claude.ai'ye kurulum
1. [Releases](https://github.com/Klaydeir/grafideir-skills/releases) sayfasından `insan-gibi-yaz.zip` dosyasını indir ya da skill klasörünü kendin zip'le. Zip'in içinde doğrudan `insan-gibi-yaz/SKILL.md` ve `insan-gibi-yaz/references/` olmalı.
2. claude.ai'de **Ayarlar → Yetenekler (Capabilities) → Skills** bölümünü aç.
3. **Skill yükle** ile zip dosyasını seç.

### Claude Code'a kurulum
Tüm projelerde kullanmak için:
```bash
git clone https://github.com/Klaydeir/grafideir-skills.git
mkdir -p ~/.claude/skills
cp -r grafideir-skills/skills/insan-gibi-yaz ~/.claude/skills/
```
Sadece bir projede kullanmak için klasörü o projedeki `.claude/skills/` içine kopyala. Claude Code'u yeniden başlattığında skill yüklenir.

### Kendi sesini ekle
`references/ses.md` dosyası yazım tarzını tutar. Beğendiğin 3-5 kendi metnini Claude'a verip "bunlardan ses profilimi çıkar ve ses.md'ye yaz" demen yeterli.

### Kaynak ve lisans
`insan-gibi-yaz`, [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) sayfasına ve MIT lisanslı [humanizer](https://github.com/blader/humanizer) skill'ine dayanır. Bu repo MIT lisanslıdır, bkz. [LICENSE](LICENSE).

---

## English

### Install on claude.ai
1. Download `insan-gibi-yaz.zip` from [Releases](https://github.com/Klaydeir/grafideir-skills/releases), or zip the skill folder yourself. It should contain `insan-gibi-yaz/SKILL.md` and `insan-gibi-yaz/references/` at its top level.
2. On claude.ai, open **Settings → Capabilities → Skills**.
3. Choose **Upload skill** and pick the zip.

### Install in Claude Code
For all projects:
```bash
git clone https://github.com/Klaydeir/grafideir-skills.git
mkdir -p ~/.claude/skills
cp -r grafideir-skills/skills/insan-gibi-yaz ~/.claude/skills/
```
For a single project, copy the folder into that project's `.claude/skills/`. The skill loads the next time Claude Code starts.

### Add your own voice
`references/ses.md` holds the writing voice. Give Claude 3-5 texts you wrote and ask it to build your voice profile into that file.

### Credits and license
`insan-gibi-yaz` is based on [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and the MIT-licensed [humanizer](https://github.com/blader/humanizer) skill. This repository is MIT licensed, see [LICENSE](LICENSE).
