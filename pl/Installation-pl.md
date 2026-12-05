<!-- translation: Installation e4a43054fb9698ad -->
<!-- languages -->
[English](Installation) · [Eesti](Installation-et) · [Русский](Installation-ru) · [Español (Latinoamérica)](Installation-es-419) · [Español (España)](Installation-es) · [Français](Installation-fr) · [Italiano](Installation-it) · [日本語](Installation-ja) · [한국어](Installation-ko) · **Polski** · [Português](Installation-pt) · [Deutsch](Installation-de) · [Türkçe](Installation-tr) · [Українська](Installation-uk) · [简体中文](Installation-zh-Hans) · [繁體中文](Installation-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Ta strona została przetłumaczona z angielskiego z pomocą AI. Wersją główną jest [wersja angielska](Installation); jeśli się różnią, obowiązuje angielska. Poprawki są bardzo mile widziane: [jak pomóc](Translations-pl#help-with-the-translations).

> [!IMPORTANT]
> Zawsze używaj [najnowszego wydania](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest).
> Wszystkie starsze wersje zostają na GitHubie, żeby historia była kompletna, ale ich instalatory mają
> znane problemy z bezpieczeństwem: zobacz [Znane problemy starszych wersji](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/pl/SECURITY.md#known-problems-in-older-versions).

## <a name="requirements"></a>Wymagania

- Buckshot Roulette, **wersja Steam, na Windowsie** (testowane z V2.2.0).
- Twoja własna kopia gry. Mod nie zawiera żadnych plików gry.

## <a name="install-with-the-setup-easiest"></a>Instalacja instalatorem (najprościej)

1. Pobierz `buckshot-roulette-modmenu-vX.Y.Z-setup.exe` z
   [najnowszego wydania](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) i uruchom go.
2. Instalator sam znajduje grę, także w innych bibliotekach Steam. Jeśli pokaże „Nie znaleziono automatycznie
   Buckshot Roulette.”, kliknij **Zmień...** i wybierz `Buckshot Roulette.exe` w folderze gry.
   Jak znaleźć folder: w Steamie kliknij prawym przyciskiem Buckshot Roulette → **Zarządzaj** → **Przeglądaj pliki lokalne**.
3. Kliknij **Zainstaluj**. Gdy pojawi się „Gotowe!”, kliknij **Uruchom grę** (albo uruchom ją ze Steama) i naciśnij
   **F1**. Instalator możesz od razu zamknąć, nie musi zostać otwarty.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup.png" width="49%" alt="Instalator znalazł grę i jest gotowy do instalacji">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-done.png" width="49%" alt="Instalator skończył: uruchom grę i naciśnij F1">
</p>

W lewym dolnym rogu menu głównego gry po wersji gry pojawia się teraz
`- VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` (z wersją moda, którą zainstalowałeś).

Instalator otwiera się w języku, w którym grasz (albo w języku Windowsa, jeśli jeszcze nie uruchamiałeś
gry). Przycisk z globusem w prawym górnym rogu przełącza między wszystkimi 16 językami.

Instalator działa też z klawiatury: **Tab** przechodzi między przyciskami, **Enter** uruchamia główną
akcję, a **Esc** zamyka okno.

### <a name="windows-protected-your-pc"></a>„System Windows ochronił ten komputer”

Instalator nie ma podpisu cyfrowego, więc Windows SmartScreen może go za pierwszym razem zatrzymać. Kliknij **Więcej informacji**,
a potem **Uruchom mimo to**. Przeglądarka też może zapytać, czy chcesz zachować plik.

Żeby mieć pewność, że plik jest prawdziwy, porównaj jego sumę kontrolną z SHA256 w
[informacjach o wydaniu](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest):

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\buckshot-roulette-modmenu-vX.Y.Z-setup.exe"
```

Kod źródłowy instalatora to [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs)
w repozytorium, a jego teksty są w [`setup/Strings.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Strings.cs). Jeśli wolisz nie uruchamiać żadnego pliku exe, użyj pliku zip opisanego niżej.

### <a name="no-write-access-to-the-game-folder"></a>„Brak prawa zapisu w folderze gry.”

Steam jest często zainstalowany w `C:\Program Files (x86)`, co wymaga uprawnień administratora. Instalator pokazuje wtedy
przycisk **Uruchom jako administrator**: kliknij go i potwierdź pytanie Windowsa.

## <a name="install-with-the-zip-installbat"></a>Instalacja z pliku zip (install.bat)

1. Pobierz `buckshot-roulette-modmenu-vX.Y.Z.zip` z
   [najnowszego wydania](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) i rozpakuj go.
2. Kliknij dwukrotnie **`install.bat`**. Sam znajduje instalację Steama, także w innych bibliotekach
   Steam.
3. Uruchom grę i naciśnij **F1**.

### <a name="installbat-cant-find-the-game"></a>install.bat nie znajduje gry

Uruchom instalator z PowerShella i podaj folder, w którym jest `Buckshot Roulette.exe`:

```powershell
.\install.ps1 -GamePath "D:\SteamLibrary\steamapps\common\Buckshot Roulette\Buckshot Roulette_windows"
```

### <a name="installbat-says-no-write-access-to-the-game-folder"></a>install.bat pisze „No write access to the game folder”

Kliknij prawym przyciskiem `install.bat` i wybierz **Uruchom jako administrator**.

## <a name="what-the-installers-change"></a>Co zmieniają instalatory

Instalator i `install.bat` robią dokładnie to samo:

| Gdzie | Plik | Co to jest |
|---|---|---|
| Folder gry | `mods\buckshot_modmenu.gd` | Sam mod. |
| Folder gry | `override.cfg` | Mówi grze, żeby wczytała moda przy starcie. |
| Folder gry | `override.cfg.bak` | Tylko jeśli miałeś już `override.cfg`: twój stary plik, przywracany przy odinstalowaniu. |
| `%APPDATA%\Godot\app_userdata\Buckshot Roulette` | `buckshot_modmenu.cfg` | Twoje ustawienia moda, tworzone, gdy zmienisz jakąś opcję. |

Żaden plik gry nie jest zmieniany, nic nie jest pobierane i nic innego na twoim komputerze nie jest ruszane. Ze względów bezpieczeństwa oba
odmawiają pracy, jeśli folder gry, folder `mods` albo któryś z tych plików jest łączem (dowiązaniem symbolicznym,
punktem połączenia lub dowiązaniem twardym), i trzymają foldery otwarte podczas pracy, więc nigdy nie da się ich przekierować,
żeby zapisywały gdzie indziej.

## <a name="update"></a>Aktualizacja

Pobierz najnowszy instalator i uruchom go: pokaże wersję, którą masz, i zaproponuje **Aktualizuj do X.Y.Z**.
Albo pobierz nowy plik zip i uruchom ponownie `install.bat`. W obu przypadkach wymieniany jest tylko plik moda, a twoje
ustawienia zostają.

## <a name="uninstall"></a>Odinstalowanie

Uruchom instalator i kliknij **Usuń moda**, a potem **Tak, usuń**. Albo kliknij dwukrotnie **`uninstall.bat`** z
pliku zip. Oba usuwają `override.cfg` (tylko jeśli zapisał go ten mod), przywracają zapisany
`override.cfg` i kasują plik moda, twoje ustawienia moda i dziennik debugowania.

Ręcznie: zamknij grę i usuń `override.cfg` oraz `mods\buckshot_modmenu.gd` w folderze gry.

## <a name="manual-installation"></a>Instalacja ręczna

1. W folderze gry (tam, gdzie jest `Buckshot Roulette.exe`) utwórz folder `mods` i skopiuj do niego
   `mods/buckshot_modmenu.gd`.
2. Obok pliku exe utwórz plik `override.cfg` (UTF-8 bez BOM). Ścieżka musi być **bezwzględna** i używać
   ukośników `/`:

   ```ini
   [autoload]

   BuckshotModMenu="C:/Program Files (x86)/Steam/steamapps/common/Buckshot Roulette/Buckshot Roulette_windows/mods/buckshot_modmenu.gd"
   ```

Jeśli masz już `override.cfg` od innego moda, dopisz wiersz `BuckshotModMenu=...` do jego
sekcji `[autoload]`, zamiast zastępować plik.

Nadal coś nie działa? Zajrzyj do [Rozwiązywania problemów](Troubleshooting-pl) albo
[zapytaj w Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
