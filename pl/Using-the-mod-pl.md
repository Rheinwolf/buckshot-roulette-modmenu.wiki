<!-- translation: Using-the-mod f74393963df0efd9 -->
<!-- languages -->
[English](Using-the-mod) · [Eesti](Using-the-mod-et) · [Русский](Using-the-mod-ru) · [Español (Latinoamérica)](Using-the-mod-es-419) · [Español (España)](Using-the-mod-es) · [Français](Using-the-mod-fr) · [Italiano](Using-the-mod-it) · [日本語](Using-the-mod-ja) · [한국어](Using-the-mod-ko) · **Polski** · [Português](Using-the-mod-pt) · [Deutsch](Using-the-mod-de) · [Türkçe](Using-the-mod-tr) · [Українська](Using-the-mod-uk) · [简体中文](Using-the-mod-zh-Hans) · [繁體中文](Using-the-mod-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Ta strona została przetłumaczona z angielskiego z pomocą AI. Wersją główną jest [wersja angielska](Using-the-mod); jeśli się różnią, obowiązuje angielska. Poprawki są bardzo mile widziane: [jak pomóc](Translations-pl#help-with-the-translations).

## <a name="opening-the-menu"></a>Otwieranie menu

W menu głównym gry wiersz w lewym dolnym rogu pokazuje, że mod jest załadowany i jaką wersję
masz, zaraz po wersji gry: `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`.

Naciśnij **F1**, żeby otworzyć i zamknąć menu. Za pierwszym razem w każdej sesji gry odtwarza się krótkie intro: jedno kliknięcie
pokazuje cały tekst, następne otwiera menu.

**Esc** cofa: ze strony na stronę główną, a na stronie głównej zamyka menu. Backspace oraz przyciski Start i B
na kontrolerze robią to samo, jak w menu samej gry. Gdy menu jest otwarte, przytrzymanie Esc nie wyrzuci cię
przypadkiem z gry.

Gdy menu jest otwarte, gra nie dostaje żadnych poleceń. Kliknij opcję, żeby ją włączyć lub wyłączyć.

**F2** używa w twojej turze własnego przedmiotu
[*nabój na koniec*](Cheats-and-mods-pl#custom-item-shell-to-the-back), jeśli jest włączony. W przeciwnym razie F2
zostaje dla gry.

![Menu moda](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/menu.png)

## <a name="options"></a>Opcje

| Opcja | Domyślnie | Co robi | Ranking i osiągnięcia |
|---|---|---|---|
| **Podpowiedź** | **wł.** | Pokazuje, ile ostrych i ślepych nabojów zostało, oraz rząd z jednym nabojem na strzał. Naboje, które widziałeś przez jednorazowy telefon albo lupę, są kolorowe. | zostają otwarte |
| **Duży wskaźnik** | wył. | Podwaja rozmiar wskaźnika nabojów. | bez wpływu |
| **Dziennik debugowania** | wył. | Zapisuje, co robi mod, FPS, przycięcia i błędy do `mods\buckshot_modmenu.log` w folderze gry, wiersz po wierszu na bieżąco (najwyżej 128 MB). Zobacz [Rozwiązywanie problemów](Troubleshooting-pl#the-debug-log). | bez wpływu |
| **Oszustwa** | wył. | Otwiera stronę oszustw z czterema kartami: kolejność nabojów, nieśmiertelność, uzupełnienie żyć, krupier na 1 życie, wybór przedmiotu, który dobierasz, twoje przedmioty na ładowanie, odwrócenie naboju w komorze, podwójne obrażenia i wieczne kajdanki. Zobacz [Oszustwa i mody](Cheats-and-mods-pl). | zablokowane |
| **Mody** | oryginał | Otwiera stronę modów z trzema kartami: *krupier wie wszystko* (gra hardcore), życia, naboje i przedmioty na ładowanie, pula przedmiotów oraz własny przedmiot *nabój na koniec*. Zobacz [Oszustwa i mody](Cheats-and-mods-pl#mods). | zablokowane |
| **Grafika** | oryginał | Otwiera stronę grafiki z trzema kartami: rozdzielczość 3D do 8K, supersampling, beta limitu renderowania do 16x, MSAA, FXAA, TAA, filtry tekstur, jakość cieni, poświata, filtr retro, jasność, wyostrzanie, usuwanie pasm, VSync, limit FPS oraz położenie wyświetlania FPS i wskaźnika nabojów. Zobacz [Grafika](Graphics-pl). | bez wpływu |

Twoje ustawienia są zapisywane i zostają takie same przy następnym uruchomieniu gry.

**Oszustwa**, **Mody** i **Grafika** otwierają każda stronę z kartami. Kliknij kartę, żeby na nią przejść; gwiazdka (\*)
obok nazwy karty oznacza, że zmieniono tam jakieś ustawienie. Kliknięcie przestawia ustawienie na następną wartość, a
kliknięcie prawym przyciskiem na poprzednią. **[ RESETUJ ]** przywraca całą stronę do oryginału, **[ WSTECZ ]**
wraca do strony głównej. Wszystkie szczegóły są na stronach [Oszustwa i mody](Cheats-and-mods-pl) oraz
[Grafika](Graphics-pl).

## <a name="the-shell-display"></a>Wskaźnik nabojów

Podczas meczu jednoosobowego wskaźnik nabojów pokazuje informacje moda. Jest w lewym górnym rogu;
możesz go przenieść do innego rogu albo na środek u góry lub u dołu opcją **Wskaźnik nabojów** na karcie EKRAN
strony [Grafika](Graphics-pl#screen).

![Wskaźnik nabojów](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/hud.png)

- **`OSTRE 2 ŚLEPE 3`**: naboje, które zostały (podpowiedź). Liczby zostają na ekranie przez cały
  mecz; między dwoma ładowaniami pokazują `OSTRE 0 ŚLEPE 0`.
- **Rząd nabojów**: jeden nabój na strzał, pierwszy jest w komorze (żółty znacznik).
  - **Szary kontur**: nabój, którego nie widziałeś.
  - **Czerwony / niebieski**: ostry / ślepy. Bez *kolejności nabojów* kolorowe są tylko naboje, które **ty** widziałeś przez jednorazowy telefon albo
    lupę. Przesuwają się, gdy naboje są wystrzeliwane albo wyrzucane, a inwerter
    je odwraca. Naboje, które ogląda krupier, zostają szare. Po następnym ładowaniu wszystko znów jest szare.
  - Z oszustwem **kolejność nabojów** każdy nabój jest kolorowy: dokładna kolejność.
- Gdy opcja dla daltonistów w grze jest włączona, naboje używają jej kolorów dla daltonistów (biały = ostry, ciemnoszary
  = ślepy).
- **`HARDCORE`**: mod *krupier wie wszystko* jest włączony: krupier zna każdy nabój.
- **`POJEDYNEK`**: *krupier wie wszystko* i *kolejność nabojów* są włączone razem: pojedynek na równych warunkach.
- **`OSZUSTWA`** / **`MODY`**: włączone są inne oszustwa albo mody.
- **`F2 = NABÓJ NA KONIEC (ZOSTAŁO 2)`**: własny przedmiot
  [*nabój na koniec*](Cheats-and-mods-pl#custom-item-shell-to-the-back) jest włączony i w bieżącym ładowaniu
  zostało tyle użyć.
- **`W KOMORZE: ODWRÓCONY, NIEZNANY`**: inwerter odwrócił nabój w komorze. Podpowiedź nie
  zdradza, czym się stał, i zachowuje liczby sprzed tego.
- **`OSZUSTWA WYŁ.: BRAK OCHRONY RANKINGU`**: oszustwa albo mody są włączone, ale mod nie może teraz bezpiecznie zablokować
  wysłania wyniku ani osiągnięć, więc pozostają nieaktywne (zobacz niżej).
- **`RANKING: TAK / NIE`**: czy ta rozgrywka mogłaby jeszcze trafić do rankingu. Ten wiersz jest
  zawsze widoczny podczas meczu.

## <a name="leaderboard-and-achievements"></a>Ranking i osiągnięcia

- Gra wysyła wyniki tylko w **Double or Nothing**, na koniec rozgrywki.
- **Podpowiedź** pokazuje tylko to, co mógłbyś zapamiętać sam (liczby, które ogłasza gra,
  minus naboje, które widziałeś wystrzelone lub wyrzucone, plus naboje, które pokazały ci jednorazowy telefon albo lupa).
  Ranking zostaje z nią otwarty.
- Gdy tylko w trakcie rozgrywki **oszustwo albo mod** był włączony, nawet na chwilę, albo użyto przycisku oszustwa, ta rozgrywka
  zostaje oznaczona: mod blokuje jej wysłanie i nie pozwala odblokować **osiągnięć Steam** gry, dopóki
  rozgrywka się nie skończy. Ponowne wyłączenie nie usuwa oznaczenia. Następna rozgrywka zaczyna się czysto.
- *Krupier wie wszystko* utrudnia grę, ale zmienia zasady, więc liczy się jako mod jak pozostałe.
- Żeby włączyć pierwsze oszustwo albo pierwszy mod w środku czystej rozgrywki, musisz **kliknąć drugi raz
  w ciągu 4 sekund**, żeby nie stracić rozgrywki przez przypadek.
- Jeśli mod nie może bezpiecznie zablokować wysłania wyniku ani osiągnięć (na przykład po aktualizacji gry), oszustwa
  i mody pozostają w tej rozgrywce nieaktywne. Menu pokazuje wtedy
  `TA ROZGRYWKA: OSZUSTWA NIEAKTYWNE (BRAK OCHRONY RANKINGU)`.
- W **trybie wieloosobowym** menu i wszystkie funkcje rozgrywki są wyłączone. Aktywne zostają tylko wybrane przez ciebie ustawienia grafiki,
  bo zmieniają tylko to, jak gra jest rysowana na twoim własnym ekranie.
- Ustawienia grafiki nigdy nie wpływają na ranking ani osiągnięcia.

Dół menu zawsze mówi, na czym stoisz, na przykład `TA ROZGRYWKA: RANKING MOŻLIWY` albo
`TA ROZGRYWKA: BEZ RANKINGU - OSZUSTWO BYŁO WŁĄCZONE`. Poza meczem pokazuje, co stanie się w
**następnej** rozgrywce.

## <a name="language"></a>Język

Mod automatycznie podąża za ustawieniem języka w grze. Zobacz [Tłumaczenia](Translations-pl).
