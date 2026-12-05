<!-- translation: FAQ cc1aa26038a1724e -->
<!-- languages -->
[English](FAQ) · [Eesti](FAQ-et) · [Русский](FAQ-ru) · [Español (Latinoamérica)](FAQ-es-419) · [Español (España)](FAQ-es) · [Français](FAQ-fr) · [Italiano](FAQ-it) · [日本語](FAQ-ja) · [한국어](FAQ-ko) · **Polski** · [Português](FAQ-pt) · [Deutsch](FAQ-de) · [Türkçe](FAQ-tr) · [Українська](FAQ-uk) · [简体中文](FAQ-zh-Hans) · [繁體中文](FAQ-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Ta strona została przetłumaczona z angielskiego z pomocą AI. Wersją główną jest [wersja angielska](FAQ); jeśli się różnią, obowiązuje angielska. Poprawki są bardzo mile widziane: [jak pomóc](Translations-pl#help-with-the-translations).

### <a name="is-this-an-official-mod"></a>Czy to oficjalny mod?

Nie. To fanowski mod zrobiony przez hobbystę-moddera. Nie jest powiązany z Mike'iem Klubniką ani z
CRITICAL REFLEX ani przez nich wspierany.

### <a name="does-it-change-game-files"></a>Czy zmienia pliki gry?

Nie. Instalator (albo `install.bat`) dodaje do folderu gry tylko `override.cfg` i `mods\buckshot_modmenu.gd`.
Gra czyta `override.cfg` przy starcie i wczytuje przy tym także moda. Zobacz
[Instalacja](Installation-pl#what-the-installers-change).

### <a name="is-the-setup-exe-safe-windows-warns-about-it"></a>Czy plik exe instalatora jest bezpieczny? Windows przed nim ostrzega.

Ostrzeżenie („System Windows ochronił ten komputer”) pojawia się, bo plik exe nie ma podpisu cyfrowego: certyfikat
do podpisywania kosztuje co roku pieniądze, których darmowy hobbystyczny mod nie ma. Kliknij **Więcej informacji**, a potem
**Uruchom mimo to**. Instalator zapisuje tylko dwa pliki wymienione wyżej, niczego nie pobiera i niczego innego nie zmienia.
Jego kod źródłowy to [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs),
a informacje o wydaniu podają sumę kontrolną SHA256 każdego pliku do pobrania, więc możesz sprawdzić swój plik poleceniem
`Get-FileHash`. Jeśli wolisz nie uruchamiać pliku exe, weź plik zip: `install.bat` uruchamia `install.ps1`, zwykły
skrypt PowerShella, który możesz przeczytać przed uruchomieniem.

### <a name="is-the-memory-aid-cheating"></a>Czy podpowiedź to oszukiwanie?

Pokazuje tylko to, co mógłbyś śledzić sam: liczby, które gra ogłasza przy ładowaniu
strzelby, minus naboje wystrzelone lub wyrzucone na twoich oczach, oraz naboje, które pokazały ci jednorazowy telefon albo
lupa. Dlatego ranking zostaje z nią otwarty. Czy to uczciwe, ostatecznie decydują twórca gry i społeczność. Jeśli
chcesz mieć pewność, wyłącz ją.

### <a name="can-a-run-with-cheats-or-mods-get-onto-the-leaderboard-or-unlock-achievements"></a>Czy rozgrywka z oszustwami albo modami może trafić do rankingu albo odblokować osiągnięcia?

Nie. Gdy tylko w trakcie rozgrywki oszustwo albo mod był włączony, mod blokuje wysłanie wyniku tej rozgrywki i
nie pozwala odblokować osiągnięć Steam gry, dopóki rozgrywka się nie skończy. Jeśli nie może bezpiecznie zablokować obu,
oszustwa i mody pozostają w tej rozgrywce nieaktywne. Zobacz
[Ranking i osiągnięcia](Using-the-mod-pl#leaderboard-and-achievements).

### <a name="whats-the-difference-between-cheats-and-mods"></a>Czym różnią się oszustwa od modów?

**Oszustwa** ci pomagają: kolejność nabojów, życia, przedmioty, strzelba. **Mody** zmieniają zasady dla obu stron:
życia, naboje i przedmioty na ładowanie, pulę przedmiotów, własny przedmiot, który przesyła nabój z komory na
koniec, oraz *krupier wie wszystko*, co nawet bardzo utrudnia grę. Jedne i drugie kosztują rozgrywkę wpis w
rankingu i osiągnięcia. Zobacz [Oszustwa i mody](Cheats-and-mods-pl).

### <a name="where-did-cheat-mode-and-duel-mode-go"></a>Gdzie się podziały tryb oszustwa i tryb pojedynku?

Od v1.6.0 *tryb oszustwa* to oszustwo **kolejność nabojów** (strona oszustw, karta WIEDZA), a *tryb pojedynku* to
mod **krupier wie wszystko** (strona modów, karta ZASADY). Twoje stare ustawienia są przejmowane.

### <a name="why-dont-i-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>Dlaczego nie dostaję już lupy ani jednorazowego telefonu?

Z oszustwem *kolejność nabojów* znasz już każdy nabój, więc te dwa przedmioty byłyby bezużyteczne: nie
losujesz ich już, a zamiast nich częściej wypadają twoje inne przedmioty. Krupier nadal je dostaje. To samo dotyczy
w drugą stronę krupiera przy *krupier wie wszystko*. Żeby mimo to je zachować, ustaw je na **Wł.** w
puli przedmiotów. Zobacz [Lupa i jednorazowy telefon](Cheats-and-mods-pl#magnifying-glass-and-burner-phone).

### <a name="does-it-work-in-multiplayer"></a>Czy działa w trybie wieloosobowym?

Nie. W trybie wieloosobowym menu i wszystkie funkcje rozgrywki są wyłączone, a F1 pokazuje
`MENU MODA JEST WYŁĄCZONE W TRYBIE WIELOOSOBOWYM`. Mod nie dostanie oszustw do trybu wieloosobowego ani online. Aktywne zostają tylko
ustawienia grafiki wybrane w trybie jednoosobowym, bo zmieniają tylko to, jak gra jest rysowana na twoim
własnym ekranie.

### <a name="can-it-make-the-game-look-sharper-in-4k-or-8k"></a>Czy może sprawić, że gra będzie wyglądać ostrzej, w 4K albo 8K?

Tak. Strona [Grafika](Graphics-pl) w menu ustawia rozdzielczość 3D (od 720p do 4320p (8K) albo twoją
natywną rozdzielczość), a do tego supersampling. Sam silnik sięga do dwukrotności rozdzielczości twojego ekranu na
każdą stronę: 4K na ekranie 1080p, 5K na ekranie 1440p, 8K na ekranie 4K. Są też MSAA, FXAA, TAA, filtry
tekstur do anizotropowego 16x, ostrzejsze cienie, wyostrzanie i przełącznik filtra retro gry.
Wszystko zaczyna od oryginalnego wyglądu gry. Obrazy tego, co potrafi, wyrenderowane w 16K:
[Co potrafi silnik](Graphics-pl#what-the-engine-can-do).

### <a name="what-do-render-limit-2x-and-4x-16x-mean"></a>Co oznacza limit renderowania 2x i 4x-16x?

Limit renderowania to, o ile obraz 3D może być większy od twojego ekranu, na każdą stronę. **2x** to tyle, ile
silnik potrafi sam, i jest bezpieczne na każdym PC. **4x, 8x i 16x** to beta moda, która idzie
dalej: dużo ostrzej, ale ekstremalnie wymagająco. Ma znaczenie tylko wtedy, gdy rozdzielczość 3D i supersampling
żądają więcej niż dwukrotności twojego ekranu. Zobacz [Limit renderowania: 2x czy 4x-16x?](Graphics-pl#render-limit-2x-or-4x-16x).

### <a name="can-it-go-even-higher-like-16k"></a>Czy może iść jeszcze wyżej, na przykład do 16K?

Tak, jako beta: limit renderowania 4x, 8x lub 16x na stronie [Grafika](Graphics-pl#beta-render-limit) wychodzi poza
2x silnika, aż do 15360×8640 (16K). To jest przeznaczone do testowania najmocniejszych kart graficznych i ekstremalnie
wymagające. Najpierw wyłącz MSAA i TAA: tam też działają, ale potrzebują dużo pamięci graficznej, a gdy jej
zabraknie, gra się zawiesza. Jeśli gra nie zakończy się prawidłowo, gdy beta jest włączona, następne uruchomienie samo wraca
do 2x.

### <a name="why-can-i-pick-shadow-sizes-up-to-262144-when-my-graphics-card-cant-do-them"></a>Dlaczego mogę wybrać rozmiar cieni do 262144, skoro moja karta graficzna tego nie potrafi?

Mod sprawdza przy każdym uruchomieniu, jak dużą teksturę pozwala twoja karta (16384 lub 32768 na obecnych kartach). Jeśli
wybierzesz więcej, używa tego limitu i pokazuje „(MAKS)” obok wartości, więc nic się nie psuje. Większe
wartości są dla kart graficznych, które kiedyś pozwolą na więcej: wtedy zadziałają bez aktualizacji moda. Zobacz
[Rozdzielczość cieni w szczegółach](Graphics-pl#shadow-resolution-in-detail), także o tym, ile pamięci graficznej
potrzebuje każdy rozmiar.
### <a name="can-i-make-the-game-brighter"></a>Czy mogę rozjaśnić grę?

Tak. **Jasność** na karcie EKRAN strony [Grafika](Graphics-pl#screen) rozjaśnia scenę 3D
(do 200 %) albo ją przyciemnia (do 50 %). Menu i teksty zostają bez zmian.

### <a name="can-i-limit-the-frame-rate-or-turn-off-vsync"></a>Czy mogę ograniczyć liczbę klatek albo wyłączyć VSync?

Tak, na karcie EKRAN strony [Grafika](Graphics-pl#screen): **VSync** (wł., wył., adaptacyjny, szybki) i
**limit FPS** od 30 do 240.

### <a name="can-i-move-the-shell-display-or-the-fps-display"></a>Czy mogę przesunąć wskaźnik nabojów albo wyświetlanie FPS?

Tak. Na karcie EKRAN strony [Grafika](Graphics-pl#screen) **wskaźnik nabojów** i **wyświetlanie FPS** można każde
przenieść do dowolnego rogu albo na środek u góry lub u dołu, niezależnie od siebie. Jeśli oba używają tego samego miejsca,
wyświetlanie FPS ustawia się tuż nad wskaźnikiem nabojów. **Duży wskaźnik** w menu głównym nadal podwaja wskaźnik nabojów.

### <a name="why-is-there-no-ambient-occlusion-or-field-of-view-setting"></a>Dlaczego nie ma ustawienia okluzji otoczenia ani pola widzenia?

Okluzja otoczenia (SSAO, SSIL) i odbicia w przestrzeni ekranu zostały przetestowane na scenach gry i nie zmieniają
tam nic widocznego. Pole widzenia gra ustawia sama w każdej klatce, więc ustawienie moda byłoby
od razu nadpisywane.

### <a name="does-it-work-on-a-1610-or-ultrawide-screen"></a>Czy działa na ekranie 16:10 albo ultrapanoramicznym?

Tak. Gra zawsze pokazuje obraz 16:9 z czarnymi pasami przy innych proporcjach, a wartości rozdzielczości
moda odnoszą się do wysokości tego obrazu. Zobacz [Grafika](Graphics-pl#other-aspect-ratios).

### <a name="why-do-the-colors-look-stepped-color-banding"></a>Dlaczego kolory wyglądają schodkowo (pasma kolorów)?

To własny filtr retro gry, redukcja kolorów, która jest częścią jej wyglądu. Możesz go wyłączyć na
stronie [Grafika](Graphics-pl#screen) (karta EKRAN, filtr retro: wył.). Dla jeszcze gładszych ciemnych przejść
włącz też **usuwanie pasm** tuż pod nim.

### <a name="do-the-graphics-settings-affect-the-leaderboard"></a>Czy ustawienia grafiki wpływają na ranking?

Nie, na osiągnięcia też nie. Zmieniają tylko to, jak gra jest rysowana na twoim ekranie.

### <a name="which-game-versions-are-supported"></a>Które wersje gry są obsługiwane?

Mod był testowany z **Buckshot Roulette V2.2.0 (Steam) na Windowsie**. Aktualizacja gry może go zepsuć. Jeśli tak
się stanie, usuń moda (instalator → **Usuń moda** albo `uninstall.bat`) albo poczekaj na aktualizację moda i
[zgłoś to](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose).

### <a name="the-game-crashed-or-froze-how-can-i-find-out-why"></a>Gra się wysypała albo zawiesiła. Jak mogę sprawdzić dlaczego?

Włącz **Dziennik debugowania** w menu moda i graj dalej. Mod zapisuje wszystko, co robi, FPS, przycięcia
i linie błędów gry do `mods\buckshot_modmenu.log` w folderze gry, zapisywanego wiersz po wierszu, więc
przy awarii nic nie ginie. Przechowuje do 128 MB z wielu sesji. Zobacz
[Dziennik debugowania](Troubleshooting-pl#the-debug-log).

### <a name="how-do-i-know-the-mod-is-running-and-which-version-i-have"></a>Skąd wiem, że mod działa i jaką mam wersję?

Spójrz w lewy dolny róg menu głównego gry. Od v1.5.0 mod dodaje swój wiersz zaraz po
wersji gry: `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`. Druga liczba to wersja
moda. Instalator też pokazuje po uruchomieniu, która wersja jest zainstalowana. Ten wiersz zmienia tylko tekst na twoim ekranie; nie wpływa na dołączanie do lobby trybu wieloosobowego.

### <a name="does-it-work-on-linux-steam-deck-or-mac"></a>Czy działa na Linuksie, Steam Decku albo Macu?

Nie testowano. Instalator i `install.bat` wymagają Windowsa. Jeśli spróbujesz instalacji ręcznej pod Protonem, podziel się,
jak poszło, w [Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).

### <a name="how-do-i-change-the-language"></a>Jak zmienić język?

Zmień go we własnych ustawieniach gry. Mod podąża za nim automatycznie, także gdy gra działa.
Ta wiki jest w tych samych 16 językach: użyj paska języków na górze strony. Zobacz
[Tłumaczenia](Translations-pl).

### <a name="can-i-use-another-key-than-f1"></a>Czy mogę używać innego klawisza niż F1?

Z menu jeszcze nie. Jeśli nie boisz się edytować skryptu, zmień `const MENU_KEY := KEY_F1` blisko
początku pliku `mods\buckshot_modmenu.gd` w folderze gry (na przykład na `KEY_F3`; F2 to klawisz własnego
przedmiotu *nabój na koniec*). Ponowna instalacja, aktualizacja albo naprawa moda nadpisuje tę zmianę.

### <a name="where-are-my-settings-and-how-do-i-reset-them"></a>Gdzie są moje ustawienia i jak je zresetować?

W `%APPDATA%\Godot\app_userdata\Buckshot Roulette\buckshot_modmenu.cfg`. Zamknij grę i usuń
ten plik, żeby wrócić do wartości domyślnych (tylko podpowiedź włączona, grafika jak w oryginale). Dla samej
grafiki kliknij **[ RESETUJ ]** na stronie grafiki; resetuje wszystkie trzy karty.

### <a name="does-it-work-together-with-other-mods"></a>Czy działa razem z innymi modami?

Jeśli inny mod też używa `override.cfg`, oba muszą być w tym samym pliku. Instalator i `install.bat` zapisują kopię
istniejącego `override.cfg` jako `override.cfg.bak`. Dodaj z powrotem ręcznie wiersze `[autoload]` drugiego moda, zobacz
[Instalacja ręczna](Installation-pl#manual-installation).

### <a name="what-does-it-cost"></a>Ile to kosztuje?

Nic. Mod jest darmowy i ma otwarty kod źródłowy na
[licencji MIT](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/LICENSE).

---

Nie ma tu twojego pytania? [Zapytaj w Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
