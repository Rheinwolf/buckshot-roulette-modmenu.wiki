<!-- translation: Translations c3bb4aab067d5ef8 -->
<!-- languages -->
[English](Translations) · [Eesti](Translations-et) · [Русский](Translations-ru) · [Español (Latinoamérica)](Translations-es-419) · [Español (España)](Translations-es) · [Français](Translations-fr) · [Italiano](Translations-it) · [日本語](Translations-ja) · [한국어](Translations-ko) · **Polski** · [Português](Translations-pt) · [Deutsch](Translations-de) · [Türkçe](Translations-tr) · [Українська](Translations-uk) · [简体中文](Translations-zh-Hans) · [繁體中文](Translations-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Ta strona została przetłumaczona z angielskiego z pomocą AI. Wersją główną jest [wersja angielska](Translations); jeśli się różnią, obowiązuje angielska. Poprawki są bardzo mile widziane: [jak pomóc](Translations-pl#help-with-the-translations).

Mod automatycznie podąża za **ustawieniem języka samej gry**, także gdy zmienisz je, kiedy
gra działa. Nie trzeba niczego konfigurować.

## <a name="supported-languages"></a>Obsługiwane języki

| Język | Kod w grze |
|---|---|
| Angielski | `EN` |
| Estoński | `EE` |
| Rosyjski | `RU` |
| Hiszpański (Ameryka Łacińska) | `ES LATAM` |
| Hiszpański (Hiszpania) | `ES` |
| Francuski | `FR` |
| Włoski | `IT` |
| Japoński | `JA` |
| Koreański | `KO` |
| Polski | `PL` |
| Portugalski | `PT` |
| Niemiecki | `DE` |
| Turecki | `TR` |
| Ukraiński | `UA` |
| Chiński uproszczony | `ZHS` |
| Chiński tradycyjny | `ZHT` |

Jeśli gra kiedyś użyje języka, którego mod nie zna, mod przełącza się na angielski.

## <a name="the-setup"></a>Instalator

Okno instalatora mówi w tych samych 16 językach. Przy otwarciu wybiera język tak:

1. język ustawiony przez ciebie w grze (odczytany z pliku opcji gry, którego instalator nie zmienia),
2. jeśli jeszcze nie uruchamiałeś gry: język wyświetlania Windowsa,
3. w przeciwnym razie angielski.

Przycisk z globusem w prawym górnym rogu w każdej chwili zmienia język, myszą albo
klawiaturą (Tab do niego, Enter, strzałki, Enter). `install.bat` i `uninstall.bat` są tylko po angielsku.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-en.png" width="49%" alt="Instalator po angielsku, z otwartą listą 16 języków">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-ja.png" width="49%" alt="Ten sam instalator po japońsku">
</p>

Tam, gdzie to możliwe, tłumaczenia używają słów samej gry, na przykład dla nabojów ostrych i ślepych,
krupiera, inwertera i „Double or Nothing”. Nazwy przedmiotów na stronach oszustw i modów pochodzą wprost
z tłumaczeń samej gry. Mod używa czcionki gry, więc wszystkie te języki wyświetlają się
poprawnie.

## <a name="this-wiki-and-the-documentation"></a>Ta wiki i dokumentacja

Ta wiki i dokumenty repozytorium (README, CONTRIBUTING.md, SECURITY.md, ACCESSIBILITY.md
i CODE_OF_CONDUCT.md) są dostępne w tych samych 16 językach: użyj paska języków na górze każdej
strony albo listy na pasku bocznym. W repozytorium tłumaczenia są w folderze
[`translations`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/tree/main/translations),
jeden folder na język. Te tłumaczenia powstały z pomocą AI. Angielski pozostaje wersją
główną: jeśli tłumaczenie mówi coś innego, rację ma strona angielska.

## <a name="help-with-the-translations"></a>Pomoc przy tłumaczeniach

Tłumaczenia zostały napisane dla tego moda i nie zostały jeszcze sprawdzone przez rodzimych użytkowników języka. Jeśli mówisz
w jednym z tych języków, twoja pomoc jest bardzo mile widziana:

- **Szybka uwaga:** odpowiedz w
  [wątku z uwagami do tłumaczeń](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/3).
- **Konkretna poprawka:** użyj formularza issue
  [Translation fix](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new?template=translation.yml).
- **Większe zmiany:** otwórz pull request. Teksty moda są w tabeli `STRINGS` na końcu
  `mods/buckshot_modmenu.gd`, teksty instalatora w `setup/Strings.cs`. Zobacz
  [zasady tłumaczenia w CONTRIBUTING.md](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/pl/CONTRIBUTING.md#translations).
- **Wiki i dokumentacja:** wiki mogą edytować tylko współpracownicy, więc dla strony wiki użyj formularza Translation fix
  i podaj stronę. Dla dokumentu repozytorium otwórz pull request, który zmienia tylko
  ten plik w `translations`. Zobacz
  [dokumentację w CONTRIBUTING.md](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/pl/CONTRIBUTING.md#the-documentation).

Issues, dyskusje i pull requesty można pisać we własnym języku.
