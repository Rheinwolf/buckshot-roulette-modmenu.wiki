<!-- languages -->
**English** · [Eesti](Translations-et) · [Русский](Translations-ru) · [Español (Latinoamérica)](Translations-es-419) · [Español (España)](Translations-es) · [Français](Translations-fr) · [Italiano](Translations-it) · [日本語](Translations-ja) · [한국어](Translations-ko) · [Polski](Translations-pl) · [Português](Translations-pt) · [Deutsch](Translations-de) · [Türkçe](Translations-tr) · [Українська](Translations-uk) · [简体中文](Translations-zh-Hans) · [繁體中文](Translations-zh-Hant)
<!-- /languages -->

The mod follows the **game's own language setting** automatically, also when you change it while the
game is running. There is nothing to configure.

## Supported languages

| Language | Game code |
|---|---|
| English | `EN` |
| Estonian | `EE` |
| Russian | `RU` |
| Spanish (Latin America) | `ES LATAM` |
| Spanish (Spain) | `ES` |
| French | `FR` |
| Italian | `IT` |
| Japanese | `JA` |
| Korean | `KO` |
| Polish | `PL` |
| Portuguese | `PT` |
| German | `DE` |
| Turkish | `TR` |
| Ukrainian | `UA` |
| Simplified Chinese | `ZHS` |
| Traditional Chinese | `ZHT` |

If the game ever uses a language the mod doesn't know, the mod falls back to English.

## The setup

The setup window speaks the same 16 languages. When it opens, it picks the language like this:

1. the language you set in the game (read from the game's options file, which the setup doesn't change),
2. if you haven't started the game yet: your Windows display language,
3. otherwise English.

The button with the globe at the top right switches the language at any time, with the mouse or the
keyboard (Tab to it, Enter, arrow keys, Enter). `install.bat` and `uninstall.bat` are in English only.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-en.png" width="49%" alt="The setup in English, with its list of the 16 languages open">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-ja.png" width="49%" alt="The same setup in Japanese">
</p>

Where possible, the translations use the game's own words, for example for live and blank shells, the
dealer, the inverter and "Double or Nothing". The item names on the cheats and mods pages come straight
from the game's own translations. The mod uses the game's own font, so all of these languages display
correctly.

## This wiki and the documentation

This wiki and the documents of the repository (the README, CONTRIBUTING.md, SECURITY.md, ACCESSIBILITY.md
and CODE_OF_CONDUCT.md) are available in the same 16 languages: use the language bar at the top of every
page or the list in the sidebar. In the repository, the translations are in the
[`translations`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/tree/main/translations) folder,
one folder per language. These translations were made with the help of AI. English stays the main
version: if a translation says something different, the English page is right.

## Help with the translations

The translations were written for this mod and haven't been checked by native speakers yet. If you speak
one of these languages, your help is very welcome:

- **Quick feedback:** reply in the
  [translation feedback thread](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/3).
- **A concrete fix:** use the
  [Translation fix](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new?template=translation.yml)
  issue form.
- **Bigger changes:** open a pull request. The mod's texts are in the `STRINGS` table at the end of
  `mods/buckshot_modmenu.gd`, the setup's texts in `setup/Strings.cs`. See the
  [translation rules in CONTRIBUTING.md](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/CONTRIBUTING.md#translations).
- **The wiki and the documentation:** only collaborators can edit the wiki, so use the Translation fix
  form for a wiki page and name the page. For a document of the repository, open a pull request that only
  changes that file in `translations`. See
  [the documentation in CONTRIBUTING.md](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/CONTRIBUTING.md#the-documentation).

Issues, discussions and pull requests can be written in your own language.
