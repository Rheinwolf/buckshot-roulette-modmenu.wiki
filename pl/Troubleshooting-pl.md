<!-- translation: Troubleshooting 9dc1dd0ead2aa181 -->
<!-- languages -->
[English](Troubleshooting) · [Eesti](Troubleshooting-et) · [Русский](Troubleshooting-ru) · [Español (Latinoamérica)](Troubleshooting-es-419) · [Español (España)](Troubleshooting-es) · [Français](Troubleshooting-fr) · [Italiano](Troubleshooting-it) · [日本語](Troubleshooting-ja) · [한국어](Troubleshooting-ko) · **Polski** · [Português](Troubleshooting-pt) · [Deutsch](Troubleshooting-de) · [Türkçe](Troubleshooting-tr) · [Українська](Troubleshooting-uk) · [简体中文](Troubleshooting-zh-Hans) · [繁體中文](Troubleshooting-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Ta strona została przetłumaczona z angielskiego z pomocą AI. Wersją główną jest [wersja angielska](Troubleshooting); jeśli się różnią, obowiązuje angielska. Poprawki są bardzo mile widziane: [jak pomóc](Translations-pl#help-with-the-translations).

## <a name="is-the-mod-loaded"></a>Czy mod jest załadowany?

Spójrz w lewy dolny róg menu głównego gry. Gdy mod jest załadowany, po wersji gry pojawia się tam
wiersz moda, na przykład `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` (od
v1.5.0). Mówi też, jaką wersję moda masz. Jeśli tego wiersza brakuje, gra nie wczytała
moda: zobacz [F1 nic nie robi](#f1-does-nothing).

## <a name="checking-the-game-log"></a>Sprawdzanie dziennika gry

Wiele problemów można zawęzić dzięki dziennikowi gry:

1. **Zamknij grę.** Dziennik jest zapisywany w całości dopiero, gdy gra się zamyka.
2. Otwórz `%APPDATA%\Godot\app_userdata\Buckshot Roulette\logs\godot.log` (wklej ścieżkę do
   paska adresu Eksploratora).
3. Wyszukaj `[ModMenu]`.

Jeśli widzisz wiersz taki jak `[ModMenu] vX.Y.Z loaded - F1 = mod menu (language: EN)`, mod działa.
Jeśli nie ma żadnego wiersza `[ModMenu]`, gra nie wczytała moda. Jeśli zmieniałeś ustawienia grafiki,
drugi wiersz, taki jak `[ModMenu] graphics: res=native ss=off limit=2x upscale=bilinear msaa=2 ...`, je wymienia.
Gdy beta limitu renderowania jest włączona, pojawia się też `[ModMenu] graphics: beta render on`.

> [!WARNING]
> Dziennik może zawierać twoją **nazwę Steam i Steam ID**. Jeśli gdzieś go publikujesz, kopiuj tylko
> wiersze `[ModMenu]` i wiersze błędów i usuń wszystko, co osobiste.

## <a name="the-debug-log"></a>Dziennik debugowania

Przy problemach, które trudno złapać (awarie, zawieszenia, przycięcia, coś, co dzieje się tylko od czasu
do czasu), włącz **Dziennik debugowania** w menu moda. Od tej chwili mod zapisuje do
`mods\buckshot_modmenu.log` w folderze gry, także w kolejnych sesjach, dopóki go znowu nie wyłączysz.
Każdy wiersz ma znacznik czasu i jest od razu zapisywany, więc nic nie ginie, gdy gra się wysypie lub zawiesi.

Zawiera:

- Wiersze `=== start` i `=== end` wokół każdej sesji. Start bez końca oznacza, że gra się wysypała,
  zawiesiła albo została zamknięta siłą. Następna sesja mówi wtedy o tym w pierwszych wierszach.
- Twój system: wersję Windowsa, procesor, kartę graficzną, wersję sterownika (odczytywaną dopiero przy starcie gry,
  bo Windows potrzebuje na to kilku sekund), największą teksturę, na jaką pozwala twoja karta, rozmiar ekranu
  i okna oraz wszystkie ustawienia moda i grafiki.
- Wszystko, co robi mod (`[mod]`), menu i okno (`[ui]`) oraz to, co i tak widzą wszyscy przy stole
  (`[game]`: każde nowe ładowanie z jego liczbami, każdy wystrzelony lub wyrzucony nabój). Ukryta kolejność pojawia się
  tylko wtedy, gdy włączona jest *kolejność nabojów* albo *krupier wie wszystko*, kiedy rozgrywka i tak już się nie liczy.
- FPS, rozdzielczość 3D, pamięć wideo i przycięcia co 10 sekund (`[perf]`) oraz każdą chwilę, w której gra
  stała w miejscu przez sekundę lub dłużej.
- Wiersze błędów z dziennika samej gry z twojej ostatniej sesji gry (`[engine]`), z policzonymi powtórzeniami.
  Inne uruchomienia pliku exe gry w międzyczasie (na przykład testy moda albo narzędzia) są pomijane, więc ich błędy
  nigdy nie pojawiają się jako twoje.

Dziennik przechowuje do 128 MB: przy 64 MB `buckshot_modmenu.log` staje się `buckshot_modmenu.old.log`
(zastępując starszy) i zaczyna się nowy plik. Steam ID i twoja nazwa użytkownika Windows są maskowane, więc
możesz wkleić jego fragmenty w issue. Nazwa staje się `<user>` wszędzie tam, gdzie jest nazwą folderu w ścieżce, także
poza `C:\Users` (na przykład `D:\<user>\SteamLibrary`). Jeśli w folderze gry nie można zapisywać, dziennik trafia obok ustawień
(`%APPDATA%\Godot\app_userdata\Buckshot Roulette`), a mod ci o tym mówi.

## <a name="f1-does-nothing"></a>F1 nic nie robi

- Jeśli menu główne nie pokazuje `MOD MENU LOADED` obok wersji gry, mod w ogóle nie został wczytany.
  Pomogą punkty poniżej.
- **Uruchom grę ponownie**, jeśli działała, gdy instalowałeś moda.
- Sprawdź, czy folder gry zawiera `override.cfg` i `mods\buckshot_modmenu.gd`. Jeśli nie, uruchom ponownie
  instalator (zaproponuje wtedy **Napraw**) albo `install.bat` i przeczytaj jego komunikaty.
- **Przeniesiono grę** na inny dysk lub do innej biblioteki Steam? `override.cfg` zawiera pełną ścieżkę pliku
  moda i wciąż wskazuje stary folder. Uruchom ponownie instalator (od v1.8.0 zauważa to i proponuje
  **Napraw**) albo `install.bat`.
- Jeśli `override.cfg` istnieje, ale nie wspomina o `BuckshotModMenu`, inny mod lub narzędzie go zastąpiło. Uruchom
  ponownie instalator albo `install.bat` albo dopisz wiersz ręcznie ([Instalacja ręczna](Installation-pl#manual-installation)).
- Sprawdź, czy w [dzienniku gry](#checking-the-game-log) są wiersze `[ModMenu]`.
- W trybie wieloosobowym menu jest celowo wyłączone. F1 pokazuje wtedy tylko `MENU MODA JEST WYŁĄCZONE W TRYBIE WIELOOSOBOWYM`.

## <a name="windows-says-windows-protected-your-pc"></a>Windows pisze „System Windows ochronił ten komputer”

Instalator nie ma podpisu cyfrowego, więc SmartScreen za pierwszym razem go zatrzymuje. Kliknij **Więcej informacji**, a potem
**Uruchom mimo to**. Żeby sprawdzić, czy plik jest prawdziwy, porównaj jego sumę kontrolną SHA256 z informacjami
o wydaniu, zobacz [Instalacja](Installation-pl#windows-protected-your-pc). Albo użyj zamiast tego pliku zip z `install.bat`.

## <a name="the-setup-says-buckshot-roulette-was-not-found-automatically"></a>Instalator pisze „Nie znaleziono automatycznie Buckshot Roulette.”

Kliknij **Zmień...** i wybierz `Buckshot Roulette.exe` w folderze gry. W Steamie: kliknij grę prawym przyciskiem,
potem **Zarządzaj** → **Przeglądaj pliki lokalne**. Z `install.bat` podaj folder ręcznie, zobacz
[Instalacja](Installation-pl#installbat-cant-find-the-game).

## <a name="no-write-access-to-the-game-folder"></a>„Brak prawa zapisu w folderze gry.”

Steam w `C:\Program Files (x86)` wymaga uprawnień administratora. W instalatorze kliknij
**Uruchom jako administrator**. Z plikiem zip kliknij prawym przyciskiem `install.bat` i wybierz **Uruchom jako administrator**.

## <a name="the-installer-says--is-a-link"></a>Instalator pisze „... to łącze”

Folder gry, jego folder `mods`, `override.cfg` albo inny plik, którego dotknąłby instalator, jest dowiązaniem
symbolicznym, punktem połączenia lub dowiązaniem twardym (na przykład utworzonym przez narzędzie, które przenosi gry na inny dysk). Ze względów bezpieczeństwa
instalator i `install.bat` nigdy nie zapisują przez łącza, bo łącze może wskazywać dowolne miejsce na twoim komputerze.
Zastąp łącze prawdziwym folderem lub plikiem (albo wskaż instalatorowi prawdziwy folder gry) i spróbuj ponownie.

Łącze w folderze *powyżej* folderu gry nie przeszkadza: instalatory zapisują wtedy do `override.cfg` prawdziwą
ścieżkę folderu gry.

## <a name="the-setup-says-version--is-installed-newer-than-this-setup"></a>Instalator pisze „Zainstalowana jest wersja ..., nowsza niż ten instalator.”

Uruchomiłeś starszy instalator. Pobierz najnowszy z
[najnowszego wydania](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest). Jeśli naprawdę
chcesz starszą wersję, kliknij **Zainstaluj mimo to ...**; twoje ustawienia zostają.

## <a name="the-setup-is-in-the-wrong-language"></a>Instalator jest w złym języku

Instalator otwiera się w języku ustawionym w grze albo w języku twojego Windowsa, jeśli jeszcze nie uruchamiałeś
gry. Kliknij przycisk z globusem w prawym górnym rogu okna, żeby wybrać inny. Instalator
nie zapamiętuje wyboru i niczego nie zmienia w grze.

## <a name="the-shell-display-doesnt-show-up"></a>Wskaźnik nabojów się nie pokazuje

Wskaźnik pojawia się tylko podczas **meczu jednoosobowego**. Linia rankingu jest zawsze widoczna. Liczby
nabojów i rząd nabojów pojawiają się tylko wtedy, gdy włączona jest podpowiedź albo *kolejność nabojów*; zostają wtedy przez
cały mecz (`OSTRE 0 ŚLEPE 0` między dwoma ładowaniami). Otwórz menu klawiszem F1 i sprawdź opcje.

Jest w lewym górnym rogu, chyba że go przeniosłeś: sprawdź **Wskaźnik nabojów** na karcie EKRAN strony
[Grafika](Graphics-pl#screen).

## <a name="a-shell-i-saw-with-the-burner-phone-or-magnifier-stays-gray"></a>Nabój, który widziałem przez jednorazowy telefon albo lupę, zostaje szary

Mod rozpoznaje telefon po tekście, który pokazuje gra, a lupę po animacji gracza.
Aktualizacja gry może zmienić jedno i drugie. Sprawdź [dziennik gry](#checking-the-game-log): wiersz
`[ModMenu] single-player detected (... phone/magnifier tracking: true)` oznacza, że mod znalazł oba, a
każde odkrycie dodaje wiersz taki jak `[ModMenu] burner phone showed shell 4` albo
`[ModMenu] magnifier showed shell 1`. Jeśli jest tam `false` albo brakuje wierszy odkryć,
[zgłoś to](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose), podając
wersję i język gry.

## <a name="the-leaderboard-line-says-no-but-i-turned-the-cheats-off"></a>Linia rankingu pokazuje NIE, chociaż wyłączyłem oszustwa

Tak ma być. Gdy w trakcie rozgrywki oszustwo albo mod był włączony, ta rozgrywka zostaje oznaczona, nawet jeśli
znowu go wyłączysz: bez rankingu, bez osiągnięć. Twoja następna rozgrywka zaczyna się czysto.

## <a name="i-dont-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>Nie dostaję już lupy ani jednorazowego telefonu

Tak ma być, gdy włączone jest oszustwo *kolejność nabojów*: i tak znasz każdy nabój. Zobacz
[Lupa i jednorazowy telefon](Cheats-and-mods-pl#magnifying-glass-and-burner-phone).

## <a name="a--use--button-says-only-on-your-turn-or-not-possible-now"></a>Przycisk [ UŻYJ ] pokazuje „TYLKO W TWOJEJ TURZE” albo „TERAZ NIEMOŻLIWE”

**Uzupełnij życia**, **krupier na 1 życie** i **odwróć nabój w komorze** działają tylko w meczu jednoosobowym, w
twojej turze, gdy jest coś do zrobienia (na przykład nie przy pełnych życiach albo gdy krupierowi zostało tylko 1
życie).

## <a name="cheats-inactive-no-leaderboard-protection"></a>„OSZUSTWA NIEAKTYWNE (BRAK OCHRONY RANKINGU)”

We wskaźniku nabojów pokazuje się to jako `OSZUSTWA WYŁ.: BRAK OCHRONY RANKINGU`. Mod nie znalazł bezpiecznego
sposobu, żeby zablokować wysłanie wyniku albo osiągnięcia Steam, na przykład dlatego, że aktualizacja gry coś
zmieniła. Żeby chronić jedno i drugie, oszustwa i mody pozostają w tej rozgrywce nieaktywne. Podpowiedź nadal działa. [Zgłoś to](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose),
podając wersję gry.

## <a name="the-game-looks-different"></a>Gra wygląda inaczej

Coś na stronie [Grafika](Graphics-pl) jest zmienione. Otwórz menu klawiszem F1: linia **Grafika** pokazuje wtedy
`WŁASNE` zamiast `ORYGINAŁ`. Otwórz ją: gwiazdka (\*) obok nazwy karty pokazuje, na których kartach zmieniono
ustawienia. Kliknij **[ RESETUJ ]**, żeby wrócić do oryginalnego wyglądu gry na wszystkich kartach.

Za ciemno albo za jasno? Sprawdź **Jasność** na karcie EKRAN; 100 % to oryginał.

Jeśli używałeś **ostrej grafiki** w v0.9.9 do v1.0.5, mod przeniósł to jako rozdzielczość 3D **Natywna**.

## <a name="the-game-runs-slowly-or-stutters"></a>Gra działa wolno albo się tnie

Wyższe ustawienia grafiki kosztują wydajność, a sama gra jest już wymagająca w niektórych pomieszczeniach.

1. Włącz **wyświetlanie FPS** na stronie grafiki, żeby widzieć liczbę klatek.
2. Jeśli **limit renderowania** jest powyżej 2x, najpierw ustaw go z powrotem na 2x. Beta jest ekstremalnie wymagająca.
3. Potem obniż **rozdzielczość 3D** (na przykład 720p lub 1080p z FSR 1.0), potem **MSAA**.
4. Na karcie SZCZEGÓŁY ustaw **rozdzielczość cieni** z powrotem na 4096, a **filtr cieni** na niski.
5. FXAA i wyostrzanie kosztują prawie nic, a krawędzie i tak wyglądają czyściej.
6. Sprawdź, czy **limit FPS** na karcie EKRAN jest wyłączony albo powyżej liczby klatek, którą chcesz.
7. **[ RESETUJ ]** przywraca oryginalną wydajność gry.

## <a name="the-picture-tears-or-the-frame-rate-stays-at-60"></a>Obraz się rozrywa albo liczba klatek zostaje na 60

Jedno i drugie wynika z ustawień **VSync** i **limit FPS** na karcie EKRAN strony [Grafika](Graphics-pl#screen).

- **Rozrywanie** (poziome cięcie przez obraz, gdy kamera się porusza): ustaw VSync na **Wł.** albo na
  **Szybki**, jeśli twój sterownik grafiki go obsługuje.
- **Liczba klatek utknęła na odświeżaniu twojego monitora** (na przykład 60): to VSync **Wł.**, jak w oryginale.
  Ustaw go na **Wył.** albo **Szybki**, żeby mieć więcej FPS. Jeśli liczba klatek zostaje na niższej wartości, sprawdź **limit FPS**.
- **Szybki** zachowuje się jak **Wł.**, gdy sterownik grafiki go nie obsługuje.

## <a name="the-game-froze-after-i-changed-a-graphics-setting"></a>Gra się zawiesiła po zmianie ustawienia grafiki

Najprawdopodobniej zabrakło pamięci graficznej, zwykle przy [becie limitu renderowania](Graphics-pl#beta-render-limit)
(4x, 8x lub 16x) razem z MSAA lub TAA. Gra nie potrafi tego wyłapać i przestaje odpowiadać.

1. Naciśnij **Ctrl+Alt+Del**, otwórz **Menedżera zadań** i zakończ tam Buckshot Roulette.
2. Uruchom grę ponownie. Jeśli beta była włączona, mod sam wraca do limitu renderowania 2x i pokazuje
   `LIMIT RENDEROWANIA ZNÓW 2X: OSTATNIA GRA NIE ZAKOŃCZYŁA SIĘ PRAWIDŁOWO`. Wszystkie inne ustawienia zostają.
3. Zanim znowu spróbujesz bety, wyłącz **MSAA i TAA** i najpierw spróbuj niższej rozdzielczości 3D albo 4x.

## <a name="render-limit-back-to-2x-the-last-game-did-not-end-cleanly"></a>„LIMIT RENDEROWANIA ZNÓW 2X: OSTATNIA GRA NIE ZAKOŃCZYŁA SIĘ PRAWIDŁOWO”

Gra została zamknięta albo się wysypała, gdy beta limitu renderowania była włączona, więc mod dla bezpieczeństwa ustawił go z powrotem na 2x.
Wszystko inne zostaje tak, jak ustawiłeś. Możesz znowu włączyć betę na stronie [Grafika](Graphics-pl).
Jeśli to się powtarza, zobacz [sekcję wyżej](#the-game-froze-after-i-changed-a-graphics-setting).

## <a name="the-mod-shows-the-wrong-language"></a>Mod pokazuje zły język

Mod używa języka ustawionego we własnych ustawieniach gry. Zmień go tam, a mod od razu za nim podąży.
Jeśli tekst w twoim języku brzmi źle, zobacz [Tłumaczenia](Translations-pl).

## <a name="the-mod-stopped-working-after-a-game-update"></a>Mod przestał działać po aktualizacji gry

Usuń moda, żeby grać bez niego (instalator → **Usuń moda** albo `uninstall.bat`), i
[otwórz issue](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose), podając nową
wersję gry.

---

Nadal nie wiesz, co dalej? [Zapytaj w Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)
i podaj wersję moda, wersję gry oraz wiersze `[ModMenu]` z dziennika.
