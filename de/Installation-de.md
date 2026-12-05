<!-- translation: Installation e4a43054fb9698ad -->
<!-- languages -->
[English](Installation) · [Eesti](Installation-et) · [Русский](Installation-ru) · [Español (Latinoamérica)](Installation-es-419) · [Español (España)](Installation-es) · [Français](Installation-fr) · [Italiano](Installation-it) · [日本語](Installation-ja) · [한국어](Installation-ko) · [Polski](Installation-pl) · [Português](Installation-pt) · **Deutsch** · [Türkçe](Installation-tr) · [Українська](Installation-uk) · [简体中文](Installation-zh-Hans) · [繁體中文](Installation-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Diese Seite wurde mit KI-Hilfe aus dem Englischen übersetzt. Maßgeblich ist die [englische Fassung](Installation); weicht die Übersetzung ab, gilt das Englische. Verbesserungen sind sehr willkommen: [so hilfst du mit](Translations-de#help-with-the-translations).

> [!IMPORTANT]
> Nimm immer das [neueste Release](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest).
> Alle älteren Versionen bleiben auf GitHub, damit die Geschichte vollständig ist, aber ihre Installer haben bekannte
> Sicherheitsprobleme: siehe [Bekannte Probleme in älteren Versionen](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/de/SECURITY.md#known-problems-in-older-versions).

## <a name="requirements"></a>Voraussetzungen

- Buckshot Roulette, **Steam-Version, unter Windows** (getestet mit V2.2.0).
- Dein eigenes Exemplar des Spiels. Die Mod enthält keine Spieldateien.

## <a name="install-with-the-setup-easiest"></a>Mit dem Setup installieren (am einfachsten)

1. Lade `buckshot-roulette-modmenu-vX.Y.Z-setup.exe` aus dem
   [neuesten Release](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) herunter und starte es.
2. Das Setup findet das Spiel von selbst, auch in anderen Steam-Bibliotheken. Zeigt es „Buckshot Roulette wurde
   nicht automatisch gefunden.“, klick auf **Ändern...** und wähle `Buckshot Roulette.exe` im Spielordner.
   So findest du den Ordner: In Steam Rechtsklick auf Buckshot Roulette → **Verwalten** → **Lokale Dateien durchsuchen**.
3. Klick auf **Installieren**. Wenn „Fertig!“ erscheint, klick auf **Spiel starten** (oder starte es über Steam) und drück
   **F1**. Das Setup kann sofort geschlossen werden, es muss nicht offen bleiben.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup.png" width="49%" alt="Das Setup hat das Spiel gefunden und ist bereit zur Installation">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-done.png" width="49%" alt="Das Setup ist fertig: Spiel starten und F1 drücken">
</p>

Unten links im Hauptmenü des Spiels folgt auf die Spielversion jetzt
`- VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` (mit der Mod-Version, die du installiert hast).

Das Setup öffnet sich in der Sprache, in der du das Spiel spielst (oder in deiner Windows-Sprache, wenn du das Spiel
noch nicht gestartet hast). Der Knopf mit der Weltkugel oben rechts wechselt zwischen allen 16 Sprachen.

Das Setup geht auch mit der Tastatur: **Tab** springt zwischen den Knöpfen, **Enter** startet die
Hauptaktion und **Esc** schließt das Fenster.

### <a name="windows-protected-your-pc"></a>„Der Computer wurde durch Windows geschützt“

Das Setup ist nicht code-signiert, deshalb kann Windows SmartScreen es beim ersten Mal anhalten. Klick auf **Weitere Informationen**,
dann auf **Trotzdem ausführen**. Auch dein Browser fragt eventuell, ob du die Datei behalten willst.

Um sicherzugehen, dass die Datei echt ist, vergleich ihre Prüfsumme mit der SHA256 in den
[Release-Notes](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest):

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\buckshot-roulette-modmenu-vX.Y.Z-setup.exe"
```

Der Quellcode des Setups ist [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs)
im Repository, seine Texte stehen in [`setup/Strings.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Strings.cs). Wenn du lieber gar keine exe ausführen willst, nimm das Zip weiter unten.

### <a name="no-write-access-to-the-game-folder"></a>„Kein Schreibzugriff auf den Spielordner.“

Steam ist oft unter `C:\Program Files (x86)` installiert, und dafür braucht man Administratorrechte. Das Setup zeigt dann
einen Knopf **Als Administrator ausführen**: Klick darauf und bestätige die Frage von Windows.

## <a name="install-with-the-zip-installbat"></a>Mit dem Zip installieren (install.bat)

1. Lade `buckshot-roulette-modmenu-vX.Y.Z.zip` aus dem
   [neuesten Release](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) herunter und entpacke es.
2. Doppelklick auf **`install.bat`**. Es findet die Steam-Installation automatisch, auch in anderen Steam-Bibliotheken.
3. Starte das Spiel und drück **F1**.

### <a name="installbat-cant-find-the-game"></a>install.bat findet das Spiel nicht

Starte den Installer aus PowerShell und gib den Ordner an, in dem `Buckshot Roulette.exe` liegt:

```powershell
.\install.ps1 -GamePath "D:\SteamLibrary\steamapps\common\Buckshot Roulette\Buckshot Roulette_windows"
```

### <a name="installbat-says-no-write-access-to-the-game-folder"></a>install.bat meldet „No write access to the game folder“

Rechtsklick auf `install.bat` und **Als Administrator ausführen** wählen.

## <a name="what-the-installers-change"></a>Was die Installer ändern

Das Setup und `install.bat` machen genau dasselbe:

| Wo | Datei | Was es ist |
|---|---|---|
| Spielordner | `mods\buckshot_modmenu.gd` | Die Mod selbst. |
| Spielordner | `override.cfg` | Sagt dem Spiel, dass es die Mod beim Start laden soll. |
| Spielordner | `override.cfg.bak` | Nur wenn du schon eine `override.cfg` hattest: deine alte Datei, beim Deinstallieren wiederhergestellt. |
| `%APPDATA%\Godot\app_userdata\Buckshot Roulette` | `buckshot_modmenu.cfg` | Deine Mod-Einstellungen, angelegt, sobald du eine Option änderst. |

Keine Spieldatei wird verändert, nichts wird heruntergeladen und sonst nichts auf deinem PC angefasst. Zur Sicherheit
verweigern beide die Arbeit, wenn der Spielordner, der Ordner `mods` oder eine dieser Dateien ein Link ist (ein symbolischer Link,
eine Junction oder ein Hardlink), und sie halten die Ordner geöffnet, während sie arbeiten. So können sie nie umgelenkt werden,
um woanders zu schreiben.

## <a name="update"></a>Aktualisieren

Lade das neueste Setup herunter und starte es: Es zeigt die Version, die du hast, und bietet **Auf X.Y.Z aktualisieren** an.
Oder lade das neue Zip herunter und starte `install.bat` noch einmal. In beiden Fällen wird nur die Mod-Datei ersetzt, und deine
Einstellungen bleiben erhalten.

## <a name="uninstall"></a>Deinstallieren

Starte das Setup und klick auf **Mod entfernen**, dann auf **Ja, entfernen**. Oder Doppelklick auf **`uninstall.bat`** aus
dem Zip. Beide entfernen `override.cfg` (nur, wenn sie von dieser Mod geschrieben wurde), stellen eine gesicherte
`override.cfg` wieder her und löschen die Mod-Datei, deine Mod-Einstellungen und das Debug-Log.

Von Hand: Schließ das Spiel und lösch `override.cfg` und `mods\buckshot_modmenu.gd` im Spielordner.

## <a name="manual-installation"></a>Manuelle Installation

1. Leg im Spielordner (wo `Buckshot Roulette.exe` liegt) einen Ordner `mods` an und kopier
   `mods/buckshot_modmenu.gd` hinein.
2. Leg neben der exe eine Datei `override.cfg` an (UTF-8 ohne BOM). Der Pfad muss **absolut** sein und
   Schrägstriche `/` verwenden:

   ```ini
   [autoload]

   BuckshotModMenu="C:/Program Files (x86)/Steam/steamapps/common/Buckshot Roulette/Buckshot Roulette_windows/mods/buckshot_modmenu.gd"
   ```

Wenn du schon eine `override.cfg` von einer anderen Mod hast, füg die Zeile `BuckshotModMenu=...` in deren
Abschnitt `[autoload]` ein, statt die Datei zu ersetzen.

Kommst du nicht weiter? Sieh dir die [Fehlerbehebung](Troubleshooting-de) an oder
[frag in Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
