<!-- translation: Graphics 4d5b37f3c7899d2f -->
<!-- languages -->
[English](Graphics) · [Eesti](Graphics-et) · [Русский](Graphics-ru) · [Español (Latinoamérica)](Graphics-es-419) · [Español (España)](Graphics-es) · [Français](Graphics-fr) · [Italiano](Graphics-it) · [日本語](Graphics-ja) · [한국어](Graphics-ko) · **Polski** · [Português](Graphics-pt) · [Deutsch](Graphics-de) · [Türkçe](Graphics-tr) · [Українська](Graphics-uk) · [简体中文](Graphics-zh-Hans) · [繁體中文](Graphics-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Ta strona została przetłumaczona z angielskiego z pomocą AI. Wersją główną jest [wersja angielska](Graphics); jeśli się różnią, obowiązuje angielska. Poprawki są bardzo mile widziane: [jak pomóc](Translations-pl#help-with-the-translations).

Linia **Grafika** w menu moda (F1) otwiera osobną stronę. Może sprawić, że gra będzie dużo ostrzejsza,
aż do obrazu 8K i więcej, albo zachować jej oryginalny wygląd. Dostępna od wersji moda **v1.1.0**,
1440p, 2160p i osobne ustawienie supersamplingu od **v1.2.0**, 2880p (5K), 3240p (6K), 4320p (8K)
i limit renderowania od **v1.3.0**, trzy karty z cieniami, poświatą, jasnością, wyostrzaniem,
usuwaniem pasm, VSync i limitem FPS od **v1.4.0**, rozdzielczość cieni od 32 do 262144, przesuwane wyświetlanie FPS i wskaźnik nabojów oraz dziennik debugowania od **v1.5.0**.
Od **v1.6.0** oszustwa i mody mają własne strony ([Oszustwa i mody](Cheats-and-mods-pl)); strona grafiki
się nie zmieniła.

![Strona grafiki, karta JAKOŚĆ](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics.png)

<details>
<summary>Karty SZCZEGÓŁY i EKRAN</summary>

![Strona grafiki, karta SZCZEGÓŁY](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-details.png)

![Strona grafiki, karta EKRAN](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-screen.png)
</details>

*Przykładowe wartości. Obrazki pokazują menu po angielsku; w twojej grze jest ono w twoim języku.*

## <a name="what-the-engine-can-do"></a>Co potrafi silnik

Własny silnik gry z tymi ustawieniami podkręconymi na maksimum, wyrenderowany w **15360×8640 (16K)**. Ani
jednej nowej tekstury czy modelu: tylko to, co zawiera zainstalowana gra.

[![Stół krupiera, wyrenderowany w 15360x8640 i zmniejszony do 3840x2160](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)

![Po lewej: własny obraz gry 960x540. Po prawej: ten sam widok, wyrenderowany w 15360x8640](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare.jpg)

![Twarz krupiera: 192x108 pikseli w oryginale, 3072x1728 pikseli z modem](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-zoom.jpg)

<details>
<summary>Więcej renderów</summary>

![Widok gracza na stół](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-player-view.jpg)

![Widok gracza: oryginał i mod obok siebie](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare-player-view.jpg)

![Krupier z bliska](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-dealer.jpg)

![Łazienka](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-restroom.jpg)

![Defibrylator i boombox](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-defibrillator.jpg)

![Klub](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-club.jpg)

![Gość klubu](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-smoker.jpg)
</details>

Jak powstały te obrazy:

- Każdy obraz to **jedna klatka 15360×8640**, wyrenderowana na GeForce RTX 3050 (6 GB, niskoprofilowej) z prędkością około
  1 klatki na sekundę, a potem zmniejszona do 4K lub 1080p, więc każdy piksel, który widzisz, to średnia z 16 lub 64
  wyrenderowanych.
- Ustawienia: filtr tekstur anizotropowy 16x, rozdzielczość cieni 16384, filtr cieni Ultra, FXAA, usuwanie pasm,
  filtr retro wyłączony, poświata wyłączona (poświata nie zmieściłaby się w 6 GB przy tym rozmiarze). MSAA i TAA były wyłączone, jak
  prosi o to [beta](#beta-render-limit).
- Pamięć graficzna: do około 4,6 GB na render, oprócz tego, czego już używały Windows i inne programy:
  5,6 z 6 GB karty w szczycie.
- Kamera stoi w pozycjach kamery samej gry. Do tych obrazów scena działała bez skryptów
  gry, więc nic nie leży na stole, a znaczniki kliknięć `[ ]` są zawsze widoczne.
- Strona „oryginał” to własny obraz gry 960×540 z jej filtrem retro, powiększony bez wygładzania.
- W grze ten sam rozmiar to rozdzielczość 3D **4320p** z supersamplingiem **200 %** i limitem renderowania
  **8x** na ekranie 1080p lub 1440p (4x na ekranie 4K). Spodziewaj się około 1 FPS na takiej karcie.

## <a name="how-to-use-it"></a>Jak tego używać

- Strona ma trzy karty: **JAKOŚĆ**, **SZCZEGÓŁY** i **EKRAN**. Kliknij kartę, żeby na nią przejść. Gwiazdka
  (\*) obok nazwy karty oznacza, że co najmniej jedno ustawienie na tej karcie różni się od oryginału.
- **Kliknij** ustawienie, żeby przejść do następnej wartości, **kliknij prawym przyciskiem**, żeby wrócić do poprzedniej.
  Wartości powtarzają się w kółko, więc sam lewy przycisk myszy dociera do każdej wartości.
- Każda zmiana jest widoczna od razu, bez restartu.
- **[ RESETUJ ]** przywraca wszystko na wszystkich trzech kartach do oryginalnego wyglądu gry. **[ WSTECZ ]** wraca
  do strony głównej.
- Dół strony zawsze pokazuje bieżącą liczbę klatek i rozdzielczość 3D.
- Ustawienia są zapisywane i stosowane ponownie przy następnym uruchomieniu.

## <a name="settings"></a>Ustawienia

**Pogrubione** = oryginalny wygląd gry i wartość domyślna.

### <a name="quality"></a>JAKOŚĆ

| Ustawienie | Wartości | Co robi |
|---|---|---|
| **Rozdzielczość 3D** | **Oryginał**, 720p, 1080p, 1440p, 2160p (4K), 2880p (5K), 3240p (6K), 4320p (8K), Natywna | Rozdzielczość renderowania sceny 3D. *Oryginał* to 960×540 gry. *Natywna* to twój ekran. Działają też wartości powyżej twojego ekranu: scena jest renderowana większa i zmniejszana. Gdy tylko nie jest to *Oryginał*, teksty i menu też są rysowane ostro w rozdzielczości okna. |
| **Supersampling** | **Wył.**, 125 %, 150 %, 200 % | Mnoży wybraną rozdzielczość 3D, renderuje ją i zmniejsza, dla najczystszych krawędzi. Bardzo wymagające. Działa też z *Oryginałem*: 200 % renderuje w 1920×1080 i zachowuje pikselowy wygląd. |
| **Limit renderowania** | **2x**, 4x (beta), 8x (beta), 16x (beta) | Jak bardzo rozdzielczość 3D może przekroczyć twój ekran, na każdą stronę. 2x to własny limit silnika. 4x, 8x i 16x to beta, która idzie dalej, zobacz [Limit renderowania: 2x czy 4x-16x?](#render-limit-2x-or-4x-16x). **Najpierw wyłącz MSAA i TAA**, inaczej gra może się zawiesić. Działa tylko wtedy, gdy rozdzielczość 3D nie jest *Oryginałem*. |
| **Skalowanie** | **Dwuliniowy**, FSR 1.0 | Jak obraz 3D jest powiększany, gdy jest mniejszy od okna (na przykład 720p na monitorze 1440p). FSR 1.0 jest ostrzejszy. Bez wpływu w rozdzielczości natywnej lub wyższej. |
| **MSAA** | **Wył.**, 2x, 4x, 8x | Wygładza krawędzie obiektów 3D. Kosztuje dużo wydajności i pamięci graficznej. |
| **FXAA** | **Wył.**, Wł. | Wygładza krawędzie jako efekt końcowy. Kosztuje prawie nic, obraz staje się trochę bardziej miękki. |
| **TAA** | **Wył.**, Wł. | Wygładza krawędzie i migotanie na przestrzeni kilku klatek. W ruchu może rozmazywać. |

### <a name="details"></a>SZCZEGÓŁY

| Ustawienie | Wartości | Co robi |
|---|---|---|
| **Filtr tekstur** | **Oryginał**, Dwuliniowy, Trójliniowy, Anizotropowy 2x, 4x, 8x, 16x | *Oryginał* zachowuje mieszankę gry z teksturami ostrymi co do piksela i wygładzonymi. Pozostałe wartości stosują jeden filtr do wszystkich tekstur 3D. Filtrowanie anizotropowe utrzymuje ostrość tekstur pod płaskim kątem, na przykład stołu. |
| **Rozdzielczość cieni** | 32, 64, 128, 256, 512, 1024, 2048, **4096**, 8192, 16384, 32768, 65536, 131072, 262144 px | Rozmiar mapy cieni świateł. Wyższe wartości dają ostrzejsze krawędzie cieni, ale potrzebują więcej pamięci graficznej i kosztują klatki na sekundę. Przy 2048 krawędzie stają się wyraźnie poszarpane, poniżej większość cieni znika. Mod sprawdza największą teksturę, na jaką pozwala twoja karta graficzna (16384 lub 32768 na obecnych kartach): powyżej używa tego limitu i dodaje „(MAKS)” do wartości. Zobacz [Rozdzielczość cieni w szczegółach](#shadow-resolution-in-detail). |
| **Filtr cieni** | Twardy, Bardzo niski, **Niski**, Średni, Wysoki, Ultra | Jak miękkie są krawędzie cieni. *Twardy* nie ma żadnego zmiękczenia. Wysoki i Ultra kosztują dużo klatek na sekundę. |
| **Poświata** | **Wył.**, Niski, Wysoki | Delikatna poświata wokół jasnych świateł i powierzchni. Nie jest częścią oryginalnego wyglądu. |

### <a name="screen"></a>EKRAN

| Ustawienie | Wartości | Co robi |
|---|---|---|
| **Jasność** | 50 %, 70 %, 85 %, **100 %**, 115 %, 130 %, 150 %, 175 %, 200 % | Rozjaśnia lub przyciemnia scenę 3D. Menu, teksty i wskaźnik moda zostają bez zmian. Przejścia samej gry nadal działają na wierzchu. |
| **Wyostrzanie** | **Wył.**, 25 %, 50 %, 75 %, 100 % | Filtr wyostrzający na obrazie 3D, dla wyraźniejszych krawędzi i tekstur, także po FXAA lub TAA. Menu i teksty nie są wyostrzane. Kosztuje prawie żadnych klatek na sekundę. |
| **Filtr retro** | **Wł.**, Wył. | Własna redukcja kolorów gry. Domyślnie jest włączona, jak w oryginale. Wyłącz ją, żeby uzyskać gładkie przejścia kolorów. Znajduje się tuż nad usuwaniem pasm, które działa najlepiej, gdy jest wyłączona. |
| **Usuwanie pasm** | **Wył.**, Wł. | Wygładza widoczne stopnie kolorów w ciemnych przejściach. Najlepiej razem z wyłączonym filtrem retro, bo filtr retro celowo dodaje własne stopnie kolorów. |
| **VSync** | **Wł.**, Wył., Adaptacyjny, Szybki | *Wł.* synchronizuje się z twoim monitorem, bez rozrywania obrazu. *Wył.* pozwala na więcej FPS, ale obraz może się rozrywać. *Adaptacyjny* rozrywa tylko wtedy, gdy liczba klatek spada poniżej odświeżania monitora. *Szybki* (mailbox) nie rozrywa i ma mniejsze opóźnienie sterowania; nie każdy sterownik grafiki go obsługuje. |
| **Limit FPS** | **Wył.**, 30, 60, 90, 120, 144, 165, 240 | Ogranicza liczbę klatek. Mniej ciepła i hałasu wentylatorów, zwłaszcza z wyłączonym VSync. |
| **Wyświetlanie FPS** | **Wył.**, Prawy górny róg, Prawy dolny róg, Dół, środek, Lewy dolny róg, Lewy górny róg, Góra, środek | Pokazuje liczbę klatek i bieżącą rozdzielczość 3D w wybranym miejscu, także podczas gry, na przykład `60 FPS - 1920X1080`. |
| **Wskaźnik nabojów** | **Lewy górny róg**, Góra, środek, Prawy górny róg, Prawy dolny róg, Dół, środek, Lewy dolny róg | Miejsce, w którym podczas meczu znajduje się [wskaźnik nabojów](Using-the-mod-pl#the-shell-display) (liczby, rząd nabojów i linia rankingu). Po prawej lub pośrodku jego tekst wyrównuje się do tej strony. Jeśli wyświetlanie FPS używa tego samego miejsca, ustawia się tuż nad wskaźnikiem nabojów, zamiast go zasłaniać. |

## <a name="shadow-resolution-in-detail"></a>Rozdzielczość cieni w szczegółach

Każda lampa w grze rysuje swój cień w jednej wspólnej teksturze, **mapie cieni** (Godot nazywa ją
atlasem cieni). Wybrana wartość to długość jej boku w pikselach. Gra dzieli tę mapę na cztery
ćwiartki, a ćwiartki na miejsca: duże, bliskie światło dostaje duże miejsce, małe i dalekie światła
dzielą ćwiartkę na maksymalnie 8 × 8 miejsc. Przy oryginalnych 4096 takie małe miejsce ma 64 × 64 piksele; przy
16384 ma 256 × 256.

Co widzisz (testowane na stole gry, filtr cieni *Twardy*):

| Wartość | Co się dzieje |
|---|---|
| 32 - 1024 | Większość cieni znika. Przy 64 i 128 na stole pojawiają się wzory pierścieni („shadow acne”). |
| 2048 | Cienie wracają, z wyraźnie poszarpanymi, kanciastymi krawędziami. |
| **4096** | Oryginał. |
| 8192, 16384 | Ostrzejsze, czystsze krawędzie cieni. |
| 32768 i więcej | Ostrzejsze tylko na karcie graficznej, która pozwala na tak dużą teksturę (zobacz niżej). W przeciwnym razie wygląda dokładnie jak limit karty. |

Wartości poniżej 32 nie są oferowane: miejsce dostałoby mniej niż 2 piksele, silnik zawodzi wtedy w każdej
klatce, a obraz robi się czarny.

### <a name="the-automatic-check-max"></a>Automatyczne sprawdzanie: „(MAKS)”

Karta graficzna może tworzyć tekstury tylko do określonego rozmiaru na bok. Przy każdym uruchomieniu mod pyta
kartę o ten limit:

| Karty graficzne (stan na 2026) | Największa tekstura |
|---|---|
| Intel (zintegrowane i Arc), AMD Radeon | 16384 |
| NVIDIA GeForce, do RTX 5090 | 32768 |

Żadna karta graficzna do PC nie pozwala dziś na więcej niż 32768 (źródło:
[Vulkan Hardware Database](https://vulkan.gpuinfo.org/displaydevicelimit.php?name=maxImageDimension2D&platform=windows)).
Jeśli wybierzesz więcej, niż pozwala twoja karta, mod używa limitu karty i dodaje **(MAKS)** do wartości,
na przykład `65536 PX (MAKS)`. Nic się nie psuje. A jeśli kiedyś pojawi się karta, która pozwala na większe tekstury,
większe wartości po prostu na niej zadziałają, bez aktualizacji moda.

### <a name="graphics-memory"></a>Pamięć graficzna

Mapa cieni potrzebuje 2 bajtów na piksel. Mod daje mapie świateł podobnych do słońca (kierunkowych) ten
sam rozmiar; jeśli scena jej używa, pamięć się podwaja:

| Wartość | Jedna mapa cieni | Obie mapy |
|---|---|---|
| 4096 | 32 MB | 64 MB |
| 8192 | 128 MB | 256 MB |
| 16384 | 512 MB | 1 GB |
| 32768 | 2 GB | 4 GB |
| 65536 | 8 GB | 16 GB |
| 131072 | 32 GB | 64 GB |
| 262144 | 128 GB | 256 GB |

Tak więc 131072 wymagałoby już serwerowej karty graficznej z dużą ilością pamięci, a 262144 więcej pamięci, niż
ma dziś jakakolwiek karta graficzna. Jeśli karta pozwala na rozmiar, ale zabraknie jej pamięci, cienie mogą się zepsuć albo
gra może się zawiesić, jak przy [becie limitu renderowania](#beta-render-limit). Wtedy ustaw wartość z powrotem niżej.
## <a name="what-the-3d-resolution-means-on-your-monitor"></a>Co rozdzielczość 3D oznacza na twoim monitorze

| Monitor | 2160p | 4320p | Najwyżej z limitem renderowania 2x | Najwyżej w becie |
|---|---|---|---|---|
| 1920×1080 | 3840×2160 (4K) | 3840×2160 (MAKS) z 2x, 7680×4320 z 4x | 3840×2160 (4K) | 15360×8640 (16K) z 8x |
| 2560×1440 | 3840×2160 (4K) | 5120×2880 (MAKS) z 2x, 7680×4320 z 4x | 5120×2880 (5K) | 15360×8640 (16K) z 8x |
| 3840×2160 | 3840×2160 (= Natywna) | 7680×4320 (8K) | 7680×4320 (8K) | 15360×8640 (16K) z 4x |

Gra działa na Godot 4.1, który renderuje scenę 3D najwyżej w **podwójnej rozdzielczości twojego ekranu na
każdą stronę** (cztery razy więcej pikseli). Z limitem renderowania 2x to najwięcej, co dostaniesz, na przykład
z *Natywną* i supersamplingiem 200 %. Jeśli rozdzielczość i supersampling razem żądają więcej, niż pozwala limit
renderowania, mod renderuje tyle, ile pozwala, a wyświetlanie FPS dodaje **(MAKS)**, na przykład
2160p z supersamplingiem 150 % na ekranie 1440p. Kolumna *Najwyżej w becie* to 4320p z
supersamplingiem 200 % i potrzebnym do tego limitem renderowania. Godot 4.1 nie ma SMAA; dla jeszcze gładszych krawędzi dodaj
MSAA, FXAA lub TAA.

## <a name="render-limit-2x-or-4x-16x"></a>Limit renderowania: 2x czy 4x-16x?

Limit renderowania decyduje, o ile obraz 3D może być większy od twojego ekranu, **na każdą stronę**. Ma
znaczenie tylko wtedy, gdy rozdzielczość 3D i supersampling razem żądają więcej niż dwukrotności twojego ekranu. Strona pokazuje
to samo wyjaśnienie pod ustawieniem.

- **2x** (domyślnie) to tyle, ile silnik gry potrafi sam: do dwukrotności szerokości i dwukrotności wysokości
  twojego ekranu, czyli cztery razy więcej pikseli. Bezpieczne i stabilne na każdym PC.
- **4x, 8x i 16x** to **beta** moda: do 4, 8 lub 16 razy na każdą stronę. Mod renderuje scenę
  do ukrytego, dużo większego obrazu i zmniejsza go do okna. Krawędzie i drobne szczegóły stają się jeszcze
  czystsze, ale jest to **ekstremalnie wymagające** i przeznaczone dla mocnych kart graficznych. Najpierw wyłącz MSAA i TAA.

Przykład na **ekranie 1080p** (1920×1080):

| Limit renderowania | Największy obraz 3D | Potrzebny do |
|---|---|---|
| **2x** | 3840×2160 (4K) | do 2160p albo 1080p z supersamplingiem 200 % |
| 4x (beta) | 7680×4320 (8K) | 4320p albo 2160p z supersamplingiem 200 % |
| 8x (beta) | 15360×8640 (16K) | 4320p z supersamplingiem 200 %, najwięcej, co oferuje mod |
| 16x (beta) | tu tyle samo co 8x | tylko na ekranach mniejszych niż 1080p, na przykład 1366×768 |

Limit renderowania to więc zabezpieczenie: zostaw 2x, chyba że naprawdę chcesz iść wyżej.

## <a name="beta-render-limit"></a>Beta limitu renderowania

Limit renderowania **4x**, **8x** i **16x** wychodzi poza 2x silnika. Okno przestaje wtedy samo rysować 3D.
Ukryty obraz 2, 4 lub 8 razy większy od obrazu twojego ekranu renderuje scenę znowu najwyżej w 2x, a
filtr uśrednia go z powrotem do okna. Własne efekty ekranowe gry, takie jak filtr retro,
nadal leżą na wierzchu. Kliknięcia działają jak zwykle. Cienie, jasność, poświata, wyostrzanie i usuwanie pasm działają
też w becie.

- **To beta i jest ekstremalnie wymagająca.** Przeznaczona do testowania, co potrafi mocna karta graficzna.
  Zintegrowany GPU Intela osiągnął około 1 FPS w 10240×5760, GeForce RTX 3050 (6 GB) około 1 FPS w
  15360×8640 (zobacz [Co potrafi silnik](#what-the-engine-can-do)).
- **Największy obraz to 15360×8640 (16K):** 4320p z supersamplingiem 200 %. Potrzebny limit renderowania
  zależy od twojego ekranu: 4x na ekranie 4K, 8x przy 1080p i 1440p, 16x na mniejszych ekranach, takich jak
  1366×768. Jeśli limit renderowania jest niższy, mod renderuje tyle, ile pozwala, a wyświetlanie FPS dodaje
  **(MAKS)**. Godot 4.1 ogranicza też każdy obraz 3D do 16384 pikseli na bok, na każdej karcie graficznej.
- **Wyłącz MSAA i TAA, zanim przekroczysz 2x.** Strona sama ci o tym przypomina. Działają też
  w becie, ale mnożą pamięć graficzną. Zmierzone na zintegrowanym GPU Intela:

  | Na piksel obrazu 3D | Pamięć graficzna |
  |---|---|
  | Bez MSAA i TAA | około 26 bajtów |
  | 8x MSAA | około 102 bajtów więcej |
  | TAA | około 53 bajtów więcej |

  Przy 15360×8640 to około 3,5 GB bez MSAA i około 17 GB z 8x MSAA. Inne karty się różnią:
  GeForce RTX 3050 potrzebowała do około 4,6 GB przy 15360×8640 z FXAA i rozdzielczością cieni 16384, bez MSAA,
  TAA i poświaty.
- **Gdy zabraknie pamięci graficznej, gra się zawiesza.** Godot nie potrafi tego wyłapać. Naciśnij Ctrl+Alt+Del,
  otwórz Menedżera zadań i zakończ tam grę.
- **Ochrona przed awarią:** jeśli gra nie zakończy się prawidłowo, gdy beta jest włączona, następne uruchomienie wraca do
  limitu renderowania 2x i pokazuje `LIMIT RENDEROWANIA ZNÓW 2X: OSTATNIA GRA NIE ZAKOŃCZYŁA SIĘ PRAWIDŁOWO`. Wszystkie inne
  ustawienia zostają bez zmian.

## <a name="other-aspect-ratios"></a>Inne proporcje obrazu

Na ekranach 16:10, 21:9 i innych gra zawsze pokazuje obraz 16:9 i wypełnia resztę ekranu czarnymi pasami. Wartości
rozdzielczości odnoszą się do wysokości tego obrazu 16:9. Na przykład na ekranie 1920×1200 obraz ma
1920×1080, więc wszystko działa jak na ekranie 1080p.

## <a name="suggestions"></a>Propozycje

| Chcesz | Spróbuj |
|---|---|
| Oryginalny wygląd | **[ RESETUJ ]** |
| Oryginalny pikselowy wygląd, ale z czystymi krawędziami | Oryginał, supersampling 200 % |
| Ostrzej, ale wciąż blisko oryginału | Natywna, filtr retro wł., filtr tekstur oryginał |
| Bardzo ostro na mocnej karcie graficznej | Natywna, supersampling 200 %, MSAA 4x, anizotropowy 16x, wyostrzanie 25 % |
| Tak ostro, jak gra potrafi (beta, tylko najmocniejsze karty graficzne) | 4320p, supersampling 200 %, limit renderowania 8x (4x na ekranie 4K), MSAA wył., TAA wył., FXAA wł. |
| Ostrzej na słabej lub zintegrowanej grafice | 720p lub 1080p, FSR 1.0, FXAA wł., wyostrzanie 50 % |
| Wyraźniejsze cienie | Rozdzielczość cieni 8192, filtr cieni średni lub wysoki |
| Kanciaste cienie retro | Rozdzielczość cieni 2048, filtr cieni twardy |
| Trochę więcej FPS na słabym PC | Rozdzielczość cieni 2048 (poniżej większość cieni znika) |
| Wskaźniki z dala od akcji | Wskaźnik nabojów i wyświetlanie FPS na dole, na przykład lewy dolny róg i prawy dolny róg |
| Gładkie kolory bez wyglądu retro | Filtr retro wył., usuwanie pasm wł. |
| Ciemne pomieszczenia lepiej widoczne | Jasność 130 % lub 150 % |
| Cichszy, chłodniejszy PC | Limit FPS 60 (albo odświeżanie twojego monitora) |

## <a name="performance"></a>Wydajność

Wyższe ustawienia kosztują wydajność, a sama gra jest już wymagająca w niektórych pomieszczeniach. Na słabej lub
zintegrowanej grafice *Natywna* lub więcej może o połowę obniżyć liczbę klatek. Włącz **wyświetlanie FPS**, żeby zobaczyć,
ile ustawienie kosztuje na twoim PC. Jeśli gra się tnie, najpierw ustaw limit renderowania z powrotem na 2x, potem wyłącz
supersampling, potem obniż rozdzielczość 3D, potem MSAA, potem rozdzielczość cieni i filtr cieni.
Jasność, wyostrzanie, usuwanie pasm, VSync i limit FPS kosztują prawie nic.

## <a name="good-to-know"></a>Dobrze wiedzieć

- Ustawienia grafiki zmieniają tylko to, jak gra jest rysowana na twoim własnym ekranie. **Nigdy nie wpływają na
  ranking ani na osiągnięcia Steam**.
- Zostają też aktywne w **trybie wieloosobowym**, gdzie samo menu jest wyłączone. Żeby je zmienić, wróć do
  trybu jednoosobowego.
- Mod używa własnych ustawień renderowania Godota (skala renderowania, wygładzanie krawędzi, filtry tekstur, rozmiar
  i filtr mapy cieni, ekspozycja i poświata sceny, usuwanie pasm, VSync, limit klatek) i pokazuje lub ukrywa
  własny filtr redukcji kolorów gry. Wyostrzanie to mały shader ekranowy moda, który leży tylko nad obrazem
  3D. Do bety limitu renderowania dodaje własny ukryty obraz. Nie zmienia pliku ustawień gry
  ani żadnego pliku gry.
- **Nie są oferowane:** okluzja otoczenia (SSAO, SSIL), odbicia w przestrzeni ekranu i poświata bez bloomu zostały
  przetestowane na scenach gry i nie zmieniają tam nic widocznego. Pola widzenia nie da się zmienić,
  bo gra ustawia je sama w każdej klatce.
- Ustawienia ze starszych wersji są zachowywane; nowe ustawienia zaczynają od oryginału. Wyświetlanie FPS, które przed v1.5.0 było „włączone”, zostaje w prawym górnym rogu.
- Ustawienia z v1.1.0: stare wartości rozdzielczości **150 %** i **200 %** stają się **Natywną** z
  supersamplingiem 150 % lub 200 %.
- Ustawienia z v0.9.9 do v1.0.5: jeśli miałeś włączoną **ostrą grafikę**, mod przenosi to na
  rozdzielczość 3D **Natywna**.
