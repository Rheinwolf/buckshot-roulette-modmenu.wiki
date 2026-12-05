<!-- translation: Using-the-mod f74393963df0efd9 -->
<!-- languages -->
[English](Using-the-mod) · [Eesti](Using-the-mod-et) · [Русский](Using-the-mod-ru) · [Español (Latinoamérica)](Using-the-mod-es-419) · [Español (España)](Using-the-mod-es) · [Français](Using-the-mod-fr) · [Italiano](Using-the-mod-it) · [日本語](Using-the-mod-ja) · [한국어](Using-the-mod-ko) · [Polski](Using-the-mod-pl) · [Português](Using-the-mod-pt) · **Deutsch** · [Türkçe](Using-the-mod-tr) · [Українська](Using-the-mod-uk) · [简体中文](Using-the-mod-zh-Hans) · [繁體中文](Using-the-mod-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Diese Seite wurde mit KI-Hilfe aus dem Englischen übersetzt. Maßgeblich ist die [englische Fassung](Using-the-mod); weicht die Übersetzung ab, gilt das Englische. Verbesserungen sind sehr willkommen: [so hilfst du mit](Translations-de#help-with-the-translations).

## <a name="opening-the-menu"></a>Das Menü öffnen

Im Hauptmenü des Spiels zeigt die Zeile unten links, dass die Mod geladen ist und welche Version du
hast, direkt nach der Version des Spiels: `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`.

Drück **F1**, um das Menü zu öffnen und zu schließen. Beim ersten Mal pro Spielsitzung läuft ein kurzes Intro: Ein Klick
zeigt den ganzen Text, der nächste Klick öffnet das Menü.

**Esc** geht zurück: von einer Seite zur Hauptseite und von der Hauptseite aus dem Menü. Die Rücktaste und die
Tasten Start und B eines Controllers machen dasselbe, wie im Menü des Spiels selbst. Solange das Menü offen
ist, kann dich gehaltenes Esc nicht aus Versehen aus dem Spiel werfen.

Solange das Menü offen ist, bekommt das Spiel keine Eingaben. Klick auf eine Option, um sie ein- oder auszuschalten.

**F2** nutzt das eigene Item [*Patrone nach hinten*](Cheats-and-mods-de#custom-item-shell-to-the-back), wenn du
dran bist und es an ist. Sonst bleibt F2 beim Spiel.

![Mod-Menü](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/menu.png)

## <a name="options"></a>Optionen

| Option | Standard | Was sie macht | Leaderboard und Erfolge |
|---|---|---|---|
| **Merkhilfe** | **an** | Zeigt, wie viele scharfe und leere Patronen noch übrig sind, dazu eine Reihe mit einer Patrone pro Schuss. Patronen, die du mit dem Wegwerfhandy oder der Lupe gesehen hast, sind eingefärbt. | bleiben offen |
| **Große Anzeige** | aus | Verdoppelt die Größe der Patronenanzeige. | keine Auswirkung |
| **Debug-Log** | aus | Schreibt, was die Mod tut, FPS, Ruckler und Fehler in `mods\buckshot_modmenu.log` im Spielordner, Zeile für Zeile, sobald es passiert (höchstens 128 MB). Siehe [Fehlerbehebung](Troubleshooting-de#the-debug-log). | keine Auswirkung |
| **Cheats** | aus | Öffnet die Cheat-Seite mit vier Tabs: die Patronen-Reihenfolge, unverwundbar, Leben auffüllen, den Dealer auf 1 Leben, das gezogene Item wählen, deine Items pro Ladung, die Patrone im Lauf umdrehen, doppelter Schaden und endlose Handschellen. Siehe [Cheats und Mods](Cheats-and-mods-de). | gesperrt |
| **Mods** | Original | Öffnet die Mod-Seite mit drei Tabs: *Dealer weiß alles* (ein Hardcore-Spiel), Leben, Patronen und Items pro Ladung, der Item-Pool und das eigene Item *Patrone nach hinten*. Siehe [Cheats und Mods](Cheats-and-mods-de#mods). | gesperrt |
| **Grafik** | Original | Öffnet die Grafik-Seite mit drei Tabs: 3D-Auflösung bis 8K, Supersampling, ein Beta-Render-Limit bis 16x, MSAA, FXAA, TAA, Texturfilter, Schattenqualität, Bloom, der Retro-Filter, Helligkeit, Schärfen, Debanding, VSync, ein FPS-Limit, und wo die FPS-Anzeige und die Patronenanzeige sitzen. Siehe [Grafik](Graphics-de). | keine Auswirkung |

Deine Einstellungen werden gespeichert und sind beim nächsten Spielstart noch genauso.

**Cheats**, **Mods** und **Grafik** öffnen jeweils eine Seite mit Tabs. Klick auf einen Tab, um zu ihm zu wechseln; ein Stern (\*)
neben einem Tab-Namen heißt, dass dort eine Einstellung geändert wurde. Ein Klick stellt eine Einstellung auf den nächsten Wert, ein
Rechtsklick auf den vorherigen. **[ ZURÜCKSETZEN ]** setzt die ganze Seite aufs Original zurück, **[ ZURÜCK ]**
führt zur Hauptseite. Alle Einzelheiten stehen auf den Seiten [Cheats und Mods](Cheats-and-mods-de) und
[Grafik](Graphics-de).

## <a name="the-shell-display"></a>Die Patronenanzeige

Während eines Einzelspieler-Matches zeigt die Patronenanzeige die Informationen der Mod. Sie sitzt oben links;
du kannst sie mit **Patronenanzeige** im Tab BILD der Seite [Grafik](Graphics-de#screen) in eine andere Ecke oder oben oder unten in die Mitte setzen.

![Patronenanzeige](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/hud.png)

- **`2 SCHARF 3 LEER`**: die Patronen, die noch übrig sind (Merkhilfe). Die Zahlen bleiben das ganze Match auf dem Bildschirm,
  zwischen zwei Ladungen zeigen sie `0 SCHARF 0 LEER`.
- **Die Patronenreihe**: eine Patrone pro Schuss, die erste liegt im Lauf (gelbe Markierung).
  - **Grauer Umriss**: eine Patrone, die du nicht gesehen hast.
  - **Rot / Blau**: scharf / leer. Ohne *Patronen-Reihenfolge* sind nur die Patronen eingefärbt, die **du** mit dem Wegwerfhandy oder
    der Lupe gesehen hast. Sie rücken mit, wenn Patronen abgefeuert oder ausgeworfen werden, und ein Inverter dreht
    sie um. Patronen, die sich der Dealer ansieht, bleiben grau. Nach der nächsten Ladung ist wieder alles grau.
  - Mit dem Cheat **Patronen-Reihenfolge** ist jede Patrone eingefärbt: die genaue Reihenfolge.
- Wenn die Farbenblind-Option des Spiels an ist, nutzen die Patronen ihre Farbenblind-Farben (weiß = scharf, dunkelgrau
  = leer).
- **`HARDCORE`**: Die Mod *Dealer weiß alles* ist an: Der Dealer kennt jede Patrone.
- **`DUELL`**: *Dealer weiß alles* und *Patronen-Reihenfolge* sind beide an: ein Duell auf Augenhöhe.
- **`CHEATS`** / **`MODS`**: Andere Cheats oder Mods sind an.
- **`F2 = PATRONE NACH HINTEN (NOCH 2)`**: Das eigene Item
  [*Patrone nach hinten*](Cheats-and-mods-de#custom-item-shell-to-the-back) ist an, mit so vielen Einsätzen in
  der aktuellen Ladung.
- **`IM LAUF: UMGEDREHT, UNBEKANNT`**: Ein Inverter hat die Patrone im Lauf umgedreht. Die Merkhilfe verrät nicht,
  was daraus geworden ist, und behält die Zahlen von vorher.
- **`CHEATS AUS: LEADERBOARD-SCHUTZ FEHLT`**: Cheats oder Mods sind an, aber die Mod kann den
  Upload oder die Erfolge gerade nicht sicher sperren, deshalb bleiben sie wirkungslos (siehe unten).
- **`LEADERBOARD: JA / NEIN`**: ob dieser Lauf noch ins Leaderboard hochgeladen werden könnte. Diese Zeile wird
  während eines Matches immer angezeigt.

## <a name="leaderboard-and-achievements"></a>Leaderboard und Erfolge

- Das Spiel lädt Punkte nur in **Double or Nothing** hoch, am Ende eines Laufs.
- Die **Merkhilfe** zeigt nur, was du dir auch selbst merken könntest (die Zahlen, die das Spiel ansagt,
  minus die Patronen, die du abgefeuert oder ausgeworfen gesehen hast, plus die Patronen, die dir das Wegwerfhandy oder die Lupe gezeigt haben).
  Das Leaderboard bleibt mit ihr offen.
- Sobald während eines Laufs **ein Cheat oder eine Mod** an war, auch nur kurz, oder ein Cheat-Knopf benutzt wurde, ist dieser Lauf
  markiert: Die Mod sperrt seinen Upload und verhindert, dass die **Steam-Erfolge** des Spiels freigeschaltet werden, bis
  der Lauf vorbei ist. Wieder ausschalten entfernt die Markierung nicht. Der nächste Lauf beginnt sauber.
- *Dealer weiß alles* macht das Spiel schwerer, ändert aber die Regeln, deshalb zählt es wie die anderen als Mod.
- Um mitten in einem sauberen Lauf den ersten Cheat oder die erste Mod einzuschalten, musst du **innerhalb von 4 Sekunden ein zweites Mal
  klicken**, damit du nicht aus Versehen einen Lauf verlierst.
- Wenn die Mod den Upload oder die Erfolge nicht sicher sperren kann (zum Beispiel nach einem Spiel-Update), bleiben Cheats
  und Mods in diesem Lauf wirkungslos. Das Menü zeigt dann
  `DIESER LAUF: CHEATS WIRKUNGSLOS (LEADERBOARD-SCHUTZ FEHLT)`.
- Im **Multiplayer** sind das Menü und alle Gameplay-Funktionen aus. Nur die Grafikeinstellungen, die du gewählt hast, bleiben
  aktiv, weil sie nur ändern, wie das Spiel auf deinem eigenen Bildschirm gezeichnet wird.
- Die Grafikeinstellungen wirken sich nie auf das Leaderboard oder die Erfolge aus.

Unten im Menü steht immer, woran du bist, zum Beispiel `DIESER LAUF: LEADERBOARD MÖGLICH` oder
`DIESER LAUF: KEIN LEADERBOARD - EIN CHEAT WAR AN`. Außerhalb eines Matches zeigt es, was im
**nächsten** Lauf passiert.

## <a name="language"></a>Sprache

Die Mod folgt automatisch der Spracheinstellung des Spiels. Siehe [Übersetzungen](Translations-de).
