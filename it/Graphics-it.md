<!-- translation: Graphics 4d5b37f3c7899d2f -->
<!-- languages -->
[English](Graphics) · [Eesti](Graphics-et) · [Русский](Graphics-ru) · [Español (Latinoamérica)](Graphics-es-419) · [Español (España)](Graphics-es) · [Français](Graphics-fr) · **Italiano** · [日本語](Graphics-ja) · [한국어](Graphics-ko) · [Polski](Graphics-pl) · [Português](Graphics-pt) · [Deutsch](Graphics-de) · [Türkçe](Graphics-tr) · [Українська](Graphics-uk) · [简体中文](Graphics-zh-Hans) · [繁體中文](Graphics-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Questa pagina è stata tradotta dall'inglese con l'aiuto dell'IA. La versione principale è quella [in inglese](Graphics): se differiscono, vale l'inglese. Le correzioni sono benvenute: [come aiutare](Translations-it#help-with-the-translations).

La riga **Grafica** del menu mod (F1) apre una pagina tutta sua. Può rendere il gioco molto più nitido,
fino a un'immagine 8K e oltre, o mantenerne l'aspetto originale. Disponibile dalla versione **v1.1.0** della mod,
1440p, 2160p e l'impostazione separata del supersampling dalla **v1.2.0**, 2880p (5K), 3240p (6K), 4320p (8K)
e il limite di rendering dalla **v1.3.0**, le tre schede con ombre, bagliore, luminosità, nitidezza,
anti-banding, VSync e il limite FPS dalla **v1.4.0**, la risoluzione delle ombre da 32 a 262144, gli indicatori FPS e colpi spostabili e il log di debug dalla **v1.5.0**.
Dalla **v1.6.0** trucchi e mod hanno pagine proprie ([Trucchi e mod](Cheats-and-mods-it)); la pagina della grafica
non è cambiata.

![Pagina della grafica, scheda QUALITÀ](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics.png)

<details>
<summary>Le schede DETTAGLI e SCHERMO</summary>

![Pagina della grafica, scheda DETTAGLI](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-details.png)

![Pagina della grafica, scheda SCHERMO](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-screen.png)
</details>

*Valori di esempio. Le immagini mostrano il menu in inglese; nel tuo gioco è nella tua lingua.*

## <a name="what-the-engine-can-do"></a>Cosa sa fare il motore

Il motore del gioco con queste impostazioni al massimo, renderizzato a **15360×8640 (16K)**. Nessuna
texture e nessun modello nuovo: solo quello che il gioco installato contiene già.

[![Il tavolo del banco, renderizzato a 15360x8640 e ridotto a 3840x2160](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)

![A sinistra: l'immagine 960x540 del gioco. A destra: la stessa vista, renderizzata a 15360x8640](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare.jpg)

![Il volto del banco: 192x108 pixel nell'originale, 3072x1728 pixel con la mod](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-zoom.jpg)

<details>
<summary>Altri render</summary>

![La vista del giocatore sul tavolo](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-player-view.jpg)

![La vista del giocatore: originale e mod affiancati](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare-player-view.jpg)

![Il banco da vicino](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-dealer.jpg)

![Il bagno](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-restroom.jpg)

![Il defibrillatore e lo stereo](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-defibrillator.jpg)

![Il club](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-club.jpg)

![Un cliente del club](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-smoker.jpg)
</details>

Come sono stati fatti:

- Ogni immagine è **un singolo fotogramma di 15360×8640**, renderizzato su una GeForce RTX 3050 (6 GB, low profile) a circa
  1 fotogramma al secondo, poi ridotto a 4K o 1080p, così ogni pixel che vedi è la media di 16 o 64
  pixel renderizzati.
- Impostazioni: filtro texture anisotropico 16x, risoluzione ombre 16384, filtro ombre Ultra, FXAA, anti-banding,
  filtro retrò disattivato, bagliore disattivato (il bagliore non sarebbe entrato in 6 GB a questa dimensione). MSAA e TAA erano disattivati, come
  chiede la [beta](#beta-render-limit).
- Memoria grafica: fino a circa 4,6 GB per il rendering, oltre a quella già usata da Windows e da altri programmi:
  5,6 dei 6 GB della scheda al picco.
- La telecamera è nelle posizioni della telecamera del gioco. Per queste immagini la scena girava senza gli script del gioco,
  quindi sul tavolo non c'è niente e i segni di clic `[ ]` sono sempre visibili.
- Il lato «originale» è l'immagine 960×540 del gioco con il suo filtro retrò, ingrandita senza smussatura.
- Nel gioco, la stessa dimensione corrisponde alla risoluzione 3D **4320p** con supersampling **200 %** e limite di rendering
  **8x** su uno schermo 1080p o 1440p (4x su uno schermo 4K). Aspettati circa 1 FPS su una scheda come questa.

## <a name="how-to-use-it"></a>Come usarla

- La pagina ha tre schede: **QUALITÀ**, **DETTAGLI** e **SCHERMO**. Fai clic su una scheda per passarci. Una stella
  (\*) accanto al nome di una scheda significa che almeno un'impostazione di quella scheda è diversa dall'originale.
- **Fai clic** su un'impostazione per passare al valore successivo, **clic destro** per tornare a quello precedente. I
  valori ricominciano in cerchio, quindi con il solo tasto sinistro raggiungi ogni valore.
- Ogni modifica si vede subito, senza riavviare.
- **[ RIPRISTINA ]** riporta tutto, su tutte e tre le schede, all'aspetto originale del gioco. **[ INDIETRO ]** torna
  alla pagina principale.
- La parte bassa della pagina mostra sempre la frequenza dei fotogrammi attuale e la risoluzione 3D.
- Le impostazioni vengono salvate e applicate di nuovo al prossimo avvio.

## <a name="settings"></a>Impostazioni

**Grassetto** = l'aspetto originale del gioco e il valore predefinito.

### <a name="quality"></a>QUALITÀ

| Impostazione | Valori | Cosa fa |
|---|---|---|
| **Risoluzione 3D** | **Originale**, 720p, 1080p, 1440p, 2160p (4K), 2880p (5K), 3240p (6K), 4320p (8K), Nativa | La risoluzione a cui viene renderizzata la scena 3D. *Originale* sono i 960×540 del gioco. *Nativa* è il tuo schermo. Funzionano anche valori superiori al tuo schermo: la scena viene renderizzata più grande e ridotta. Appena non è *Originale*, anche testi e menu vengono disegnati nitidi alla risoluzione della finestra. |
| **Supersampling** | **No**, 125 %, 150 %, 200 % | Moltiplica la risoluzione 3D scelta, la renderizza e la riduce, per i bordi più puliti. Molto impegnativo. Funziona anche con *Originale*: 200 % renderizza a 1920×1080 e mantiene l'aspetto pixelato. |
| **Limite di rendering** | **2x**, 4x (beta), 8x (beta), 16x (beta) | Quanto può superare la risoluzione 3D il tuo schermo, per lato. 2x è il limite del motore. 4x, 8x e 16x sono una beta che va oltre, vedi [Limite di rendering: 2x o 4x-16x?](#render-limit-2x-or-4x-16x). **Disattiva prima MSAA e TAA**, altrimenti il gioco può bloccarsi. Ha effetto solo se la risoluzione 3D non è *Originale*. |
| **Upscaling** | **Bilineare**, FSR 1.0 | Come viene ingrandita l'immagine 3D quando è più piccola della finestra (per esempio 720p su un monitor 1440p). FSR 1.0 è più nitido. Nessun effetto alla risoluzione nativa o superiore. |
| **MSAA** | **No**, 2x, 4x, 8x | Smussa i bordi degli oggetti 3D. Costa molte prestazioni e molta memoria grafica. |
| **FXAA** | **No**, Sì | Smussa i bordi come effetto di post-elaborazione. Non costa quasi nulla, l'immagine diventa un po' più morbida. |
| **TAA** | **No**, Sì | Smussa bordi e sfarfallio su più fotogrammi. Può sbavare in movimento. |

### <a name="details"></a>DETTAGLI

| Impostazione | Valori | Cosa fa |
|---|---|---|
| **Filtro texture** | **Originale**, Bilineare, Trilineare, Anisotropico 2x, 4x, 8x, 16x | *Originale* mantiene il mix del gioco di texture nitide al pixel e texture morbide. Gli altri valori applicano un solo filtro a tutte le texture 3D. Il filtro anisotropico mantiene le texture nitide anche ad angoli radenti, per esempio il tavolo. |
| **Risoluzione ombre** | 32, 64, 128, 256, 512, 1024, 2048, **4096**, 8192, 16384, 32768, 65536, 131072, 262144 px | La dimensione della shadow map delle luci. Valori più alti danno bordi delle ombre più nitidi, ma richiedono più memoria grafica e costano fotogrammi. A 2048 i bordi diventano visibilmente seghettati; sotto, la maggior parte delle ombre svanisce. La mod controlla la texture più grande che la tua scheda grafica consente (16384 o 32768 sulle schede attuali): oltre, usa quel limite e aggiunge «(MAX)» al valore. Vedi [La risoluzione delle ombre nel dettaglio](#shadow-resolution-in-detail). |
| **Filtro ombre** | Netto, Molto basso, **Basso**, Medio, Alto, Ultra | Quanto sono morbidi i bordi delle ombre. *Netto* non ammorbidisce nulla. Alto e Ultra costano molti fotogrammi. |
| **Bagliore** | **No**, Basso, Alto | Un alone morbido attorno a luci e superfici chiare. Non fa parte dell'aspetto originale. |

### <a name="screen"></a>SCHERMO

| Impostazione | Valori | Cosa fa |
|---|---|---|
| **Luminosità** | 50 %, 70 %, 85 %, **100 %**, 115 %, 130 %, 150 %, 175 %, 200 % | Rende la scena 3D più chiara o più scura. Menu, testi e l'indicatore della mod restano come sono. Le dissolvenze del gioco funzionano comunque sopra. |
| **Nitidezza** | **No**, 25 %, 50 %, 75 %, 100 % | Un filtro di nitidezza sull'immagine 3D, per bordi e texture più definiti, anche dopo FXAA o TAA. Menu e testi non vengono resi più nitidi. Non costa quasi fotogrammi. |
| **Filtro retrò** | **Sì**, No | La riduzione dei colori del gioco. È attivo di default, come nell'originale. Disattivalo per sfumature di colore morbide. Sta subito sopra l'anti-banding, che funziona meglio con il filtro disattivato. |
| **Anti-banding** | **No**, Sì | Smussa i gradini di colore visibili nelle sfumature scure. Meglio insieme al filtro retrò disattivato, perché il filtro retrò aggiunge di proposito i suoi gradini di colore. |
| **VSync** | **Sì**, No, Adattivo, Veloce | *Sì* si sincronizza con il monitor, senza tearing. *No* permette più FPS, ma l'immagine può strapparsi. *Adattivo* strappa solo quando la frequenza dei fotogrammi scende sotto quella del monitor. *Veloce* (mailbox) non ha tearing e ha meno ritardo di input; non tutti i driver grafici lo supportano. |
| **Limite FPS** | **No**, 30, 60, 90, 120, 144, 165, 240 | Limita la frequenza dei fotogrammi. Meno calore e meno rumore delle ventole, soprattutto con VSync disattivato. |
| **Mostra FPS** | **No**, In alto a destra, In basso a destra, In basso al centro, In basso a sinistra, In alto a sinistra, In alto al centro | Mostra la frequenza dei fotogrammi e la risoluzione 3D attuale nel punto scelto, anche mentre giochi, per esempio `60 FPS - 1920X1080`. |
| **Indicatore colpi** | **In alto a sinistra**, In alto al centro, In alto a destra, In basso a destra, In basso al centro, In basso a sinistra | Dove si trova l'[indicatore dei colpi](Using-the-mod-it#the-shell-display) (numeri, fila dei colpi e riga della classifica) durante una partita. A destra o al centro, il suo testo si allinea a quel lato. Se gli FPS usano lo stesso punto, si mettono subito sopra l'indicatore dei colpi invece di coprirlo. |

## <a name="shadow-resolution-in-detail"></a>La risoluzione delle ombre nel dettaglio

Ogni lampada del gioco disegna la sua ombra in una texture condivisa, la **shadow map** (Godot la chiama
shadow atlas). Il valore che scegli è la lunghezza del suo lato in pixel. Il gioco divide questa map in quattro
quarti e i quarti in spazi: una luce grande e vicina ottiene uno spazio grande, le luci piccole e lontane
si dividono un quarto in un massimo di 8 × 8 spazi. Con il 4096 originale, uno spazio piccolo così misura 64 × 64 pixel; a
16384 misura 256 × 256.

Cosa vedi (testato sul tavolo del gioco, filtro ombre *Netto*):

| Valore | Cosa succede |
|---|---|
| 32 - 1024 | La maggior parte delle ombre svanisce. A 64 e 128 compaiono motivi ad anelli («shadow acne») sul tavolo. |
| 2048 | Le ombre tornano, con bordi chiaramente seghettati e a blocchi. |
| **4096** | L'originale. |
| 8192, 16384 | Bordi delle ombre più nitidi e puliti. |
| 32768 e oltre | Più nitido solo su una scheda grafica che consente una texture così grande (vedi sotto). Altrimenti si vede esattamente come il limite della scheda. |

I valori sotto 32 non sono offerti: uno spazio avrebbe meno di 2 pixel, il motore allora fallisce a ogni
fotogramma e l'immagine diventa nera.

### <a name="the-automatic-check-max"></a>Il controllo automatico: «(MAX)»

Una scheda grafica può creare texture solo fino a una certa dimensione per lato. A ogni avvio la mod chiede
questo limite alla scheda:

| Schede grafiche (nel 2026) | Texture più grande |
|---|---|
| Intel (integrate e Arc), AMD Radeon | 16384 |
| NVIDIA GeForce, fino alla RTX 5090 | 32768 |

Nessuna scheda grafica per PC consente oggi più di 32768 (fonte:
[Vulkan Hardware Database](https://vulkan.gpuinfo.org/displaydevicelimit.php?name=maxImageDimension2D&platform=windows)).
Se scegli più di quanto consente la tua scheda, la mod usa il limite della scheda e aggiunge **(MAX)** al valore,
per esempio `65536 PX (MAX)`. Non si rompe niente. E se un giorno uscirà una scheda che consente texture più grandi,
i valori più grandi funzioneranno semplicemente su di essa, senza aggiornare la mod.

### <a name="graphics-memory"></a>Memoria grafica

La shadow map richiede 2 byte per pixel. La mod dà la stessa dimensione alla map delle luci simili al sole (direzionali);
se una scena la usa, la memoria raddoppia:

| Valore | Una shadow map | Entrambe le map |
|---|---|---|
| 4096 | 32 MB | 64 MB |
| 8192 | 128 MB | 256 MB |
| 16384 | 512 MB | 1 GB |
| 32768 | 2 GB | 4 GB |
| 65536 | 8 GB | 16 GB |
| 131072 | 32 GB | 64 GB |
| 262144 | 128 GB | 256 GB |

Quindi 131072 richiederebbe già una scheda grafica da server con molta memoria, e 262144 più memoria di quanta ne abbia oggi
qualsiasi scheda grafica. Se una scheda consente una dimensione ma resta senza memoria, le ombre possono rompersi o il
gioco può bloccarsi, come con il [limite di rendering beta](#beta-render-limit). In quel caso rimetti un valore più basso.

## <a name="what-the-3d-resolution-means-on-your-monitor"></a>Cosa significa la risoluzione 3D sul tuo monitor

| Monitor | 2160p | 4320p | Il massimo con limite di rendering 2x | Il massimo nella beta |
|---|---|---|---|---|
| 1920×1080 | 3840×2160 (4K) | 3840×2160 (MAX) con 2x, 7680×4320 con 4x | 3840×2160 (4K) | 15360×8640 (16K) con 8x |
| 2560×1440 | 3840×2160 (4K) | 5120×2880 (MAX) con 2x, 7680×4320 con 4x | 5120×2880 (5K) | 15360×8640 (16K) con 8x |
| 3840×2160 | 3840×2160 (= Nativa) | 7680×4320 (8K) | 7680×4320 (8K) | 15360×8640 (16K) con 4x |

Il gioco gira su Godot 4.1, che renderizza la scena 3D al massimo al **doppio della risoluzione del tuo schermo per
lato** (quattro volte i pixel). Con il limite di rendering 2x, questo è il massimo che ottieni, raggiunto per esempio con
*Nativa* e supersampling 200 %. Se risoluzione e supersampling insieme chiedono più di quanto consente il limite
di rendering, la mod renderizza quanto consentito e gli FPS aggiungono **(MAX)**, per esempio con
2160p e supersampling 150 % su uno schermo 1440p. La colonna *Il massimo nella beta* è 4320p con
supersampling 200 % e il limite di rendering che serve. Godot 4.1 non ha lo SMAA; per bordi ancora più morbidi, aggiungi
MSAA, FXAA o TAA.

## <a name="render-limit-2x-or-4x-16x"></a>Limite di rendering: 2x o 4x-16x?

Il limite di rendering decide quanto più grande del tuo schermo può diventare l'immagine 3D, **per lato**. Conta solo
quando risoluzione 3D e supersampling insieme chiedono più del doppio del tuo schermo. La pagina mostra
la stessa spiegazione sotto l'impostazione.

- **2x** (predefinito) è quello che il motore del gioco sa fare da solo: fino al doppio della larghezza e al doppio dell'altezza
  del tuo schermo, quindi quattro volte i pixel. Sicuro e stabile su ogni PC.
- **4x, 8x e 16x** sono una **beta** della mod: fino a 4, 8 o 16 volte per lato. La mod renderizza la scena
  in un'immagine nascosta molto più grande e la riduce nella finestra. Bordi e dettagli fini diventano ancora più
  puliti, ma è **estremamente impegnativo** e pensato per schede grafiche potenti. Disattiva prima MSAA e TAA.

Esempio su uno **schermo 1080p** (1920×1080):

| Limite di rendering | Immagine 3D più grande | Serve per |
|---|---|---|
| **2x** | 3840×2160 (4K) | fino a 2160p, o 1080p con supersampling 200 % |
| 4x (beta) | 7680×4320 (8K) | 4320p, o 2160p con supersampling 200 % |
| 8x (beta) | 15360×8640 (16K) | 4320p con supersampling 200 %, il massimo che la mod offre |
| 16x (beta) | qui come 8x | solo su schermi più piccoli di 1080p, per esempio 1366×768 |

Quindi il limite di rendering è un tetto di sicurezza: lascialo a 2x a meno che tu non voglia davvero andare più in alto.

## <a name="beta-render-limit"></a>Limite di rendering beta

I limiti di rendering **4x**, **8x** e **16x** vanno oltre i 2x del motore. La finestra allora non disegna più il 3D da sola.
Un'immagine nascosta grande 2, 4 o 8 volte l'immagine del tuo schermo renderizza di nuovo la scena fino a 2x, e
un filtro ne fa la media riportandola nella finestra. Gli effetti di schermo del gioco, come il filtro retrò,
restano sopra. I clic funzionano come al solito. Ombre, luminosità, bagliore, nitidezza e anti-banding funzionano anche nella
beta.

- **È una beta ed è estremamente impegnativa.** Pensata per provare cosa sa fare una scheda grafica potente. Una
  GPU Intel integrata ha raggiunto circa 1 FPS a 10240×5760, una GeForce RTX 3050 (6 GB) circa 1 FPS a
  15360×8640 (vedi [Cosa sa fare il motore](#what-the-engine-can-do)).
- **L'immagine più grande è 15360×8640 (16K):** 4320p con supersampling 200 %. Il limite di rendering che serve
  dipende dal tuo schermo: 4x su uno schermo 4K, 8x su 1080p e 1440p, 16x su schermi più piccoli come
  1366×768. Se il limite di rendering è più basso, la mod renderizza quanto consentito e gli FPS aggiungono
  **(MAX)**. Godot 4.1 limita inoltre ogni immagine 3D a 16384 pixel per lato, su ogni scheda grafica.
- **Disattiva MSAA e TAA prima di superare 2x.** La pagina stessa te lo ricorda. Funzionano anche nella beta,
  ma moltiplicano la memoria grafica. Misurato su una GPU Intel integrata:

  | Per pixel dell'immagine 3D | Memoria grafica |
  |---|---|
  | Senza MSAA né TAA | circa 26 byte |
  | MSAA 8x | circa 102 byte in più |
  | TAA | circa 53 byte in più |

  A 15360×8640 sono circa 3,5 GB senza MSAA e circa 17 GB con MSAA 8x. Altre schede variano: una
  GeForce RTX 3050 ha richiesto fino a circa 4,6 GB a 15360×8640 con FXAA e risoluzione ombre 16384, senza MSAA,
  TAA e bagliore.
- **Quando la memoria grafica finisce, il gioco si blocca.** Godot non può intercettarlo. Premi Ctrl+Alt+Canc,
  apri Gestione attività e chiudi il gioco da lì.
- **Protezione dai crash:** se il gioco non si chiude bene mentre la beta è attiva, l'avvio successivo torna al
  limite di rendering 2x e mostra `LIMITE DI RENDERING TORNATO A 2X: L'ULTIMA PARTITA NON SI È CHIUSA BENE`. Tutte le altre
  impostazioni restano come erano.

## <a name="other-aspect-ratios"></a>Altri formati dello schermo

Su schermi 16:10, 21:9 o altri, il gioco mostra sempre un'immagine 16:9 e riempie il resto dello schermo con bande nere. I valori di
risoluzione si riferiscono all'altezza di quell'immagine 16:9. Su uno schermo 1920×1200, per esempio, l'immagine è
1920×1080, quindi tutto funziona come su uno schermo 1080p.

## <a name="suggestions"></a>Suggerimenti

| Vuoi | Prova |
|---|---|
| L'aspetto originale | **[ RIPRISTINA ]** |
| L'aspetto pixelato originale, ma con bordi puliti | Originale, supersampling 200 % |
| Più nitido, ma vicino all'originale | Nativa, filtro retrò attivo, filtro texture originale |
| Molto nitido su una scheda grafica potente | Nativa, supersampling 200 %, MSAA 4x, anisotropico 16x, nitidezza 25 % |
| Il più nitido possibile (beta, solo schede di fascia alta) | 4320p, supersampling 200 %, limite di rendering 8x (4x su uno schermo 4K), MSAA disattivato, TAA disattivato, FXAA attivo |
| Più nitido su grafica debole o integrata | 720p o 1080p, FSR 1.0, FXAA attivo, nitidezza 50 % |
| Ombre più definite | Risoluzione ombre 8192, filtro ombre medio o alto |
| Ombre retrò a blocchi | Risoluzione ombre 2048, filtro ombre netto |
| Qualche FPS in più su un PC debole | Risoluzione ombre 2048 (sotto, la maggior parte delle ombre sparisce) |
| Gli indicatori fuori dai piedi | Indicatore colpi e FPS in basso, per esempio in basso a sinistra e in basso a destra |
| Colori morbidi senza l'aspetto retrò | Filtro retrò disattivato, anti-banding attivo |
| Vedere meglio nelle stanze buie | Luminosità 130 % o 150 % |
| Un PC più silenzioso e fresco | Limite FPS 60 (o la frequenza del tuo monitor) |

## <a name="performance"></a>Prestazioni

Impostazioni più alte costano prestazioni, e il gioco stesso è già impegnativo in alcune stanze. Su grafica debole o
integrata, *Nativa* o più può dimezzare la frequenza dei fotogrammi. Attiva **Mostra FPS** per vedere
quanto costa un'impostazione sul tuo PC. Se il gioco scatta, riporta prima il limite di rendering a 2x, poi disattiva il
supersampling, poi abbassa la risoluzione 3D, poi l'MSAA, poi la risoluzione e il filtro delle ombre.
Luminosità, nitidezza, anti-banding, VSync e il limite FPS non costano quasi nulla.

## <a name="good-to-know"></a>Buono a sapersi

- Le impostazioni grafiche cambiano solo il modo in cui il gioco viene disegnato sul tuo schermo. **Non influiscono mai sulla
  classifica né sugli obiettivi di Steam**.
- Restano attive anche in **multigiocatore**, dove il menu stesso è disattivato. Per cambiarle, torna in
  singolo.
- La mod usa le impostazioni di rendering di Godot (scala di rendering, anti-aliasing, filtri texture, dimensione e filtro della
  shadow map, esposizione e bagliore della scena, anti-banding, VSync, limite dei fotogrammi) e mostra o nasconde il
  filtro di riduzione dei colori del gioco. La nitidezza è un piccolo shader di schermo della mod che sta solo sopra l'immagine
  3D. Per il limite di rendering beta aggiunge una sua immagine nascosta. Non modifica il
  file delle impostazioni del gioco né alcun file del gioco.
- **Non offerti:** occlusione ambientale (SSAO, SSIL), riflessi in spazio schermo e un bagliore senza bloom sono stati
  provati sulle scene del gioco e lì non cambiano nulla di visibile. Il campo visivo non si può cambiare,
  perché il gioco lo imposta da solo a ogni fotogramma.
- Le impostazioni delle versioni precedenti restano; le nuove impostazioni partono dall'originale. Un indicatore FPS che era «attivo» prima della v1.5.0 resta in alto a destra.
- Impostazioni della v1.1.0: i vecchi valori di risoluzione **150 %** e **200 %** diventano **Nativa** con
  supersampling 150 % o 200 %.
- Impostazioni dalla v0.9.9 alla v1.0.5: se avevi attivato la **grafica nitida**, la mod la trasferisce alla
  risoluzione 3D **Nativa**.
