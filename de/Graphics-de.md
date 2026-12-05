<!-- translation: Graphics 4d5b37f3c7899d2f -->
<!-- languages -->
[English](Graphics) · [Eesti](Graphics-et) · [Русский](Graphics-ru) · [Español (Latinoamérica)](Graphics-es-419) · [Español (España)](Graphics-es) · [Français](Graphics-fr) · [Italiano](Graphics-it) · [日本語](Graphics-ja) · [한국어](Graphics-ko) · [Polski](Graphics-pl) · [Português](Graphics-pt) · **Deutsch** · [Türkçe](Graphics-tr) · [Українська](Graphics-uk) · [简体中文](Graphics-zh-Hans) · [繁體中文](Graphics-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Diese Seite wurde mit KI-Hilfe aus dem Englischen übersetzt. Maßgeblich ist die [englische Fassung](Graphics); weicht die Übersetzung ab, gilt das Englische. Verbesserungen sind sehr willkommen: [so hilfst du mit](Translations-de#help-with-the-translations).

Die Zeile **Grafik** im Mod-Menü (F1) öffnet eine eigene Seite. Sie kann das Spiel viel schärfer machen,
bis zu einem 8K-Bild und mehr, oder seinen originalen Look behalten. Verfügbar seit Mod-Version **v1.1.0**,
1440p, 2160p und die eigene Supersampling-Einstellung seit **v1.2.0**, 2880p (5K), 3240p (6K), 4320p (8K)
und das Render-Limit seit **v1.3.0**, die drei Tabs mit Schatten, Bloom, Helligkeit, Schärfen,
Debanding, VSync und dem FPS-Limit seit **v1.4.0**, Schatten-Auflösung von 32 bis 262144, verschiebbare FPS- und Patronenanzeige und das Debug-Log seit **v1.5.0**.
Seit **v1.6.0** haben Cheats und Mods eigene Seiten ([Cheats und Mods](Cheats-and-mods-de)); die Grafik-Seite
ist unverändert.

![Grafik-Seite, Tab QUALITÄT](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics.png)

<details>
<summary>Die Tabs DETAILS und BILD</summary>

![Grafik-Seite, Tab DETAILS](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-details.png)

![Grafik-Seite, Tab BILD](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-screen.png)
</details>

*Beispielwerte. Die Bilder zeigen das Menü auf Englisch; in deinem Spiel steht es in deiner Sprache.*

## <a name="what-the-engine-can-do"></a>Was die Engine kann

Die eigene Engine des Spiels mit diesen Einstellungen voll aufgedreht, gerendert in **15360×8640 (16K)**. Keine
einzige neue Textur und kein neues Modell: nur das, was das installierte Spiel mitbringt.

[![Der Tisch des Dealers, gerendert in 15360x8640 und verkleinert auf 3840x2160](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)

![Links: das eigene 960x540-Bild des Spiels. Rechts: dieselbe Ansicht, gerendert in 15360x8640](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare.jpg)

![Das Gesicht des Dealers: 192x108 Pixel im Original, 3072x1728 Pixel mit der Mod](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-zoom.jpg)

<details>
<summary>Mehr Renderbilder</summary>

![Der Blick des Spielers auf den Tisch](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-player-view.jpg)

![Der Blick des Spielers: Original und Mod nebeneinander](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare-player-view.jpg)

![Der Dealer aus der Nähe](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-dealer.jpg)

![Die Toilette](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-restroom.jpg)

![Der Defibrillator und die Boombox](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-defibrillator.jpg)

![Der Club](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-club.jpg)

![Ein Gast des Clubs](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-smoker.jpg)
</details>

So sind sie entstanden:

- Jedes Bild ist **ein Frame in 15360×8640**, gerendert auf einer GeForce RTX 3050 (6 GB, Low Profile) mit etwa
  1 Frame pro Sekunde, dann auf 4K oder 1080p verkleinert, sodass jedes Pixel, das du siehst, der Durchschnitt aus 16 oder 64
  gerenderten ist.
- Einstellungen: Texturfilter anisotrop 16x, Schatten-Auflösung 16384, Schattenfilter Ultra, FXAA, Debanding,
  Retro-Filter aus, Bloom aus (Bloom hätte in dieser Größe nicht mehr in 6 GB gepasst). MSAA und TAA waren aus, wie es
  die [Beta](#beta-render-limit) verlangt.
- Grafikspeicher: bis zu etwa 4,6 GB für das Rendern, zusätzlich zu dem, was Windows und andere Programme schon
  belegten: 5,6 der 6 GB der Karte in der Spitze.
- Die Kamera steht an den Kamerapositionen des Spiels. Für diese Bilder lief die Szene ohne die Skripte des Spiels,
  deshalb liegt nichts auf dem Tisch und die Klick-Markierungen `[ ]` sind immer zu sehen.
- Die „Original“-Seite ist das eigene 960×540-Bild des Spiels mit seinem Retro-Filter, ohne Glättung vergrößert.
- Im Spiel entspricht dieselbe Größe der 3D-Auflösung **4320p** mit Supersampling **200 %** und Render-Limit
  **8x** auf einem 1080p- oder 1440p-Bildschirm (4x auf einem 4K-Bildschirm). Rechne mit etwa 1 FPS auf so einer Karte.

## <a name="how-to-use-it"></a>So benutzt du sie

- Die Seite hat drei Tabs: **QUALITÄT**, **DETAILS** und **BILD**. Klick auf einen Tab, um zu ihm zu wechseln. Ein Stern
  (\*) neben einem Tab-Namen heißt, dass mindestens eine Einstellung auf diesem Tab vom Original abweicht.
- **Klick** auf eine Einstellung stellt den nächsten Wert ein, **Rechtsklick** geht zum vorherigen zurück. Die
  Werte laufen im Kreis, sodass die linke Maustaste allein jeden Wert erreicht.
- Jede Änderung wirkt sofort, ohne Neustart.
- **[ ZURÜCKSETZEN ]** stellt alles auf allen drei Tabs auf den originalen Look des Spiels zurück. **[ ZURÜCK ]** führt
  zur Hauptseite.
- Unten auf der Seite stehen immer die aktuelle Bildrate und die 3D-Auflösung.
- Die Einstellungen werden gespeichert und beim nächsten Start wieder angewendet.

## <a name="settings"></a>Einstellungen

**Fett** = der originale Look des Spiels und der Standard.

### <a name="quality"></a>QUALITÄT

| Einstellung | Werte | Was sie macht |
|---|---|---|
| **3D-Auflösung** | **Original**, 720p, 1080p, 1440p, 2160p (4K), 2880p (5K), 3240p (6K), 4320p (8K), Nativ | Die Auflösung, in der die 3D-Szene gerendert wird. *Original* sind die 960×540 des Spiels. *Nativ* ist dein Bildschirm. Werte über deinem Bildschirm funktionieren auch: Die Szene wird größer gerendert und verkleinert. Sobald hier nicht *Original* steht, werden auch Texte und Menüs scharf in Fensterauflösung gezeichnet. |
| **Supersampling** | **Aus**, 125 %, 150 %, 200 % | Vervielfacht die gewählte 3D-Auflösung, rendert das und verkleinert es, für die saubersten Kanten. Sehr anspruchsvoll. Geht auch mit *Original*: 200 % rendert 1920×1080 und behält den Pixel-Look. |
| **Render-Limit** | **2x**, 4x (Beta), 8x (Beta), 16x (Beta) | Wie weit die 3D-Auflösung über deinen Bildschirm hinausgehen darf, pro Seite. 2x ist die eigene Grenze der Engine. 4x, 8x und 16x sind eine Beta, die darüber hinausgeht, siehe [Render-Limit: 2x oder 4x-16x?](#render-limit-2x-or-4x-16x). **Schalte zuerst MSAA und TAA aus**, sonst kann das Spiel einfrieren. Wirkt nur, wenn die 3D-Auflösung nicht *Original* ist. |
| **Hochskalieren** | **Bilinear**, FSR 1.0 | Wie das 3D-Bild hochskaliert wird, wenn es kleiner als das Fenster ist (zum Beispiel 720p auf einem 1440p-Monitor). FSR 1.0 ist schärfer. Keine Wirkung bei nativer Auflösung oder darüber. |
| **MSAA** | **Aus**, 2x, 4x, 8x | Glättet die Kanten von 3D-Objekten. Kostet viel Leistung und Grafikspeicher. |
| **FXAA** | **Aus**, An | Glättet Kanten als Nachbearbeitung. Kostet kaum etwas, das Bild wird etwas weicher. |
| **TAA** | **Aus**, An | Glättet Kanten und Flimmern über mehrere Frames. Kann in Bewegung schmieren. |

### DETAILS

| Einstellung | Werte | Was sie macht |
|---|---|---|
| **Texturfilter** | **Original**, Bilinear, Trilinear, Anisotrop 2x, 4x, 8x, 16x | *Original* behält die Mischung des Spiels aus pixelscharfen und weichen Texturen. Die anderen Werte legen einen Filter auf alle 3D-Texturen. Anisotrope Filterung hält Texturen auch unter flachen Winkeln scharf, zum Beispiel den Tisch. |
| **Schatten-Auflösung** | 32, 64, 128, 256, 512, 1024, 2048, **4096**, 8192, 16384, 32768, 65536, 131072, 262144 px | Die Größe der Shadow Map der Lichter. Höhere Werte geben schärfere Schattenkanten, brauchen aber mehr Grafikspeicher und kosten Bildrate. Bei 2048 werden die Kanten sichtbar zackig, darunter verblassen die meisten Schatten. Die Mod prüft die größte Textur, die deine Grafikkarte erlaubt (16384 oder 32768 bei heutigen Karten): Darüber nutzt sie diese Grenze und schreibt „(MAX)“ hinter den Wert. Siehe [Schatten-Auflösung im Detail](#shadow-resolution-in-detail). |
| **Schattenfilter** | Hart, Sehr niedrig, **Niedrig**, Mittel, Hoch, Ultra | Wie weich die Schattenkanten sind. *Hart* hat gar keine Weichzeichnung. Hoch und Ultra kosten viel Bildrate. |
| **Bloom** | **Aus**, Niedrig, Hoch | Ein weiches Leuchten um helle Lichter und Flächen. Nicht Teil des originalen Looks. |

### <a name="screen"></a>BILD

| Einstellung | Werte | Was sie macht |
|---|---|---|
| **Helligkeit** | 50 %, 70 %, 85 %, **100 %**, 115 %, 130 %, 150 %, 175 %, 200 % | Macht die 3D-Szene heller oder dunkler. Menüs, Texte und die Anzeige der Mod bleiben, wie sie sind. Die eigenen Überblendungen des Spiels wirken weiterhin obendrauf. |
| **Schärfen** | **Aus**, 25 %, 50 %, 75 %, 100 % | Ein Schärfefilter auf dem 3D-Bild, für knackigere Kanten und Texturen, auch nach FXAA oder TAA. Menüs und Texte werden nicht geschärft. Kostet fast keine Bildrate. |
| **Retro-Filter** | **An**, Aus | Die eigene Farbreduktion des Spiels. Sie ist standardmäßig an, wie im Original. Schalte sie für weiche Farbverläufe aus. Sie steht direkt über Debanding, das am besten wirkt, wenn sie aus ist. |
| **Debanding** | **Aus**, An | Glättet sichtbare Farbstufen in dunklen Verläufen. Am besten zusammen mit Retro-Filter aus, weil der Retro-Filter absichtlich eigene Farbstufen hinzufügt. |
| **VSync** | **An**, Aus, Adaptiv, Schnell | *An* synchronisiert mit deinem Monitor, kein Tearing. *Aus* erlaubt mehr FPS, aber das Bild kann reißen. *Adaptiv* reißt nur, wenn die Bildrate unter die des Monitors fällt. *Schnell* (Mailbox) hat kein Tearing und weniger Eingabeverzögerung; nicht jeder Grafiktreiber unterstützt es. |
| **FPS-Limit** | **Aus**, 30, 60, 90, 120, 144, 165, 240 | Begrenzt die Bildrate. Weniger Hitze und Lüfterlärm, besonders mit VSync aus. |
| **FPS-Anzeige** | **Aus**, Oben rechts, Unten rechts, Unten Mitte, Unten links, Oben links, Oben Mitte | Zeigt die Bildrate und die aktuelle 3D-Auflösung an der gewählten Stelle, auch während du spielst, zum Beispiel `60 FPS - 1920X1080`. |
| **Patronenanzeige** | **Oben links**, Oben Mitte, Oben rechts, Unten rechts, Unten Mitte, Unten links | Wo die [Patronenanzeige](Using-the-mod-de#the-shell-display) (Zahlen, Patronenreihe und Leaderboard-Zeile) während eines Matches sitzt. Rechts oder in der Mitte richtet sich ihr Text nach dieser Seite aus. Nutzt die FPS-Anzeige dieselbe Stelle, sitzt sie direkt über der Patronenanzeige, statt sie zu verdecken. |

## <a name="shadow-resolution-in-detail"></a>Schatten-Auflösung im Detail

Jede Lampe im Spiel zeichnet ihren Schatten in eine gemeinsame Textur, die **Shadow Map** (Godot nennt sie den
Shadow Atlas). Der Wert, den du wählst, ist ihre Seitenlänge in Pixeln. Das Spiel teilt diese Map in vier
Viertel und die Viertel in Plätze: Ein großes, nahes Licht bekommt einen großen Platz, kleine und entfernte Lichter
teilen sich ein Viertel in bis zu 8 × 8 Plätzen. Beim originalen Wert 4096 ist so ein kleiner Platz 64 × 64 Pixel groß; bei
16384 sind es 256 × 256.

Was du siehst (getestet am Tisch des Spiels, Schattenfilter *Hart*):

| Wert | Was passiert |
|---|---|
| 32 - 1024 | Die meisten Schatten verblassen. Bei 64 und 128 zeigen sich Ringmuster („Shadow Acne“) auf dem Tisch. |
| 2048 | Die Schatten sind wieder da, mit deutlich zackigen, klotzigen Kanten. |
| **4096** | Das Original. |
| 8192, 16384 | Schärfere, sauberere Schattenkanten. |
| 32768 und mehr | Nur auf einer Grafikkarte schärfer, die eine so große Textur erlaubt (siehe unten). Sonst sieht es genauso aus wie die Grenze der Karte. |

Werte unter 32 gibt es nicht: Ein Platz bekäme weniger als 2 Pixel, die Engine scheitert dann in jedem
Frame und das Bild wird schwarz.

### <a name="the-automatic-check-max"></a>Die automatische Prüfung: „(MAX)“

Eine Grafikkarte kann Texturen nur bis zu einer bestimmten Größe pro Seite anlegen. Bei jedem Start fragt die Mod die
Karte nach dieser Grenze:

| Grafikkarten (Stand 2026) | Größte Textur |
|---|---|
| Intel (integriert und Arc), AMD Radeon | 16384 |
| NVIDIA GeForce, bis zur RTX 5090 | 32768 |

Keine Grafikkarte für PCs erlaubt heute mehr als 32768 (Quelle:
[Vulkan Hardware Database](https://vulkan.gpuinfo.org/displaydevicelimit.php?name=maxImageDimension2D&platform=windows)).
Wählst du mehr, als deine Karte erlaubt, nutzt die Mod die Grenze der Karte und schreibt **(MAX)** hinter den Wert,
zum Beispiel `65536 PX (MAX)`. Nichts geht kaputt. Und falls eines Tages eine Karte erscheint, die größere Texturen erlaubt,
funktionieren die größeren Werte darauf einfach, ohne Mod-Update.

### <a name="graphics-memory"></a>Grafikspeicher

Die Shadow Map braucht 2 Bytes pro Pixel. Die Mod gibt der Map der sonnenartigen (gerichteten) Lichter dieselbe
Größe; wenn eine Szene sie nutzt, verdoppelt sich der Speicher:

| Wert | Eine Shadow Map | Beide Maps |
|---|---|---|
| 4096 | 32 MB | 64 MB |
| 8192 | 128 MB | 256 MB |
| 16384 | 512 MB | 1 GB |
| 32768 | 2 GB | 4 GB |
| 65536 | 8 GB | 16 GB |
| 131072 | 32 GB | 64 GB |
| 262144 | 128 GB | 256 GB |

131072 bräuchte also schon eine Server-Grafikkarte mit viel Speicher, und 262144 mehr Speicher, als irgendeine
Grafikkarte heute hat. Wenn eine Karte eine Größe erlaubt, ihr aber der Speicher ausgeht, können die Schatten kaputtgehen oder das
Spiel kann hängen, wie beim [Beta-Render-Limit](#beta-render-limit). Stell den Wert dann wieder niedriger.

## <a name="what-the-3d-resolution-means-on-your-monitor"></a>Was die 3D-Auflösung auf deinem Monitor bedeutet

| Monitor | 2160p | 4320p | Höchstes mit Render-Limit 2x | Höchstes in der Beta |
|---|---|---|---|---|
| 1920×1080 | 3840×2160 (4K) | 3840×2160 (MAX) mit 2x, 7680×4320 mit 4x | 3840×2160 (4K) | 15360×8640 (16K) mit 8x |
| 2560×1440 | 3840×2160 (4K) | 5120×2880 (MAX) mit 2x, 7680×4320 mit 4x | 5120×2880 (5K) | 15360×8640 (16K) mit 8x |
| 3840×2160 | 3840×2160 (= Nativ) | 7680×4320 (8K) | 7680×4320 (8K) | 15360×8640 (16K) mit 4x |

Das Spiel läuft auf Godot 4.1, das die 3D-Szene höchstens in **doppelter Bildschirmauflösung pro
Seite** rendert (viermal so viele Pixel). Mit Render-Limit 2x ist das das Maximum, erreicht zum Beispiel mit
*Nativ* und Supersampling 200 %. Verlangen Auflösung und Supersampling zusammen mehr, als das Render-Limit
erlaubt, rendert die Mod so viel, wie es erlaubt, und die FPS-Anzeige ergänzt **(MAX)**, zum Beispiel bei
2160p mit Supersampling 150 % auf einem 1440p-Bildschirm. Die Spalte *Höchstes in der Beta* ist 4320p mit
Supersampling 200 % und dem Render-Limit, das dafür nötig ist. Godot 4.1 hat kein SMAA; für noch glattere Kanten nimm
MSAA, FXAA oder TAA dazu.

## <a name="render-limit-2x-or-4x-16x"></a>Render-Limit: 2x oder 4x-16x?

Das Render-Limit entscheidet, wie viel größer als dein Bildschirm das 3D-Bild werden darf, **pro Seite**. Es spielt nur eine Rolle,
wenn 3D-Auflösung und Supersampling zusammen mehr als das Doppelte deines Bildschirms verlangen. Die Seite zeigt
dieselbe Erklärung unter der Einstellung.

- **2x** (Standard) ist das, was die Engine des Spiels von sich aus kann: bis zur doppelten Breite und doppelten Höhe
  deines Bildschirms, also viermal so viele Pixel. Sicher und stabil auf jedem PC.
- **4x, 8x und 16x** sind eine **Beta** der Mod: bis zum 4-, 8- oder 16-fachen pro Seite. Die Mod rendert die Szene
  in ein verstecktes, viel größeres Bild und verkleinert es ins Fenster. Kanten und feine Details werden noch
  sauberer, aber es ist **extrem anspruchsvoll** und für starke Grafikkarten gedacht. Schalte zuerst MSAA und TAA
  aus.

Beispiel auf einem **1080p-Bildschirm** (1920×1080):

| Render-Limit | Größtes 3D-Bild | Nötig für |
|---|---|---|
| **2x** | 3840×2160 (4K) | bis 2160p, oder 1080p mit 200 % Supersampling |
| 4x (Beta) | 7680×4320 (8K) | 4320p, oder 2160p mit 200 % Supersampling |
| 8x (Beta) | 15360×8640 (16K) | 4320p mit 200 % Supersampling, das Höchste, was die Mod anbietet |
| 16x (Beta) | hier wie 8x | nur auf Bildschirmen kleiner als 1080p, zum Beispiel 1366×768 |

Das Render-Limit ist also eine Sicherheitsgrenze: Lass es auf 2x, wenn du nicht wirklich höher willst.

## Beta-Render-Limit

Render-Limit **4x**, **8x** und **16x** gehen über die 2x der Engine hinaus. Das Fenster zeichnet dann selbst kein 3D mehr.
Ein verstecktes Bild, 2-, 4- oder 8-mal so groß wie dein Bildschirmbild, rendert die Szene wieder mit bis zu 2x, und
ein Filter mittelt es zurück ins Fenster. Die eigenen Bildeffekte des Spiels, wie der Retro-Filter,
liegen weiterhin obendrauf. Klicks funktionieren wie gewohnt. Schatten, Helligkeit, Bloom, Schärfen und Debanding wirken auch in der
Beta.

- **Es ist eine Beta und extrem anspruchsvoll.** Gedacht, um zu testen, was eine starke Grafikkarte kann. Eine
  integrierte Intel-GPU schaffte etwa 1 FPS bei 10240×5760, eine GeForce RTX 3050 (6 GB) etwa 1 FPS bei
  15360×8640 (siehe [Was die Engine kann](#what-the-engine-can-do)).
- **Das höchste Bild ist 15360×8640 (16K):** 4320p mit 200 % Supersampling. Welches Render-Limit dafür nötig ist,
  hängt von deinem Bildschirm ab: 4x auf einem 4K-Bildschirm, 8x bei 1080p und 1440p, 16x auf kleineren Bildschirmen wie
  1366×768. Ist das Render-Limit niedriger, rendert die Mod so viel, wie es erlaubt, und die FPS-Anzeige ergänzt
  **(MAX)**. Godot 4.1 begrenzt außerdem jedes 3D-Bild auf 16384 Pixel pro Seite, auf jeder Grafikkarte.
- **Schalte MSAA und TAA aus, bevor du über 2x gehst.** Die Seite selbst erinnert dich daran. Sie funktionieren auch in der Beta,
  vervielfachen aber den Grafikspeicher. Gemessen auf einer integrierten Intel-GPU:

  | Pro Pixel des 3D-Bilds | Grafikspeicher |
  |---|---|
  | Ohne MSAA und TAA | etwa 26 Bytes |
  | 8x MSAA | etwa 102 Bytes mehr |
  | TAA | etwa 53 Bytes mehr |

  Bei 15360×8640 sind das etwa 3,5 GB ohne MSAA und etwa 17 GB mit 8x MSAA. Andere Karten weichen ab: Eine
  GeForce RTX 3050 brauchte bis zu etwa 4,6 GB bei 15360×8640 mit FXAA und Schatten-Auflösung 16384, ohne MSAA,
  TAA und Bloom.
- **Wenn der Grafikspeicher ausgeht, friert das Spiel ein.** Godot kann das nicht abfangen. Drück Strg+Alt+Entf,
  öffne den Task-Manager und beende das Spiel dort.
- **Absturzschutz:** Endet das Spiel nicht sauber, während die Beta an ist, geht der nächste Start zurück auf
  Render-Limit 2x und zeigt `RENDER-LIMIT ZURÜCK AUF 2X: DAS LETZTE SPIEL ENDETE NICHT SAUBER`. Alle anderen
  Einstellungen bleiben, wie sie waren.

## <a name="other-aspect-ratios"></a>Andere Seitenverhältnisse

Auf 16:10-, 21:9- oder anderen Bildschirmen zeigt das Spiel immer ein 16:9-Bild und füllt den Rest des Bildschirms mit schwarzen Balken. Die Auflösungswerte
beziehen sich auf die Höhe dieses 16:9-Bilds. Auf einem 1920×1200-Bildschirm zum Beispiel ist das Bild
1920×1080, also funktioniert alles wie auf einem 1080p-Bildschirm.

## <a name="suggestions"></a>Vorschläge

| Du willst | Probier |
|---|---|
| Den originalen Look | **[ ZURÜCKSETZEN ]** |
| Den originalen Pixel-Look, aber mit sauberen Kanten | Original, Supersampling 200 % |
| Schärfer, aber nah am Original | Nativ, Retro-Filter an, Texturfilter Original |
| Sehr scharf auf einer starken Grafikkarte | Nativ, Supersampling 200 %, MSAA 4x, anisotrop 16x, Schärfen 25 % |
| So scharf, wie das Spiel kann (Beta, nur Top-Grafikkarten) | 4320p, Supersampling 200 %, Render-Limit 8x (4x auf einem 4K-Bildschirm), MSAA aus, TAA aus, FXAA an |
| Schärfer auf schwacher oder integrierter Grafik | 720p oder 1080p, FSR 1.0, FXAA an, Schärfen 50 % |
| Knackigere Schatten | Schatten-Auflösung 8192, Schattenfilter mittel oder hoch |
| Klotzige Retro-Schatten | Schatten-Auflösung 2048, Schattenfilter hart |
| Etwas mehr FPS auf einem schwachen PC | Schatten-Auflösung 2048 (darunter verschwinden die meisten Schatten) |
| Die Anzeigen aus dem Weg | Patronenanzeige und FPS-Anzeige unten, zum Beispiel unten links und unten rechts |
| Weiche Farben ohne Retro-Look | Retro-Filter aus, Debanding an |
| Die dunklen Räume besser sehen | Helligkeit 130 % oder 150 % |
| Einen leiseren, kühleren PC | FPS-Limit 60 (oder die Bildrate deines Monitors) |

## <a name="performance"></a>Leistung

Höhere Einstellungen kosten Leistung, und das Spiel selbst ist in manchen Räumen schon anspruchsvoll. Auf schwacher oder
integrierter Grafik kann *Nativ* oder mehr die Bildrate halbieren. Schalte die **FPS-Anzeige** ein, um zu sehen,
was eine Einstellung auf deinem PC kostet. Wenn das Spiel ruckelt, stell zuerst das Render-Limit zurück auf 2x, schalte dann
Supersampling aus, senke dann die 3D-Auflösung, dann MSAA, dann die Schatten-Auflösung und den Schattenfilter.
Helligkeit, Schärfen, Debanding, VSync und das FPS-Limit kosten fast nichts.

## <a name="good-to-know"></a>Gut zu wissen

- Die Grafikeinstellungen ändern nur, wie das Spiel auf deinem eigenen Bildschirm gezeichnet wird. Sie **wirken sich nie auf das
  Leaderboard oder die Steam-Erfolge aus**.
- Sie bleiben auch im **Multiplayer** aktiv, wo das Menü selbst aus ist. Um sie zu ändern, geh zurück in den
  Einzelspieler.
- Die Mod nutzt Godots eigene Render-Einstellungen (Render-Skalierung, Kantenglättung, Texturfilter, Größe und Filter der
  Shadow Map, Belichtung und Glow der Szene, Debanding, VSync, Bildratenbegrenzung) und zeigt oder versteckt den
  eigenen Farbreduktionsfilter des Spiels. Schärfen ist ein kleiner Bildschirm-Shader der Mod, der nur über dem 3D-Bild
  liegt. Für das Beta-Render-Limit fügt sie ein eigenes verstecktes Bild hinzu. Sie ändert weder die
  Einstellungsdatei des Spiels noch irgendeine Spieldatei.
- **Nicht angeboten:** Ambient Occlusion (SSAO, SSIL), Bildschirmraum-Reflexionen und ein Glow ohne Bloom wurden
  an den Szenen des Spiels getestet und ändern dort nichts Sichtbares. Das Sichtfeld lässt sich nicht ändern,
  weil das Spiel es in jedem Frame selbst setzt.
- Einstellungen aus älteren Versionen bleiben erhalten; neue Einstellungen starten beim Original. Eine FPS-Anzeige, die vor v1.5.0 „an“ war, bleibt oben rechts.
- Einstellungen aus v1.1.0: Die alten Auflösungswerte **150 %** und **200 %** werden zu **Nativ** mit
  Supersampling 150 % oder 200 %.
- Einstellungen aus v0.9.9 bis v1.0.5: Wenn du **Scharfe Grafik** eingeschaltet hattest, überträgt die Mod das auf
  3D-Auflösung **Nativ**.
