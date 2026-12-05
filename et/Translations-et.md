<!-- translation: Translations c3bb4aab067d5ef8 -->
<!-- languages -->
[English](Translations) · **Eesti** · [Русский](Translations-ru) · [Español (Latinoamérica)](Translations-es-419) · [Español (España)](Translations-es) · [Français](Translations-fr) · [Italiano](Translations-it) · [日本語](Translations-ja) · [한국어](Translations-ko) · [Polski](Translations-pl) · [Português](Translations-pt) · [Deutsch](Translations-de) · [Türkçe](Translations-tr) · [Українська](Translations-uk) · [简体中文](Translations-zh-Hans) · [繁體中文](Translations-zh-Hant)
<!-- /languages -->

> [!NOTE]
> See leht on tõlgitud inglise keelest tehisintellekti abiga. Põhiversioon on [ingliskeelne tekst](Translations); kui need erinevad, kehtib ingliskeelne. Parandused on väga oodatud: [kuidas aidata](Translations-et#help-with-the-translations).

Mod järgib automaatselt **mängu enda keeleseadet**, ka siis, kui muudad seda mängu
töötamise ajal. Midagi pole vaja seadistada.

## <a name="supported-languages"></a>Toetatud keeled

| Keel | Mängu kood |
|---|---|
| Inglise | `EN` |
| Eesti | `EE` |
| Vene | `RU` |
| Hispaania (Ladina-Ameerika) | `ES LATAM` |
| Hispaania (Hispaania) | `ES` |
| Prantsuse | `FR` |
| Itaalia | `IT` |
| Jaapani | `JA` |
| Korea | `KO` |
| Poola | `PL` |
| Portugali | `PT` |
| Saksa | `DE` |
| Türgi | `TR` |
| Ukraina | `UA` |
| Lihtsustatud hiina | `ZHS` |
| Traditsiooniline hiina | `ZHT` |

Kui mäng kunagi kasutab keelt, mida mod ei tunne, lülitub mod inglise keelele.

## <a name="the-setup"></a>Paigaldaja

Paigaldaja aken räägib samu 16 keelt. Avanemisel valib see keele nii:

1. keel, mille sa mängus määrasid (loetakse mängu valikute failist, mida paigaldaja ei muuda),
2. kui sa pole mängu veel käivitanud: sinu Windowsi kuvakeel,
3. muidu inglise keel.

Gloobusega nupp üleval paremal vahetab keelt igal ajal, hiire või
klaviatuuriga (Tab selleni, Enter, nooleklahvid, Enter). `install.bat` ja `uninstall.bat` on ainult inglise keeles.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-en.png" width="49%" alt="Paigaldaja inglise keeles, 16 keele loend avatud">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-ja.png" width="49%" alt="Sama paigaldaja jaapani keeles">
</p>

Kus võimalik, kasutavad tõlked mängu enda sõnu, näiteks teravate ja tühjade padrunite,
diileri, inverteri ja „Double or Nothing” jaoks. Esemete nimed petu- ja modilehtedel tulevad otse
mängu enda tõlgetest. Mod kasutab mängu enda fonti, nii et kõiki neid keeli kuvatakse
õigesti.

## <a name="this-wiki-and-the-documentation"></a>See viki ja dokumentatsioon

See viki ja hoidla dokumendid (README, CONTRIBUTING.md, SECURITY.md, ACCESSIBILITY.md
ja CODE_OF_CONDUCT.md) on saadaval samas 16 keeles: kasuta iga lehe ülaosas olevat keeleriba
või külgriba loendit. Hoidlas on tõlked kaustas
[`translations`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/tree/main/translations),
üks kaust keele kohta. Need tõlked tehti tehisintellekti abiga. Inglise keel jääb peamiseks
versiooniks: kui tõlge ütleb midagi muud, on õigus ingliskeelsel lehel.

## <a name="help-with-the-translations"></a>Abi tõlgetega

Tõlked kirjutati selle modi jaoks ja emakeelsed kõnelejad pole neid veel üle vaadanud. Kui räägid
mõnda neist keeltest, on sinu abi väga oodatud:

- **Kiire tagasiside:** vasta
  [tõlgete tagasiside lõimes](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/3).
- **Konkreetne parandus:** kasuta issue vormi
  [Translation fix](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new?template=translation.yml).
- **Suuremad muudatused:** ava pull request. Modi tekstid on faili `mods/buckshot_modmenu.gd` lõpus
  tabelis `STRINGS`, paigaldaja tekstid failis `setup/Strings.cs`. Vaata
  [tõlkereegleid failis CONTRIBUTING.md](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/et/CONTRIBUTING.md#translations).
- **Viki ja dokumentatsioon:** vikit saavad muuta ainult kaastöötajad, nii et viki lehe jaoks kasuta vormi Translation fix
  ja nimeta leht. Hoidla dokumendi jaoks ava pull request, mis muudab ainult
  seda faili kaustas `translations`. Vaata
  [dokumentatsiooni failis CONTRIBUTING.md](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/et/CONTRIBUTING.md#the-documentation).

Issue'sid, arutelusid ja pull requeste võib kirjutada oma keeles.
