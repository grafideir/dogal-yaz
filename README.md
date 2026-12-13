# grafideir-skills

Claude için yazdığım skill'ler. / Claude skills I've written.

[Türkçe](#türkçe) · [English](#english)

## Skill'ler / Skills

| Skill | Ne yapar / What it does |
|---|---|
| [insanlaştırılmış-yazım-protokolü](skills/insanlaştırılmış-yazım-protokolü/SKILL.md) | Her metin isteğinde devreye girer; 29 evrensel ve 16 Türkçeye özgü yapay zekâ yazısı kalıbından kaçınır, türe göre (e-posta, post, video senaryosu, rapor) kural uygular, son kontrol yapar. [Test sonuçları](tests/insanlaştırılmış-yazım-protokolü/SONUC.md) / Loads on every writing request; avoids 29 general and 16 Turkish-specific AI-writing patterns, applies per-genre rules, runs a final self-check. |

```
skills/insanlaştırılmış-yazım-protokolü/
├── SKILL.md                 iş akışı, kalıp listesi, son kontrol
└── references/
    ├── kaliplar.md          45 kalıp, her biri önce/sonra örnekli
    ├── turler.md            e-posta, sosyal medya, video senaryosu, rapor, web metni
    └── ses.md               kullanıcının sesi + insan eliyle yazılmış Türkçe örneklerden üslup ölçütü
```

---

## Türkçe

### claude.ai'ye kurulum
1. Repoyu indir (Code → Download ZIP), `skills/insanlaştırılmış-yazım-protokolü` klasörünü ayrı bir zip yap. Zip'in içinde doğrudan `insanlaştırılmış-yazım-protokolü/SKILL.md` ve `insanlaştırılmış-yazım-protokolü/references/` olmalı.
2. claude.ai'de **Ayarlar → Yetenekler (Capabilities) → Skills** bölümünü aç.
3. **Skill yükle** ile zip dosyasını seç.

### Claude Code'a kurulum
Tüm projelerde kullanmak için:
```bash
git clone https://github.com/Klaydeir/grafideir-skills.git
mkdir -p ~/.claude/skills
cp -r grafideir-skills/skills/insanlaştırılmış-yazım-protokolü ~/.claude/skills/
```
Sadece bir projede kullanmak için klasörü o projedeki `.claude/skills/` içine kopyala. Claude Code'u yeniden başlattığında skill yüklenir.

### Kendi sesini ekle
`references/ses.md` dosyası yazım tarzını tutar. Beğendiğin 3-5 kendi metnini Claude'a verip "bunlardan ses profilimi çıkar ve ses.md'ye yaz" demen yeterli.

### Kaynak ve lisans
`insanlaştırılmış-yazım-protokolü`, [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) sayfasına ve MIT lisanslı [humanizer](https://github.com/blader/humanizer) skill'ine dayanır. Bu repo MIT lisanslıdır, bkz. [LICENSE](LICENSE).

---

## English

### Install on claude.ai
1. Download the repo (Code → Download ZIP) and zip the `skills/insanlaştırılmış-yazım-protokolü` folder on its own. It should contain `insanlaştırılmış-yazım-protokolü/SKILL.md` and `insanlaştırılmış-yazım-protokolü/references/` at its top level.
2. On claude.ai, open **Settings → Capabilities → Skills**.
3. Choose **Upload skill** and pick the zip.

### Install in Claude Code
For all projects:
```bash
git clone https://github.com/Klaydeir/grafideir-skills.git
mkdir -p ~/.claude/skills
cp -r grafideir-skills/skills/insanlaştırılmış-yazım-protokolü ~/.claude/skills/
```
For a single project, copy the folder into that project's `.claude/skills/`. The skill loads the next time Claude Code starts.

### Add your own voice
`references/ses.md` holds the writing voice. Give Claude 3-5 texts you wrote and ask it to build your voice profile into that file.

### Credits and license
`insanlaştırılmış-yazım-protokolü` is based on [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and the MIT-licensed [humanizer](https://github.com/blader/humanizer) skill. This repository is MIT licensed, see [LICENSE](LICENSE).
