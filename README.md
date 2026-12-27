# ovdj.se

The web page and the manual of OV DJ (On Venue DJ): https://ovdj.se. The code is at [fa1k3n/ovdj](https://github.com/fa1k3n/ovdj).

GitHub Pages builds it from `main` with Jekyll. Everything is in Swedish and in English.

| Folder | What it is |
|---|---|
| `index.html`, `en/index.html` | The front page |
| `manual/`, `en/manual/` | The manual, a Markdown file for each page. `other` at its top is the same page in the other language |
| `_data/manual.yml` | The manual's pages and their order |
| `_data/ui.yml` | The words of the menu and the footer |
| `_layouts/`, `css/` | The look |
| `img/box/` | The owner's renderings of the OV DJ box, 1600 px wide |
| `img/sv/`, `img/en/` | Screenshots of OV DJ in each language, with invented songs, teams and players |

**When OV DJ changes,** change both languages here, and the date at the end of `manual/index.md` and `en/manual/index.md`. The words in bold are
the app's own: the Swedish ones are in `clients/qt/i18n/ovdj_sv.ts` and `clients/ovcp-web/lang/web.sv.json` in fa1k3n/ovdj.

**See it before it is published:** `bundle exec jekyll serve` with the gem `github-pages`.

The Barlow font is under the SIL Open Font License 1.1.
