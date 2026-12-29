# OrbitInk-Assets

The files that [OrbitInk](https://github.com/Springwip/OrbitInk) downloads over Wi-Fi: reading
fonts, dictionaries and hyphenation packs. You do not need to get anything here by hand: the reader
does it from its settings.

The addresses below are written in published firmware: a file already online is never moved or
removed. A font or a dictionary can be replaced in place, in the same commit as its line in the
list the reader loads: `fonts/fonts.json` or `dictionaries/dictionaries.json`.

## Fonts

`fonts/` holds the catalog (`fonts.json`), four files per family, and every license in
`licenses/`. It is made by `scripts/build_font_catalog.py` in the OrbitInk repository.

*Unmodified* files are exactly those of their authors, whose license reserves the font's name. *Cut*
files only keep the scripts OrbitInk shows, without hinting; variable fonts are set to one weight.
Bitter and Lexend Deca also carry a few symbols taken from ChareInk7, Noto Sans Symbols and Noto Sans
CJK SC, under the same license.

| Family | Source | License | Files |
| --- | --- | --- | --- |
| Alegreya | [github.com/huertatipografica/Alegreya](https://github.com/huertatipografica/Alegreya) | [OFL 1.1](fonts/licenses/Alegreya.txt) | cut |
| AtkinsonHyperlegibleNext | [github.com/googlefonts/atkinson-hyperlegible-next](https://github.com/googlefonts/atkinson-hyperlegible-next) | [OFL 1.1](fonts/licenses/AtkinsonHyperlegibleNext.txt) | cut |
| Bitter | [github.com/solmatas/BitterPro](https://github.com/solmatas/BitterPro) | [OFL 1.1](fonts/licenses/Bitter.txt) | cut |
| ChareInk | [github.com/uxjulia/crossink-fonts](https://github.com/uxjulia/crossink-fonts) | [OFL 1.1](fonts/licenses/ChareInk.txt) | cut |
| Domitian | [ctan.org/pkg/domitian](https://ctan.org/pkg/domitian) | [OFL 1.1, AGPL-3.0 with font exception, or LPPL 1.3c](fonts/licenses/Domitian.txt) | cut |
| GentiumBookPlus | [software.sil.org/gentium/](https://software.sil.org/gentium/) | [OFL 1.1](fonts/licenses/GentiumBookPlus.txt) | unmodified |
| IBMPlexMono | [github.com/IBM/plex](https://github.com/IBM/plex) | [OFL 1.1](fonts/licenses/IBMPlexMono.txt) | unmodified |
| IBMPlexSans | [github.com/IBM/plex](https://github.com/IBM/plex) | [OFL 1.1](fonts/licenses/IBMPlexSans.txt) | unmodified |
| IBMPlexSerif | [github.com/IBM/plex](https://github.com/IBM/plex) | [OFL 1.1](fonts/licenses/IBMPlexSerif.txt) | unmodified |
| Inter | [github.com/rsms/inter](https://github.com/rsms/inter) | [OFL 1.1](fonts/licenses/Inter.txt) | cut |
| Lexend Deca | [github.com/googlefonts/lexend](https://github.com/googlefonts/lexend) | [OFL 1.1](fonts/licenses/LexendDeca.txt) | cut |
| LexicaUltralegible | [github.com/jacobxperez/lexica-ultralegible](https://github.com/jacobxperez/lexica-ultralegible) | [OFL 1.1](fonts/licenses/LexicaUltralegible.txt) | cut |
| LibreBaskerville | [github.com/impallari/Libre-Baskerville](https://github.com/impallari/Libre-Baskerville) | [OFL 1.1](fonts/licenses/LibreBaskerville.txt) | unmodified |
| Libron | [github.com/nicoverbruggen/libron](https://github.com/nicoverbruggen/libron) | [OFL 1.1](fonts/licenses/Libron.txt) | unmodified |
| Literata | [github.com/googlefonts/literata](https://github.com/googlefonts/literata) | [OFL 1.1](fonts/licenses/Literata.txt) | cut |
| Lora | [github.com/cyrealtype/Lora-Cyrillic](https://github.com/cyrealtype/Lora-Cyrillic) | [OFL 1.1](fonts/licenses/Lora.txt) | unmodified |
| Merriweather | [github.com/SorkinType/Merriweather](https://github.com/SorkinType/Merriweather) | [OFL 1.1](fonts/licenses/Merriweather.txt) | unmodified |
| NV Garamond | [github.com/nicoverbruggen/ebook-fonts](https://github.com/nicoverbruggen/ebook-fonts) | [OFL 1.1](fonts/licenses/NVGaramond.txt) | cut |
| NV Jost | [github.com/nicoverbruggen/ebook-fonts](https://github.com/nicoverbruggen/ebook-fonts) | [OFL 1.1](fonts/licenses/NVJost.txt) | cut |
| NotoSansExtended | [github.com/notofonts/latin-greek-cyrillic](https://github.com/notofonts/latin-greek-cyrillic) | [OFL 1.1](fonts/licenses/NotoSansExtended.txt) | cut |
| NotoSerifExtended | [github.com/notofonts/latin-greek-cyrillic](https://github.com/notofonts/latin-greek-cyrillic) | [OFL 1.1](fonts/licenses/NotoSerifExtended.txt) | cut |
| OpenDyslexic | [github.com/antijingoist/opendyslexic](https://github.com/antijingoist/opendyslexic) | [OFL 1.1](fonts/licenses/OpenDyslexic.txt) | unmodified |
| SourceCodePro | [github.com/adobe-fonts/source-code-pro](https://github.com/adobe-fonts/source-code-pro) | [OFL 1.1](fonts/licenses/SourceCodePro.txt) | unmodified |
| SourceSans3 | [github.com/adobe-fonts/source-sans](https://github.com/adobe-fonts/source-sans) | [OFL 1.1](fonts/licenses/SourceSans3.txt) | unmodified |
| SourceSerif4 | [github.com/adobe-fonts/source-serif](https://github.com/adobe-fonts/source-serif) | [OFL 1.1](fonts/licenses/SourceSerif4.txt) | unmodified |
| Tinos | [github.com/googlefonts/tinos](https://github.com/googlefonts/tinos) | [OFL 1.1](fonts/licenses/Tinos.txt) | cut |
| Vollkorn | [github.com/FAlthausen/Vollkorn-Typeface](https://github.com/FAlthausen/Vollkorn-Typeface) | [OFL 1.1](fonts/licenses/Vollkorn.txt) | cut |

The choice of families comes from [CrossInk](https://github.com/uxjulia/crossink-fonts).

## Dictionaries

`dictionaries/` holds the list (`dictionaries.json`) and the StarDict archives, made by
`scripts/build_dictionaries.py` in the OrbitInk repository, from the 1 December 2026 edition of
[Wiktionary](https://www.wiktionary.org), converted to StarDict by
[xxyzz](https://github.com/xxyzz/wiktionary_stardict). They are shared under [CC BY-SA
4.0](https://creativecommons.org/licenses/by-sa/4.0/). Each archive carries its credit and the list
of changes. The pages missing from the German, Italian and Dutch conversions come from the extracts of
[Wiktextract](https://kaikki.org).

| Archive | Content |
| --- | --- |
| `wiktionnaire-fr.zip` | French, complete |
| `wiktionnaire-fr-leger.zip` | French, without proper nouns, examples and etymologies |
| `wikcionario-pt.zip` | Portuguese |
| `wiktionary-en.zip` | English, definitions only |
| `wiktionary-de.zip` | German |
| `wikcionario-es.zip` | Spanish |
| `wikizionario-it.zip` | Italian |
| `wikiwoordenboek-nl.zip` | Dutch |
| `wiktionnaire-pt-fr.zip` | Portuguese explained in French |
| `wiktionnaire-en-fr.zip` | English explained in French |

## Hyphenation

`hyphenation/` holds the hyphenation packs, their signed catalogs and their sources. They are made by
`scripts/export_pages_language_assets.py` in the OrbitInk repository from the patterns of
[hypher](https://github.com/typst/hypher) and [hyph-utf8](https://github.com/hyphenation/tex-hyphen).
The `notices.json` file and the `source/` folder of each snapshot give the origin and the license of
every language.
