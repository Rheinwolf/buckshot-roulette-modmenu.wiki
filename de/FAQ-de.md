<!-- translation: FAQ cc1aa26038a1724e -->
<!-- languages -->
[English](FAQ) · [Eesti](FAQ-et) · [Русский](FAQ-ru) · [Español (Latinoamérica)](FAQ-es-419) · [Español (España)](FAQ-es) · [Français](FAQ-fr) · [Italiano](FAQ-it) · [日本語](FAQ-ja) · [한국어](FAQ-ko) · [Polski](FAQ-pl) · [Português](FAQ-pt) · **Deutsch** · [Türkçe](FAQ-tr) · [Українська](FAQ-uk) · [简体中文](FAQ-zh-Hans) · [繁體中文](FAQ-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Diese Seite wurde mit KI-Hilfe aus dem Englischen übersetzt. Maßgeblich ist die [englische Fassung](FAQ); weicht die Übersetzung ab, gilt das Englische. Verbesserungen sind sehr willkommen: [so hilfst du mit](Translations-de#help-with-the-translations).

### <a name="is-this-an-official-mod"></a>Ist das eine offizielle Mod?

Nein. Es ist eine Fan-Mod von einem Hobby-Modder. Sie steht in keiner Verbindung zu Mike Klubnika oder
CRITICAL REFLEX und wird von ihnen nicht unterstützt.

### <a name="does-it-change-game-files"></a>Ändert sie Spieldateien?

Nein. Das Setup (oder `install.bat`) fügt dem Spielordner nur `override.cfg` und `mods\buckshot_modmenu.gd` hinzu.
Das Spiel liest `override.cfg` beim Start und lädt die Mod mit. Siehe
[Installation](Installation-de#what-the-installers-change).

### <a name="is-the-setup-exe-safe-windows-warns-about-it"></a>Ist die Setup-exe sicher? Windows warnt davor.

Die Warnung („Der Computer wurde durch Windows geschützt“) kommt, weil die exe nicht code-signiert ist: Ein Signatur-Zertifikat
kostet jedes Jahr Geld, das eine kostenlose Hobby-Mod nicht hat. Klick auf **Weitere Informationen**, dann auf
**Trotzdem ausführen**. Das Setup schreibt nur die beiden Dateien oben, lädt nichts herunter und ändert sonst nichts.
Sein Quellcode ist [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs),
und die Release-Notes nennen die SHA256-Prüfsumme jedes Downloads, sodass du deine mit
`Get-FileHash` prüfen kannst. Wenn du lieber keine exe ausführst, nimm das Zip: `install.bat` startet `install.ps1`, ein einfaches
PowerShell-Skript, das du vor dem Ausführen lesen kannst.

### <a name="is-the-memory-aid-cheating"></a>Ist die Merkhilfe Schummeln?

Sie zeigt nur, was du dir auch selbst merken könntest: die Zahlen, die das Spiel beim Laden der
Schrotflinte ansagt, minus die Patronen, die vor deinen Augen abgefeuert oder ausgeworfen wurden, und die Patronen, die dir das Wegwerfhandy oder
die Lupe gezeigt haben. Deshalb bleibt das Leaderboard mit ihr offen. Ob das fair ist, entscheiden letztlich der Entwickler und die Community. Wenn du
ganz sichergehen willst, schalte sie aus.

### <a name="can-a-run-with-cheats-or-mods-get-onto-the-leaderboard-or-unlock-achievements"></a>Kann ein Lauf mit Cheats oder Mods ins Leaderboard kommen oder Erfolge freischalten?

Nein. Sobald während eines Laufs ein Cheat oder eine Mod an war, sperrt die Mod den Upload der Punkte für diesen Lauf und
verhindert, dass die Steam-Erfolge des Spiels freigeschaltet werden, bis der Lauf vorbei ist. Kann sie nicht beides sicher sperren,
bleiben Cheats und Mods in diesem Lauf wirkungslos. Siehe
[Leaderboard und Erfolge](Using-the-mod-de#leaderboard-and-achievements).

### <a name="whats-the-difference-between-cheats-and-mods"></a>Was ist der Unterschied zwischen Cheats und Mods?

**Cheats** helfen dir: die Patronen-Reihenfolge, Leben, Items, die Schrotflinte. **Mods** ändern die Regeln für beide Seiten:
Leben, Patronen und Items pro Ladung, den Item-Pool, ein eigenes Item, das die Patrone im Lauf nach hinten
schickt, und *Dealer weiß alles*, das das Spiel sogar viel schwerer macht. Beide kosten den Lauf seinen
Leaderboard-Eintrag und die Erfolge. Siehe [Cheats und Mods](Cheats-and-mods-de).

### <a name="where-did-cheat-mode-and-duel-mode-go"></a>Wo sind der Cheat-Modus und der Duell-Modus hin?

Seit v1.6.0 ist der *Cheat-Modus* der Cheat **Patronen-Reihenfolge** (Cheat-Seite, Tab WISSEN) und der *Duell-Modus* die
Mod **Dealer weiß alles** (Mod-Seite, Tab REGELN). Deine alten Einstellungen werden übernommen.

### <a name="why-dont-i-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>Warum bekomme ich die Lupe oder das Wegwerfhandy nicht mehr?

Mit dem Cheat *Patronen-Reihenfolge* kennst du schon jede Patrone, also wären diese beiden Items nutzlos: Du ziehst sie
nicht mehr, und deine anderen Items kommen stattdessen öfter. Der Dealer bekommt sie weiterhin. Dasselbe gilt
umgekehrt für den Dealer mit *Dealer weiß alles*. Um sie trotzdem zu behalten, stell sie im Item-Pool auf **An**.
Siehe [Lupe und Wegwerfhandy](Cheats-and-mods-de#magnifying-glass-and-burner-phone).

### <a name="does-it-work-in-multiplayer"></a>Funktioniert sie im Multiplayer?

Nein. Im Multiplayer sind das Menü und alle Gameplay-Funktionen aus, und F1 zeigt
`MOD-MENÜ IST IM MULTIPLAYER AUS`. Die Mod wird keine Multiplayer- oder Online-Cheats bekommen. Nur die Grafikeinstellungen,
die du im Einzelspieler gewählt hast, bleiben aktiv, weil sie nur ändern, wie das Spiel auf deinem
eigenen Bildschirm gezeichnet wird.

### <a name="can-it-make-the-game-look-sharper-in-4k-or-8k"></a>Kann sie das Spiel schärfer aussehen lassen, in 4K oder 8K?

Ja. Die Seite [Grafik](Graphics-de) im Menü stellt die 3D-Auflösung ein (720p bis 4320p (8K) oder deine
native Auflösung) und Supersampling obendrauf. Die Engine selbst geht bis zur doppelten Bildschirmauflösung pro
Seite: 4K auf einem 1080p-Bildschirm, 5K auf einem 1440p-Bildschirm, 8K auf einem 4K-Bildschirm. Dazu gibt es MSAA, FXAA, TAA, Texturfilter
bis anisotrop 16x, schärfere Schatten, Schärfen und einen Schalter für den Retro-Filter des Spiels.
Alles startet beim originalen Look des Spiels. Bilder davon, was es kann, gerendert in 16K:
[Was die Engine kann](Graphics-de#what-the-engine-can-do).

### <a name="what-do-render-limit-2x-and-4x-16x-mean"></a>Was bedeuten Render-Limit 2x und 4x-16x?

Das Render-Limit ist, wie viel größer als dein Bildschirm das 3D-Bild werden darf, pro Seite. **2x** ist das, was die
Engine von sich aus kann, und ist auf jedem PC sicher. **4x, 8x und 16x** sind eine Beta der Mod, die weiter
geht: viel schärfer, aber extrem anspruchsvoll. Es spielt nur eine Rolle, wenn 3D-Auflösung und Supersampling
mehr als das Doppelte deines Bildschirms verlangen. Siehe [Render-Limit: 2x oder 4x-16x?](Graphics-de#render-limit-2x-or-4x-16x).

### <a name="can-it-go-even-higher-like-16k"></a>Geht es noch höher, etwa 16K?

Ja, als Beta: Render-Limit 4x, 8x oder 16x auf der Seite [Grafik](Graphics-de#beta-render-limit) geht über
die 2x der Engine hinaus, bis 15360×8640 (16K). Das ist zum Testen von Top-Grafikkarten gedacht und extrem
anspruchsvoll. Schalte zuerst MSAA und TAA aus: Sie funktionieren dort auch, brauchen aber viel Grafikspeicher, und wenn er
ausgeht, friert das Spiel ein. Endet das Spiel nicht sauber, während die Beta an ist, geht der nächste Start von selbst zurück
auf 2x.

### <a name="why-can-i-pick-shadow-sizes-up-to-262144-when-my-graphics-card-cant-do-them"></a>Warum kann ich Schattengrößen bis 262144 wählen, wenn meine Grafikkarte das nicht kann?

Die Mod prüft bei jedem Start, wie groß eine Textur auf deiner Karte sein darf (16384 oder 32768 bei heutigen Karten). Wählst
du mehr, nutzt sie diese Grenze und zeigt „(MAX)“ neben dem Wert, sodass nichts kaputtgeht. Die größeren
Werte sind für Grafikkarten da, die eines Tages mehr erlauben: Sie funktionieren dann ohne Mod-Update. Siehe
[Schatten-Auflösung im Detail](Graphics-de#shadow-resolution-in-detail), auch dazu, wie viel Grafikspeicher
jede Größe braucht.
### <a name="can-i-make-the-game-brighter"></a>Kann ich das Spiel heller machen?

Ja. **Helligkeit** im Tab BILD der Seite [Grafik](Graphics-de#screen) macht die 3D-Szene heller
(bis 200 %) oder dunkler (bis 50 %). Menüs und Texte bleiben, wie sie sind.

### <a name="can-i-limit-the-frame-rate-or-turn-off-vsync"></a>Kann ich die Bildrate begrenzen oder VSync ausschalten?

Ja, im Tab BILD der Seite [Grafik](Graphics-de#screen): **VSync** (an, aus, adaptiv, schnell) und
ein **FPS-Limit** von 30 bis 240.

### <a name="can-i-move-the-shell-display-or-the-fps-display"></a>Kann ich die Patronenanzeige oder die FPS-Anzeige verschieben?

Ja. Im Tab BILD der Seite [Grafik](Graphics-de#screen) gehen **Patronenanzeige** und **FPS-Anzeige** jeweils
in jede Ecke oder oben oder unten in die Mitte, unabhängig voneinander. Nutzen beide dieselbe Stelle,
sitzt die FPS-Anzeige direkt über der Patronenanzeige. **Große Anzeige** im Hauptmenü verdoppelt die Patronenanzeige weiterhin.

### <a name="why-is-there-no-ambient-occlusion-or-field-of-view-setting"></a>Warum gibt es keine Einstellung für Ambient Occlusion oder das Sichtfeld?

Ambient Occlusion (SSAO, SSIL) und Bildschirmraum-Reflexionen wurden an den Szenen des Spiels getestet und ändern
dort nichts Sichtbares. Das Sichtfeld setzt das Spiel selbst in jedem Frame, also würde eine Mod-Einstellung
sofort überschrieben.

### <a name="does-it-work-on-a-1610-or-ultrawide-screen"></a>Funktioniert sie auf einem 16:10- oder Ultrawide-Bildschirm?

Ja. Das Spiel zeigt immer ein 16:9-Bild mit schwarzen Balken bei anderen Seitenverhältnissen, und die Auflösungswerte
der Mod beziehen sich auf die Höhe dieses Bilds. Siehe [Grafik](Graphics-de#other-aspect-ratios).

### <a name="why-do-the-colors-look-stepped-color-banding"></a>Warum sehen die Farben gestuft aus (Color Banding)?

Das ist der eigene Retro-Filter des Spiels, eine Farbreduktion, die zu seinem Look gehört. Du kannst ihn auf der
Seite [Grafik](Graphics-de#screen) ausschalten (Tab BILD, Retro-Filter: aus). Für noch weichere dunkle Verläufe schalte
direkt darunter auch **Debanding** ein.

### <a name="do-the-graphics-settings-affect-the-leaderboard"></a>Wirken sich die Grafikeinstellungen auf das Leaderboard aus?

Nein, und auch nicht auf die Erfolge. Sie ändern nur, wie das Spiel auf deinem Bildschirm gezeichnet wird.

### <a name="which-game-versions-are-supported"></a>Welche Spielversionen werden unterstützt?

Getestet wurde mit **Buckshot Roulette V2.2.0 (Steam) unter Windows**. Ein Spiel-Update kann sie kaputtmachen. Wenn das
passiert, entferne die Mod (Setup → **Mod entfernen**, oder `uninstall.bat`) oder warte auf ein Mod-Update, und
[melde es bitte](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose).

### <a name="the-game-crashed-or-froze-how-can-i-find-out-why"></a>Das Spiel ist abgestürzt oder eingefroren. Wie finde ich heraus, warum?

Schalte **Debug-Log** im Mod-Menü ein und spiel weiter. Die Mod schreibt alles, was sie tut, FPS, Ruckler
und die Fehlerzeilen des Spiels in `mods\buckshot_modmenu.log` im Spielordner, Zeile für Zeile gespeichert, sodass
bei einem Absturz nichts verloren geht. Sie behält bis zu 128 MB über viele Sitzungen. Siehe
[Das Debug-Log](Troubleshooting-de#the-debug-log).

### <a name="how-do-i-know-the-mod-is-running-and-which-version-i-have"></a>Woran sehe ich, dass die Mod läuft, und welche Version ich habe?

Schau unten links ins Hauptmenü des Spiels. Seit v1.5.0 hängt die Mod ihre Zeile direkt an die
Version des Spiels an: `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`. Die zweite Zahl ist die Mod-Version.
Auch das Setup zeigt beim Start, welche Version installiert ist. Die Zeile ändert nur den Text auf deinem Bildschirm; das Beitreten zu Multiplayer-Lobbys ist davon nicht betroffen.

### <a name="does-it-work-on-linux-steam-deck-or-mac"></a>Funktioniert sie unter Linux, auf dem Steam Deck oder auf dem Mac?

Nicht getestet. Das Setup und `install.bat` brauchen Windows. Wenn du eine manuelle Installation unter Proton ausprobierst, erzähl bitte,
wie es lief, in [Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).

### <a name="how-do-i-change-the-language"></a>Wie ändere ich die Sprache?

Stell sie in den Einstellungen des Spiels um. Die Mod folgt automatisch, auch während das Spiel läuft.
Dieses Wiki gibt es in denselben 16 Sprachen: Nutz die Sprachleiste oben auf der Seite. Siehe
[Übersetzungen](Translations-de).

### <a name="can-i-use-another-key-than-f1"></a>Kann ich eine andere Taste als F1 benutzen?

Noch nicht über das Menü. Wenn du dich traust, das Skript zu bearbeiten, ändere `const MENU_KEY := KEY_F1` weit
oben in `mods\buckshot_modmenu.gd` im Spielordner (zum Beispiel in `KEY_F3`; F2 ist die Taste des eigenen
Items *Patrone nach hinten*). Wenn du die Mod neu installierst, aktualisierst oder reparierst, wird die
Änderung überschrieben.

### <a name="where-are-my-settings-and-how-do-i-reset-them"></a>Wo sind meine Einstellungen, und wie setze ich sie zurück?

In `%APPDATA%\Godot\app_userdata\Buckshot Roulette\buckshot_modmenu.cfg`. Schließ das Spiel und lösch die
Datei, um zu den Standardwerten zurückzukehren (nur die Merkhilfe an, Grafik wie im Original). Nur für die Grafik
klick auf der Grafik-Seite auf **[ ZURÜCKSETZEN ]**; das setzt alle drei Tabs zurück.

### <a name="does-it-work-together-with-other-mods"></a>Funktioniert sie zusammen mit anderen Mods?

Wenn eine andere Mod auch `override.cfg` nutzt, müssen beide in derselben Datei stehen. Das Setup und `install.bat` sichern eine
vorhandene `override.cfg` als `override.cfg.bak`. Füg die `[autoload]`-Zeilen der anderen Mod von Hand wieder hinzu, siehe
[Manuelle Installation](Installation-de#manual-installation).

### <a name="what-does-it-cost"></a>Was kostet sie?

Nichts. Die Mod ist kostenlos und Open Source unter der
[MIT-Lizenz](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/LICENSE).

---

Deine Frage ist nicht dabei? [Frag in Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
