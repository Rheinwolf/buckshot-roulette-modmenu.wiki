<!-- translation: FAQ cc1aa26038a1724e -->
<!-- languages -->
[English](FAQ) · [Eesti](FAQ-et) · [Русский](FAQ-ru) · [Español (Latinoamérica)](FAQ-es-419) · [Español (España)](FAQ-es) · [Français](FAQ-fr) · **Italiano** · [日本語](FAQ-ja) · [한국어](FAQ-ko) · [Polski](FAQ-pl) · [Português](FAQ-pt) · [Deutsch](FAQ-de) · [Türkçe](FAQ-tr) · [Українська](FAQ-uk) · [简体中文](FAQ-zh-Hans) · [繁體中文](FAQ-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Questa pagina è stata tradotta dall'inglese con l'aiuto dell'IA. La versione principale è quella [in inglese](FAQ): se differiscono, vale l'inglese. Le correzioni sono benvenute: [come aiutare](Translations-it#help-with-the-translations).

### <a name="is-this-an-official-mod"></a>È una mod ufficiale?

No. È una mod amatoriale fatta da un modder per hobby. Non è affiliata a Mike Klubnika o a
CRITICAL REFLEX, né approvata da loro.

### <a name="does-it-change-game-files"></a>Modifica i file del gioco?

No. L'installer (o `install.bat`) aggiunge solo `override.cfg` e `mods\buckshot_modmenu.gd` alla cartella
del gioco. Il gioco legge `override.cfg` all'avvio e carica anche la mod. Vedi
[Installazione](Installation-it#what-the-installers-change).

### <a name="is-the-setup-exe-safe-windows-warns-about-it"></a>L'exe dell'installer è sicuro? Windows mostra un avviso.

L'avviso («PC protetto da Windows») compare perché l'exe non ha una firma digitale: un certificato di firma
costa soldi ogni anno, e una mod gratuita fatta per hobby non li ha. Fai clic su **Ulteriori informazioni**, poi su
**Esegui comunque**. L'installer scrive solo i due file sopra, non scarica nulla e non cambia nient'altro.
Il suo codice sorgente è [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs),
e le note di rilascio riportano il checksum SHA256 di ogni download, così puoi controllare il tuo con
`Get-FileHash`. Se preferisci non avviare un exe, usa lo zip: `install.bat` avvia `install.ps1`, un semplice
script PowerShell che puoi leggere prima di avviarlo.

### <a name="is-the-memory-aid-cheating"></a>Il promemoria è barare?

Mostra solo quello che potresti tenere a mente da solo: i numeri che il gioco annuncia quando carica il
fucile, meno i colpi sparati o espulsi davanti a te, e i colpi che ti hanno mostrato il telefono usa e getta o
la lente d'ingrandimento. Per questo la classifica resta aperta con il promemoria. Se sia giusto o no, alla fine lo decidono lo sviluppatore e la community. Se
vuoi andare sul sicuro, disattivalo.

### <a name="can-a-run-with-cheats-or-mods-get-onto-the-leaderboard-or-unlock-achievements"></a>Una partita con trucchi o mod può entrare in classifica o sbloccare obiettivi?

No. Non appena un trucco o una mod è stato attivo durante una partita, la mod blocca l'invio del punteggio di quella partita e
impedisce agli obiettivi di Steam del gioco di sbloccarsi finché la partita non è finita. Se non può bloccare entrambe le cose in modo sicuro,
trucchi e mod restano inattivi in quella partita. Vedi
[Classifica e obiettivi](Using-the-mod-it#leaderboard-and-achievements).

### <a name="whats-the-difference-between-cheats-and-mods"></a>Qual è la differenza tra trucchi e mod?

I **trucchi** ti aiutano: l'ordine dei colpi, le vite, gli oggetti, il fucile. Le **mod** cambiano le regole per entrambe le parti:
vite, colpi e oggetti per caricamento, il pool di oggetti, un oggetto proprio che manda il colpo in canna in
fondo, e *il banco sa tutto*, che rende il gioco persino molto più difficile. Entrambi costano alla partita il
suo posto in classifica e gli obiettivi. Vedi [Trucchi e mod](Cheats-and-mods-it).

### <a name="where-did-cheat-mode-and-duel-mode-go"></a>Dove sono finite la modalità trucco e la modalità duello?

Dalla v1.6.0, la *modalità trucco* è il trucco **ordine dei colpi** (pagina dei trucchi, scheda CONOSCENZA) e la *modalità duello* è la
mod **il banco sa tutto** (pagina delle mod, scheda REGOLE). Le tue vecchie impostazioni vengono riprese.

### <a name="why-dont-i-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>Perché non mi escono più la lente d'ingrandimento né il telefono usa e getta?

Con il trucco *ordine dei colpi* conosci già ogni colpo, quindi questi due oggetti sarebbero inutili: non li
peschi più, e i tuoi altri oggetti escono più spesso al loro posto. Il banco li riceve ancora. Lo stesso vale
al contrario per il banco con *il banco sa tutto*. Per tenerli comunque, impostali su **Sì** nel
pool di oggetti. Vedi [Lente d'ingrandimento e telefono usa e getta](Cheats-and-mods-it#magnifying-glass-and-burner-phone).

### <a name="does-it-work-in-multiplayer"></a>Funziona in multigiocatore?

No. In multigiocatore il menu e tutte le funzioni di gioco sono disattivati, e F1 mostra
`IL MENU MOD È DISATTIVATO IN MULTIGIOCATORE`. La mod non avrà trucchi per il multigiocatore o online. Restano attive solo le impostazioni grafiche
che hai scelto in singolo, perché cambiano solo il modo in cui il gioco viene disegnato sul tuo
schermo.

### <a name="can-it-make-the-game-look-sharper-in-4k-or-8k"></a>Può rendere il gioco più nitido, in 4K o 8K?

Sì. La pagina [Grafica](Graphics-it) del menu imposta la risoluzione 3D (da 720p a 4320p (8K), o la tua
risoluzione nativa) e il supersampling in aggiunta. Il motore stesso arriva fino al doppio della risoluzione del tuo schermo per
lato: 4K su uno schermo 1080p, 5K su uno 1440p, 8K su uno 4K. Ha anche MSAA, FXAA, TAA, filtri texture
fino all'anisotropico 16x, ombre più nitide, nitidezza e un interruttore per il filtro retrò del gioco.
Tutto parte dall'aspetto originale del gioco. Immagini di cosa sa fare, renderizzate in 16K:
[Cosa sa fare il motore](Graphics-it#what-the-engine-can-do).

### <a name="what-do-render-limit-2x-and-4x-16x-mean"></a>Cosa significano limite di rendering 2x e 4x-16x?

Il limite di rendering è quanto più grande del tuo schermo può diventare l'immagine 3D, per lato. **2x** è quello che il
motore sa fare da solo ed è sicuro su ogni PC. **4x, 8x e 16x** sono una beta della mod che va oltre:
molto più nitido, ma estremamente impegnativo. Conta solo quando risoluzione 3D e supersampling
chiedono più del doppio del tuo schermo. Vedi [Limite di rendering: 2x o 4x-16x?](Graphics-it#render-limit-2x-or-4x-16x).

### <a name="can-it-go-even-higher-like-16k"></a>Si può andare ancora più in alto, tipo 16K?

Sì, come beta: il limite di rendering 4x, 8x o 16x nella pagina [Grafica](Graphics-it#beta-render-limit) va oltre
i 2x del motore, fino a 15360×8640 (16K). È pensato per provare le schede grafiche di fascia alta ed è estremamente
impegnativo. Disattiva prima MSAA e TAA: lì funzionano anche loro, ma richiedono molta memoria grafica, e se
finisce, il gioco si blocca. Se il gioco non si chiude bene mentre la beta è attiva, l'avvio successivo torna da solo
a 2x.

### <a name="why-can-i-pick-shadow-sizes-up-to-262144-when-my-graphics-card-cant-do-them"></a>Perché posso scegliere dimensioni delle ombre fino a 262144 se la mia scheda grafica non ce la fa?

La mod controlla a ogni avvio quanto può essere grande una texture sulla tua scheda (16384 o 32768 sulle schede attuali). Se
scegli di più, usa quel limite e mostra «(MAX)» accanto al valore, quindi non si rompe niente. I valori più
grandi ci sono per le schede grafiche che un giorno consentiranno di più: allora funzioneranno senza aggiornare la mod. Vedi
[La risoluzione delle ombre nel dettaglio](Graphics-it#shadow-resolution-in-detail), anche per sapere quanta memoria grafica
richiede ogni dimensione.
### <a name="can-i-make-the-game-brighter"></a>Posso rendere il gioco più luminoso?

Sì. La **luminosità** nella scheda SCHERMO della pagina [Grafica](Graphics-it#screen) rende la scena 3D più chiara
(fino a 200 %) o più scura (fino a 50 %). Menu e testi restano come sono.

### <a name="can-i-limit-the-frame-rate-or-turn-off-vsync"></a>Posso limitare la frequenza dei fotogrammi o disattivare il VSync?

Sì, nella scheda SCHERMO della pagina [Grafica](Graphics-it#screen): **VSync** (sì, no, adattivo, veloce) e
un **limite FPS** da 30 a 240.

### <a name="can-i-move-the-shell-display-or-the-fps-display"></a>Posso spostare l'indicatore dei colpi o gli FPS?

Sì. Nella scheda SCHERMO della pagina [Grafica](Graphics-it#screen), l'**indicatore colpi** e **Mostra FPS** vanno ciascuno
in qualsiasi angolo o al centro in alto o in basso, indipendentemente l'uno dall'altro. Se usano lo stesso punto,
gli FPS si mettono subito sopra l'indicatore dei colpi. L'**indicatore grande** nel menu principale raddoppia comunque l'indicatore dei colpi.

### <a name="why-is-there-no-ambient-occlusion-or-field-of-view-setting"></a>Perché non c'è un'impostazione per l'occlusione ambientale o il campo visivo?

L'occlusione ambientale (SSAO, SSIL) e i riflessi in spazio schermo sono stati provati sulle scene del gioco e lì non cambiano
nulla di visibile. Il campo visivo lo imposta il gioco stesso a ogni fotogramma, quindi un'impostazione della mod verrebbe
sovrascritta subito.

### <a name="does-it-work-on-a-1610-or-ultrawide-screen"></a>Funziona su uno schermo 16:10 o ultrawide?

Sì. Il gioco mostra sempre un'immagine 16:9 con bande nere sugli altri formati, e i valori di risoluzione
della mod si riferiscono all'altezza di quell'immagine. Vedi [Grafica](Graphics-it#other-aspect-ratios).

### <a name="why-do-the-colors-look-stepped-color-banding"></a>Perché i colori sembrano a gradini (color banding)?

È il filtro retrò del gioco, una riduzione dei colori che fa parte del suo aspetto. Puoi disattivarlo nella
pagina [Grafica](Graphics-it#screen) (scheda SCHERMO, filtro retrò: no). Per sfumature scure ancora più morbide, attiva
anche l'**anti-banding** subito sotto.

### <a name="do-the-graphics-settings-affect-the-leaderboard"></a>Le impostazioni grafiche influiscono sulla classifica?

No, e nemmeno sugli obiettivi. Cambiano solo il modo in cui il gioco viene disegnato sul tuo schermo.

### <a name="which-game-versions-are-supported"></a>Quali versioni del gioco sono supportate?

È stata testata con **Buckshot Roulette V2.2.0 (Steam) su Windows**. Un aggiornamento del gioco può romperla. Se
succede, rimuovi la mod (installer → **Rimuovi la mod**, o `uninstall.bat`) o aspetta un aggiornamento della mod, e per favore
[segnalalo](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose).

### <a name="the-game-crashed-or-froze-how-can-i-find-out-why"></a>Il gioco è crashato o si è bloccato. Come scopro perché?

Attiva il **log di debug** nel menu mod e continua a giocare. La mod scrive tutto quello che fa, gli FPS, gli scatti
e le righe di errore del gioco in `mods\buckshot_modmenu.log` nella cartella del gioco, salvato riga per riga, così
non si perde nulla in caso di crash. Conserva fino a 128 MB su molte sessioni. Vedi
[Il log di debug](Troubleshooting-it#the-debug-log).

### <a name="how-do-i-know-the-mod-is-running-and-which-version-i-have"></a>Come capisco se la mod funziona, e quale versione ho?

Guarda in basso a sinistra nel menu principale del gioco. Dalla v1.5.0, la mod aggiunge la sua riga subito dopo la
versione del gioco: `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`. Il secondo numero è la versione
della mod. Anche l'installer mostra quale versione è installata quando lo avvii. La riga cambia solo il testo sul tuo schermo; entrare nelle lobby multigiocatore non ne risente.

### <a name="does-it-work-on-linux-steam-deck-or-mac"></a>Funziona su Linux, Steam Deck o Mac?

Non testato. L'installer e `install.bat` richiedono Windows. Se provi un'installazione manuale con Proton, racconta
com'è andata in [Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).

### <a name="how-do-i-change-the-language"></a>Come cambio la lingua?

Cambiala nelle impostazioni del gioco. La mod la segue automaticamente, anche mentre il gioco è in esecuzione.
Questa wiki è nelle stesse 16 lingue: usa la barra delle lingue in cima alla pagina. Vedi
[Traduzioni](Translations-it).

### <a name="can-i-use-another-key-than-f1"></a>Posso usare un tasto diverso da F1?

Dal menu non ancora. Se te la senti di modificare lo script, cambia `const MENU_KEY := KEY_F1` verso
l'inizio di `mods\buckshot_modmenu.gd` nella cartella del gioco (per esempio in `KEY_F3`; F2 è il tasto
dell'oggetto proprio *colpo in fondo*). Reinstallare, aggiornare o riparare la mod sovrascrive la modifica.

### <a name="where-are-my-settings-and-how-do-i-reset-them"></a>Dove sono le mie impostazioni, e come le ripristino?

In `%APPDATA%\Godot\app_userdata\Buckshot Roulette\buckshot_modmenu.cfg`. Chiudi il gioco ed elimina il
file per tornare ai valori predefiniti (solo il promemoria attivo, grafica come l'originale). Solo per la grafica,
fai clic su **[ RIPRISTINA ]** nella pagina della grafica; ripristina tutte e tre le schede.

### <a name="does-it-work-together-with-other-mods"></a>Funziona insieme ad altre mod?

Se anche un'altra mod usa `override.cfg`, entrambe devono stare nello stesso file. L'installer e `install.bat` salvano
un `override.cfg` esistente come `override.cfg.bak`. Rimetti a mano le righe `[autoload]` dell'altra mod, vedi
[Installazione manuale](Installation-it#manual-installation).

### <a name="what-does-it-cost"></a>Quanto costa?

Niente. La mod è gratuita e open source con
[licenza MIT](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/LICENSE).

---

La tua domanda non c'è? [Chiedi in Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
