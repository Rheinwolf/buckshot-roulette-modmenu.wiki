<!-- translation: Troubleshooting 9dc1dd0ead2aa181 -->
<!-- languages -->
[English](Troubleshooting) · [Eesti](Troubleshooting-et) · [Русский](Troubleshooting-ru) · [Español (Latinoamérica)](Troubleshooting-es-419) · [Español (España)](Troubleshooting-es) · [Français](Troubleshooting-fr) · [Italiano](Troubleshooting-it) · [日本語](Troubleshooting-ja) · [한국어](Troubleshooting-ko) · [Polski](Troubleshooting-pl) · [Português](Troubleshooting-pt) · **Deutsch** · [Türkçe](Troubleshooting-tr) · [Українська](Troubleshooting-uk) · [简体中文](Troubleshooting-zh-Hans) · [繁體中文](Troubleshooting-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Diese Seite wurde mit KI-Hilfe aus dem Englischen übersetzt. Maßgeblich ist die [englische Fassung](Troubleshooting); weicht die Übersetzung ab, gilt das Englische. Verbesserungen sind sehr willkommen: [so hilfst du mit](Translations-de#help-with-the-translations).

## <a name="is-the-mod-loaded"></a>Ist die Mod geladen?

Schau unten links ins Hauptmenü des Spiels. Wenn die Mod geladen ist, folgt dort auf die Version des Spiels
die Zeile der Mod, zum Beispiel `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` (seit
v1.5.0). Sie sagt dir auch, welche Mod-Version du hast. Fehlt die Zeile, hat das Spiel die
Mod nicht geladen: siehe [F1 tut nichts](#f1-does-nothing).

## <a name="checking-the-game-log"></a>Das Spiel-Log prüfen

Viele Probleme lassen sich mit dem Spiel-Log eingrenzen:

1. **Schließ das Spiel.** Das Log wird erst vollständig geschrieben, wenn das Spiel beendet wird.
2. Öffne `%APPDATA%\Godot\app_userdata\Buckshot Roulette\logs\godot.log` (füg den Pfad in die
   Adressleiste des Explorers ein).
3. Such nach `[ModMenu]`.

Siehst du eine Zeile wie `[ModMenu] vX.Y.Z loaded - F1 = mod menu (language: DE)`, läuft die Mod.
Gibt es gar keine `[ModMenu]`-Zeile, hat das Spiel die Mod nicht geladen. Wenn du Grafikeinstellungen geändert hast,
listet sie eine zweite Zeile wie `[ModMenu] graphics: res=native ss=off limit=2x upscale=bilinear msaa=2 ...` auf.
Solange das Beta-Render-Limit an ist, erscheint auch `[ModMenu] graphics: beta render on`.

> [!WARNING]
> Das Log kann deinen **Steam-Namen und deine Steam-ID** enthalten. Wenn du es irgendwo postest, kopier nur die
> `[ModMenu]`-Zeilen und die Fehlerzeilen und entferne alles Persönliche.

## <a name="the-debug-log"></a>Das Debug-Log

Für Probleme, die schwer zu fassen sind (Abstürze, Einfrieren, Ruckler, etwas, das nur ab und zu passiert),
schalte **Debug-Log** im Mod-Menü ein. Ab dann schreibt die Mod in
`mods\buckshot_modmenu.log` im Spielordner, auch in späteren Sitzungen, bis du es wieder ausschaltest.
Jede Zeile hat einen Zeitstempel und wird sofort gespeichert, sodass nichts verloren geht, wenn das Spiel abstürzt oder einfriert.

Es enthält:

- Zeilen `=== start` und `=== end` um jede Sitzung. Ein Start ohne Ende heißt, dass das Spiel abgestürzt ist,
  eingefroren war oder gewaltsam geschlossen wurde. Die nächste Sitzung sagt das dann in ihren ersten Zeilen.
- Dein System: Windows-Version, CPU, Grafikkarte, die Treiberversion (nur beim Spielstart gelesen,
  weil Windows dafür ein paar Sekunden braucht), die größte Textur, die deine Karte erlaubt, Bildschirm-
  und Fenstergröße und alle Mod- und Grafikeinstellungen.
- Alles, was die Mod tut (`[mod]`), das Menü und das Fenster (`[ui]`), und was alle am Tisch ohnehin sehen
  (`[game]`: jede neue Ladung mit ihren Zahlen, jede abgefeuerte oder ausgeworfene Patrone). Die verborgene Reihenfolge erscheint nur,
  solange *Patronen-Reihenfolge* oder *Dealer weiß alles* an ist, wenn der Lauf ohnehin nicht mehr zählt.
- FPS, 3D-Auflösung, Videospeicher und Ruckler alle 10 Sekunden (`[perf]`), und jeden Moment, in dem das Spiel
  eine Sekunde oder länger stillstand.
- Die Fehlerzeilen aus dem eigenen Log des Spiels von deiner letzten Spielsitzung (`[engine]`), Wiederholungen gezählt.
  Andere Starts der Spiel-exe dazwischen (zum Beispiel Mod-Tests oder Werkzeuge) werden übersprungen, sodass ihre Fehler
  nie als deine auftauchen.

Das Log behält bis zu 128 MB: Bei 64 MB wird `buckshot_modmenu.log` zu `buckshot_modmenu.old.log`
(die ältere ersetzt) und eine neue Datei beginnt. Steam-IDs und dein Windows-Benutzername werden maskiert, sodass du
Teile davon in einem Issue posten kannst. Der Name wird zu `<user>`, wo immer er ein Ordnername in einem Pfad ist, auch
außerhalb von `C:\Users` (zum Beispiel `D:\<user>\SteamLibrary`). Ist der Spielordner nicht beschreibbar, landet das Log neben den Einstellungen
(`%APPDATA%\Godot\app_userdata\Buckshot Roulette`), und die Mod sagt dir das.

## <a name="f1-does-nothing"></a>F1 tut nichts

- Zeigt das Hauptmenü kein `MOD MENU LOADED` neben der Version des Spiels, wurde die Mod gar nicht geladen.
  Die folgenden Punkte helfen.
- **Starte das Spiel neu**, wenn es lief, während du die Mod installiert hast.
- Prüf, ob der Spielordner `override.cfg` und `mods\buckshot_modmenu.gd` enthält. Wenn nicht, starte das
  Setup (es bietet dann **Reparieren** an) oder `install.bat` noch einmal und lies seine Meldungen.
- **Spiel verschoben**, auf ein anderes Laufwerk oder in eine andere Steam-Bibliothek? `override.cfg` enthält
  den vollen Pfad der Mod-Datei und nennt noch den alten Ordner. Starte das Setup noch einmal (seit v1.8.0
  bemerkt es das und bietet **Reparieren** an) oder `install.bat`.
- Gibt es `override.cfg`, aber ohne `BuckshotModMenu`, hat eine andere Mod oder ein Werkzeug sie ersetzt. Starte
  das Setup oder `install.bat` noch einmal, oder füg die Zeile von Hand ein ([Manuelle Installation](Installation-de#manual-installation)).
- Prüf das [Spiel-Log](#checking-the-game-log) auf `[ModMenu]`-Zeilen.
- Im Multiplayer ist das Menü absichtlich aus. F1 zeigt dann nur `MOD-MENÜ IST IM MULTIPLAYER AUS`.

## <a name="windows-says-windows-protected-your-pc"></a>Windows sagt „Der Computer wurde durch Windows geschützt“

Das Setup ist nicht code-signiert, deshalb hält SmartScreen es beim ersten Mal an. Klick auf **Weitere Informationen**, dann auf
**Trotzdem ausführen**. Um zu prüfen, ob die Datei echt ist, vergleich ihre SHA256-Prüfsumme mit den Release-Notes,
siehe [Installation](Installation-de#windows-protected-your-pc). Oder nimm stattdessen das Zip mit `install.bat`.

## <a name="the-setup-says-buckshot-roulette-was-not-found-automatically"></a>Das Setup sagt „Buckshot Roulette wurde nicht automatisch gefunden.“

Klick auf **Ändern...** und wähle `Buckshot Roulette.exe` im Spielordner. In Steam: Rechtsklick auf das Spiel,
dann **Verwalten** → **Lokale Dateien durchsuchen**. Mit `install.bat` gib den Ordner von Hand an, siehe
[Installation](Installation-de#installbat-cant-find-the-game).

## <a name="no-write-access-to-the-game-folder"></a>„Kein Schreibzugriff auf den Spielordner.“

Steam unter `C:\Program Files (x86)` braucht Administratorrechte. Klick im Setup auf
**Als Administrator ausführen**. Beim Zip: Rechtsklick auf `install.bat` und **Als Administrator ausführen** wählen.

## <a name="the-installer-says--is-a-link"></a>Der Installer sagt „... ist eine Verknüpfung“

Der Spielordner, sein Ordner `mods`, `override.cfg` oder eine andere Datei, die der Installer anfassen würde, ist ein symbolischer
Link, eine Junction oder ein Hardlink (zum Beispiel angelegt von einem Werkzeug, das Spiele auf ein anderes Laufwerk verschiebt). Zur Sicherheit
schreiben das Setup und `install.bat` nie durch Links, weil ein Link irgendwohin auf deinem PC zeigen könnte.
Ersetz den Link durch den echten Ordner oder die echte Datei (oder zeig dem Setup den echten Spielordner) und versuch es noch einmal.

Ein Link in einem Ordner *über* dem Spielordner ist in Ordnung: Die Installer schreiben dann den echten Pfad des Spielordners
in `override.cfg`.

## <a name="the-setup-says-version--is-installed-newer-than-this-setup"></a>Das Setup sagt „Version ... ist installiert, neuer als dieses Setup“

Du hast ein älteres Setup gestartet. Lade das neueste aus dem
[neuesten Release](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) herunter. Wenn du wirklich
die ältere Version willst, klick auf **Trotzdem ... installieren**; deine Einstellungen bleiben.

## <a name="the-setup-is-in-the-wrong-language"></a>Das Setup ist in der falschen Sprache

Das Setup öffnet sich in der Sprache, die im Spiel eingestellt ist, oder in deiner Windows-Sprache, wenn du das
Spiel noch nicht gestartet hast. Klick auf den Knopf mit der Weltkugel oben rechts im Fenster, um eine andere zu wählen. Das Setup
merkt sich die Wahl nicht und ändert nichts am Spiel.

## <a name="the-shell-display-doesnt-show-up"></a>Die Patronenanzeige erscheint nicht

Die Anzeige erscheint nur während eines **Einzelspieler-Matches**. Die Leaderboard-Zeile ist immer da. Die
Patronenzahlen und die Patronenreihe erscheinen nur, wenn die Merkhilfe oder *Patronen-Reihenfolge* an ist; dann bleiben sie
das ganze Match (`0 SCHARF 0 LEER` zwischen zwei Ladungen). Öffne das Menü mit F1 und prüf die Optionen.

Sie sitzt oben links, außer du hast sie verschoben: Prüf **Patronenanzeige** im Tab BILD der Seite
[Grafik](Graphics-de#screen).

## <a name="a-shell-i-saw-with-the-burner-phone-or-magnifier-stays-gray"></a>Eine Patrone, die ich mit dem Wegwerfhandy oder der Lupe gesehen habe, bleibt grau

Die Mod erkennt das Handy am Text, den das Spiel zeigt, und die Lupe an der Animation des Spielers. Ein
Spiel-Update kann beides ändern. Prüf das [Spiel-Log](#checking-the-game-log): Die Zeile
`[ModMenu] single-player detected (... phone/magnifier tracking: true)` heißt, dass die Mod beides gefunden hat, und
jedes Aufdecken fügt eine Zeile wie `[ModMenu] burner phone showed shell 4` oder
`[ModMenu] magnifier showed shell 1` hinzu. Steht dort `false` oder fehlen die Zeilen zum Aufdecken,
[melde es bitte](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose) mit deiner
Spielversion und Sprache.

## <a name="the-leaderboard-line-says-no-but-i-turned-the-cheats-off"></a>Die Leaderboard-Zeile sagt NEIN, obwohl ich die Cheats ausgeschaltet habe

Das ist so gewollt. Sobald während eines Laufs ein Cheat oder eine Mod an war, bleibt dieser Lauf markiert, auch wenn du sie wieder
ausschaltest: kein Leaderboard, keine Erfolge. Dein nächster Lauf beginnt sauber.

## <a name="i-dont-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>Ich bekomme die Lupe oder das Wegwerfhandy nicht mehr

Das ist so gewollt, solange der Cheat *Patronen-Reihenfolge* an ist: Du kennst ohnehin jede Patrone. Siehe
[Lupe und Wegwerfhandy](Cheats-and-mods-de#magnifying-glass-and-burner-phone).

## <a name="a--use--button-says-only-on-your-turn-or-not-possible-now"></a>Ein Knopf [ NUTZEN ] sagt „NUR WENN DU DRAN BIST“ oder „GERADE NICHT MÖGLICH“

**Leben auffüllen**, **Dealer auf 1 Leben** und **Patrone im Lauf umdrehen** funktionieren nur in einem Einzelspieler-Match, wenn
du dran bist und es etwas zu tun gibt (zum Beispiel nicht mit vollen Leben oder wenn der Dealer nur noch 1
Leben hat).

## <a name="cheats-inactive-no-leaderboard-protection"></a>„CHEATS WIRKUNGSLOS (LEADERBOARD-SCHUTZ FEHLT)“

In der Patronenanzeige erscheint das als `CHEATS AUS: LEADERBOARD-SCHUTZ FEHLT`. Die Mod hat keinen sicheren
Weg gefunden, den Upload der Punkte oder die Steam-Erfolge zu sperren, zum Beispiel weil ein Spiel-Update
etwas geändert hat. Um beides zu schützen, bleiben Cheats und Mods in diesem Lauf wirkungslos. Die Merkhilfe funktioniert weiterhin. [Melde es bitte](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)
mit deiner Spielversion.

## <a name="the-game-looks-different"></a>Das Spiel sieht anders aus

Etwas auf der Seite [Grafik](Graphics-de) ist geändert. Öffne das Menü mit F1: Die Zeile **Grafik** zeigt dann
`ANGEPASST` statt `ORIGINAL`. Öffne sie: Ein Stern (\*) neben einem Tab-Namen zeigt, auf welchen Tabs Einstellungen
geändert sind. Klick auf **[ ZURÜCKSETZEN ]**, um auf allen Tabs zum originalen Look des Spiels zurückzukehren.

Zu dunkel oder zu hell? Prüf **Helligkeit** im Tab BILD; 100 % ist das Original.

Wenn du in v0.9.9 bis v1.0.5 **Scharfe Grafik** benutzt hast, hat die Mod das als 3D-Auflösung **Nativ** übernommen.

## <a name="the-game-runs-slowly-or-stutters"></a>Das Spiel läuft langsam oder ruckelt

Höhere Grafikeinstellungen kosten Leistung, und das Spiel selbst ist in manchen Räumen schon anspruchsvoll.

1. Schalte die **FPS-Anzeige** auf der Grafik-Seite ein, um die Bildrate zu sehen.
2. Steht das **Render-Limit** über 2x, stell es zuerst zurück auf 2x. Die Beta ist extrem anspruchsvoll.
3. Senk dann die **3D-Auflösung** (zum Beispiel 720p oder 1080p mit FSR 1.0), dann **MSAA**.
4. Stell im Tab DETAILS die **Schatten-Auflösung** zurück auf 4096 und den **Schattenfilter** auf niedrig.
5. FXAA und Schärfen kosten kaum etwas und lassen Kanten trotzdem sauberer aussehen.
6. Prüf, ob das **FPS-Limit** im Tab BILD aus ist oder über der Bildrate liegt, die du willst.
7. **[ ZURÜCKSETZEN ]** gibt dir die originale Leistung des Spiels zurück.

## <a name="the-picture-tears-or-the-frame-rate-stays-at-60"></a>Das Bild reißt, oder die Bildrate bleibt bei 60

Beides kommt von den Einstellungen **VSync** und **FPS-Limit** im Tab BILD der Seite [Grafik](Graphics-de#screen).

- **Tearing** (ein waagerechter Schnitt durchs Bild, wenn sich die Kamera bewegt): Stell VSync auf **An**, oder auf
  **Schnell**, wenn dein Grafiktreiber das unterstützt.
- **Bildrate klebt an der Rate deines Monitors** (zum Beispiel 60): Das ist VSync **An**, wie im Original.
  Stell es auf **Aus** oder **Schnell** für mehr FPS. Bleibt die Bildrate bei einem niedrigeren Wert, prüf das **FPS-Limit**.
- **Schnell** verhält sich wie **An**, wenn der Grafiktreiber es nicht unterstützt.

## <a name="the-game-froze-after-i-changed-a-graphics-setting"></a>Das Spiel ist eingefroren, nachdem ich eine Grafikeinstellung geändert habe

Höchstwahrscheinlich ist der Grafikspeicher ausgegangen, meistens mit dem [Beta-Render-Limit](Graphics-de#beta-render-limit)
(4x, 8x oder 16x) zusammen mit MSAA oder TAA. Das Spiel kann das nicht abfangen und reagiert nicht mehr.

1. Drück **Strg+Alt+Entf**, öffne den **Task-Manager** und beende Buckshot Roulette dort.
2. Starte das Spiel neu. War die Beta an, geht die Mod von selbst zurück auf Render-Limit 2x und zeigt
   `RENDER-LIMIT ZURÜCK AUF 2X: DAS LETZTE SPIEL ENDETE NICHT SAUBER`. Alle anderen Einstellungen bleiben.
3. Bevor du die Beta noch einmal probierst, schalte **MSAA und TAA aus** und probier zuerst eine niedrigere 3D-Auflösung oder 4x.

## <a name="render-limit-back-to-2x-the-last-game-did-not-end-cleanly"></a>„RENDER-LIMIT ZURÜCK AUF 2X: DAS LETZTE SPIEL ENDETE NICHT SAUBER“

Das Spiel wurde geschlossen oder ist abgestürzt, während das Beta-Render-Limit an war, deshalb hat die Mod es sicherheitshalber
auf 2x zurückgesetzt. Alles andere bleibt, wie du es eingestellt hast. Du kannst die Beta auf der Seite [Grafik](Graphics-de)
wieder einschalten. Passiert es immer wieder, siehe [den Abschnitt oben](#the-game-froze-after-i-changed-a-graphics-setting).

## <a name="the-mod-shows-the-wrong-language"></a>Die Mod zeigt die falsche Sprache

Die Mod nutzt die Sprache, die in den Einstellungen des Spiels eingestellt ist. Stell sie dort um, und die Mod folgt sofort.
Liest sich ein Text in deiner Sprache falsch, siehe [Übersetzungen](Translations-de).

## <a name="the-mod-stopped-working-after-a-game-update"></a>Die Mod funktioniert nach einem Spiel-Update nicht mehr

Entferne die Mod, um ohne sie zu spielen (Setup → **Mod entfernen**, oder `uninstall.bat`), und
[eröffne bitte ein Issue](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose) mit der neuen
Spielversion.

---

Kommst du nicht weiter? [Frag in Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)
und nenn deine Mod-Version, die Spielversion und die `[ModMenu]`-Zeilen aus dem Log.
