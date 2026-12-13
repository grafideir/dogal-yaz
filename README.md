# grafideir-skills

Claude için yazdığım skill'ler. / Claude skills I've written.

[Türkçe](#türkçe) · [English](#english)

## Skill'ler / Skills

| Skill | Ne yapar / What it does |
|---|---|
| [insan-gibi-yaz](skills/insan-gibi-yaz/SKILL.md) | Metin yazarken 29 yapay zekâ yazısı kalıbından kaçınır, Türkçe karşılıklarıyla. / Avoids 29 AI-writing patterns when writing text, with Turkish equivalents. |

---

## Türkçe

### claude.ai'ye kurulum
1. Skill klasörünü (örneğin `skills/insan-gibi-yaz`) zip dosyası olarak indir. Zip'in içinde doğrudan `insan-gibi-yaz/SKILL.md` olmalı.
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

### Kaynak ve lisans
`insan-gibi-yaz`, [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) sayfasına ve MIT lisanslı [humanizer](https://github.com/blader/humanizer) skill'ine dayanır. Bu repo MIT lisanslıdır, bkz. [LICENSE](LICENSE).

---

## English

### Install on claude.ai
1. Download the skill folder (e.g. `skills/insan-gibi-yaz`) as a zip. The zip should contain `insan-gibi-yaz/SKILL.md` at its top level.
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

### Credits and license
`insan-gibi-yaz` is based on [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and the MIT-licensed [humanizer](https://github.com/blader/humanizer) skill. This repository is MIT licensed, see [LICENSE](LICENSE).
