<!-- translation: Troubleshooting 9dc1dd0ead2aa181 -->
<!-- languages -->
[English](Troubleshooting) · [Eesti](Troubleshooting-et) · [Русский](Troubleshooting-ru) · [Español (Latinoamérica)](Troubleshooting-es-419) · [Español (España)](Troubleshooting-es) · [Français](Troubleshooting-fr) · **Italiano** · [日本語](Troubleshooting-ja) · [한국어](Troubleshooting-ko) · [Polski](Troubleshooting-pl) · [Português](Troubleshooting-pt) · [Deutsch](Troubleshooting-de) · [Türkçe](Troubleshooting-tr) · [Українська](Troubleshooting-uk) · [简体中文](Troubleshooting-zh-Hans) · [繁體中文](Troubleshooting-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Questa pagina è stata tradotta dall'inglese con l'aiuto dell'IA. La versione principale è quella [in inglese](Troubleshooting): se differiscono, vale l'inglese. Le correzioni sono benvenute: [come aiutare](Translations-it#help-with-the-translations).

## <a name="is-the-mod-loaded"></a>La mod è caricata?

Guarda in basso a sinistra nel menu principale del gioco. Quando la mod è caricata, lì la versione del gioco è
seguita dalla riga della mod, per esempio `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` (dalla
v1.5.0). Ti dice anche quale versione della mod hai. Se la riga manca, il gioco non ha caricato la
mod: vedi [F1 non fa niente](#f1-does-nothing).

## <a name="checking-the-game-log"></a>Controllare il log del gioco

Molti problemi si possono circoscrivere con il log del gioco:

1. **Chiudi il gioco.** Il log viene scritto per intero solo quando il gioco si chiude.
2. Apri `%APPDATA%\Godot\app_userdata\Buckshot Roulette\logs\godot.log` (incolla il percorso nella
   barra degli indirizzi di Esplora file).
3. Cerca `[ModMenu]`.

Se vedi una riga come `[ModMenu] vX.Y.Z loaded - F1 = mod menu (language: IT)`, la mod funziona.
Se non c'è nessuna riga `[ModMenu]`, il gioco non ha caricato la mod. Se hai cambiato le impostazioni grafiche,
una seconda riga come `[ModMenu] graphics: res=native ss=off limit=2x upscale=bilinear msaa=2 ...` le elenca.
Mentre il limite di rendering beta è attivo, compare anche `[ModMenu] graphics: beta render on`.

> [!WARNING]
> Il log può contenere il tuo **nome Steam e il tuo ID Steam**. Se lo pubblichi da qualche parte, copia solo le
> righe `[ModMenu]` e le righe di errore, e togli tutto ciò che è personale.

## <a name="the-debug-log"></a>Il log di debug

Per i problemi difficili da prendere (crash, blocchi, scatti, qualcosa che succede solo ogni tanto),
attiva il **log di debug** nel menu mod. Da quel momento la mod scrive in
`mods\buckshot_modmenu.log` nella cartella del gioco, anche nelle sessioni successive, finché non lo disattivi.
Ogni riga ha un orario e viene salvata subito, così non si perde nulla quando il gioco crasha o si blocca.

Contiene:

- righe `=== start` e `=== end` attorno a ogni sessione. Un inizio senza fine significa che il gioco è crashato,
  si è bloccato o è stato chiuso a forza. La sessione successiva lo dice allora nelle sue prime righe.
- Il tuo sistema: versione di Windows, CPU, scheda grafica, la versione del driver (letta solo all'avvio del gioco,
  perché Windows ci mette qualche secondo a fornirla), la texture più grande che la tua scheda consente, la dimensione dello schermo
  e della finestra, e tutte le impostazioni della mod e della grafica.
- Tutto quello che fa la mod (`[mod]`), il menu e la finestra (`[ui]`), e quello che tutti al tavolo vedono
  comunque (`[game]`: ogni nuovo caricamento con i suoi numeri, ogni colpo sparato o espulso). L'ordine nascosto compare solo
  mentre *ordine dei colpi* o *il banco sa tutto* è attivo, quando la partita comunque non conta più.
- FPS, risoluzione 3D, memoria video e scatti ogni 10 secondi (`[perf]`), e ogni momento in cui il gioco
  è rimasto fermo per un secondo o più.
- Le righe di errore del log del gioco della tua ultima sessione di gioco (`[engine]`), con le ripetizioni contate.
  Gli altri avvii dell'exe del gioco nel frattempo (per esempio test della mod o strumenti) vengono saltati, così i loro errori
  non compaiono mai come tuoi.

Il log conserva fino a 128 MB: a 64 MB, `buckshot_modmenu.log` diventa `buckshot_modmenu.old.log`
(sostituendo quello più vecchio) e inizia un nuovo file. Gli ID Steam e il tuo nome utente di Windows vengono mascherati, così
puoi pubblicarne parti in una issue. Il nome diventa `<user>` ovunque sia il nome di una cartella in un percorso, anche
fuori da `C:\Users` (per esempio `D:\<user>\SteamLibrary`). Se la cartella del gioco non è scrivibile, il log va accanto alle impostazioni
(`%APPDATA%\Godot\app_userdata\Buckshot Roulette`) e la mod te lo dice.

## <a name="f1-does-nothing"></a>F1 non fa niente

- Se il menu principale non mostra `MOD MENU LOADED` accanto alla versione del gioco, la mod non è stata caricata affatto.
  I punti qui sotto aiutano.
- **Riavvia il gioco** se era aperto mentre installavi la mod.
- Controlla che la cartella del gioco contenga `override.cfg` e `mods\buckshot_modmenu.gd`. Se non è così, avvia di nuovo
  l'installer (propone allora **Ripara**) o `install.bat` e leggi i suoi messaggi.
- **Hai spostato il gioco** su un altro disco o in un'altra libreria di Steam? `override.cfg` contiene il
  percorso completo del file della mod e indica ancora la vecchia cartella. Avvia di nuovo l'installer (dalla
  v1.8.0 se ne accorge e propone **Ripara**) o `install.bat`.
- Se `override.cfg` esiste ma non nomina `BuckshotModMenu`, un'altra mod o uno strumento l'ha sostituito. Avvia di nuovo
  l'installer o `install.bat`, oppure aggiungi la riga a mano ([Installazione manuale](Installation-it#manual-installation)).
- Cerca righe `[ModMenu]` nel [log del gioco](#checking-the-game-log).
- In multigiocatore il menu è disattivato apposta. F1 mostra allora solo `IL MENU MOD È DISATTIVATO IN MULTIGIOCATORE`.

## <a name="windows-says-windows-protected-your-pc"></a>Windows dice «PC protetto da Windows»

L'installer non ha una firma digitale, quindi SmartScreen lo blocca la prima volta. Fai clic su **Ulteriori informazioni**, poi su
**Esegui comunque**. Per controllare che il file sia quello vero, confronta il suo checksum SHA256 con le note di
rilascio, vedi [Installazione](Installation-it#windows-protected-your-pc). Oppure usa invece lo zip con `install.bat`.

## <a name="the-setup-says-buckshot-roulette-was-not-found-automatically"></a>L'installer dice «Buckshot Roulette non è stato trovato automaticamente.»

Fai clic su **Cambia...** e scegli `Buckshot Roulette.exe` nella cartella del gioco. In Steam: clic destro sul gioco,
poi **Gestisci** → **Sfoglia file locali**. Con `install.bat`, indica la cartella a mano, vedi
[Installazione](Installation-it#installbat-cant-find-the-game).

## <a name="no-write-access-to-the-game-folder"></a>«Nessun accesso in scrittura alla cartella del gioco.»

Steam in `C:\Program Files (x86)` richiede i diritti di amministratore. Nell'installer, fai clic su
**Esegui come amministratore**. Con lo zip, fai clic destro su `install.bat` e scegli **Esegui come amministratore**.

## <a name="the-installer-says--is-a-link"></a>L'installer dice «... è un collegamento»

La cartella del gioco, la sua cartella `mods`, `override.cfg` o un altro file che l'installer toccherebbe è un collegamento
simbolico, una giunzione o un collegamento fisico (per esempio creato da uno strumento che sposta i giochi su un altro disco). Per sicurezza,
l'installer e `install.bat` non scrivono mai attraverso i collegamenti, perché un collegamento potrebbe puntare ovunque sul tuo PC.
Sostituisci il collegamento con la cartella o il file vero (o indica all'installer la vera cartella del gioco) e riprova.

Un collegamento in una cartella *sopra* la cartella del gioco va bene: gli installer scrivono allora il percorso reale
della cartella del gioco in `override.cfg`.

## <a name="the-setup-says-version--is-installed-newer-than-this-setup"></a>L'installer dice «È installata la versione ..., più recente di questo installer»

Hai avviato un installer più vecchio. Scarica quello più recente dall'
[ultima versione](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest). Se vuoi davvero
la versione più vecchia, fai clic su **Installa comunque la ...**; le tue impostazioni restano.

## <a name="the-setup-is-in-the-wrong-language"></a>L'installer è nella lingua sbagliata

L'installer si apre nella lingua impostata nel gioco, o nella lingua di Windows se non hai ancora avviato il
gioco. Fai clic sul pulsante con il globo in alto a destra nella finestra per sceglierne un'altra. L'installer
non ricorda la scelta e non cambia nulla nel gioco.

## <a name="the-shell-display-doesnt-show-up"></a>L'indicatore dei colpi non compare

L'indicatore compare solo durante una **partita in singolo**. La riga della classifica c'è sempre. I
numeri dei colpi e la fila dei colpi compaiono solo quando il promemoria o *ordine dei colpi* è attivo; allora restano
per tutta la partita (`VERI 0 A SALVE 0` tra due caricamenti). Apri il menu con F1 e controlla le opzioni.

Si trova in alto a sinistra, a meno che tu non l'abbia spostato: controlla **Indicatore colpi** nella scheda SCHERMO della pagina
[Grafica](Graphics-it#screen).

## <a name="a-shell-i-saw-with-the-burner-phone-or-magnifier-stays-gray"></a>Un colpo visto con il telefono usa e getta o la lente d'ingrandimento resta grigio

La mod riconosce il telefono dal testo che il gioco mostra e la lente dall'animazione del giocatore. Un
aggiornamento del gioco può cambiare entrambe le cose. Controlla il [log del gioco](#checking-the-game-log): la riga
`[ModMenu] single-player detected (... phone/magnifier tracking: true)` significa che la mod li ha trovati entrambi, e
ogni rivelazione aggiunge una riga come `[ModMenu] burner phone showed shell 4` o
`[ModMenu] magnifier showed shell 1`. Se dice `false` o mancano le righe delle rivelazioni,
per favore [segnalalo](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose) con la tua
versione del gioco e la tua lingua.

## <a name="the-leaderboard-line-says-no-but-i-turned-the-cheats-off"></a>La riga della classifica dice NO, ma ho disattivato i trucchi

È voluto. Non appena un trucco o una mod è stato attivo durante una partita, quella partita resta segnata, anche se lo disattivi
di nuovo: niente classifica, niente obiettivi. La tua partita successiva parte pulita.

## <a name="i-dont-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>Non mi escono più la lente d'ingrandimento né il telefono usa e getta

È voluto finché il trucco *ordine dei colpi* è attivo: conosci comunque ogni colpo. Vedi
[Lente d'ingrandimento e telefono usa e getta](Cheats-and-mods-it#magnifying-glass-and-burner-phone).

## <a name="a--use--button-says-only-on-your-turn-or-not-possible-now"></a>Un pulsante [ USA ] dice «SOLO NEL TUO TURNO» o «ORA NON POSSIBILE»

**Ricarica vite**, **banco a 1 vita** e **inverti il colpo in canna** funzionano solo in una partita in singolo, nel
tuo turno, quando c'è qualcosa da fare (per esempio non con le vite piene, o quando al banco resta solo 1
vita).

## <a name="cheats-inactive-no-leaderboard-protection"></a>«TRUCCHI INATTIVI (MANCA LA PROTEZIONE)»

Nell'indicatore dei colpi compare come `TRUCCHI OFF: MANCA LA PROTEZIONE CLASSIFICA`. La mod non ha trovato un modo
sicuro per bloccare l'invio del punteggio o gli obiettivi di Steam, per esempio perché un aggiornamento del gioco ha cambiato
qualcosa. Per proteggere entrambe le cose, trucchi e mod restano inattivi in quella partita. Il promemoria funziona comunque. Per favore [segnalalo](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)
con la tua versione del gioco.

## <a name="the-game-looks-different"></a>Il gioco ha un aspetto diverso

Qualcosa nella pagina [Grafica](Graphics-it) è cambiato. Apri il menu con F1: la riga **Grafica** dice allora
`PERSONALIZZATO` invece di `ORIGINALE`. Aprila: una stella (\*) accanto al nome di una scheda mostra quali schede hanno impostazioni
cambiate. Fai clic su **[ RIPRISTINA ]** per tornare all'aspetto originale del gioco su tutte le schede.

Troppo scuro o troppo chiaro? Controlla la **luminosità** nella scheda SCHERMO; 100 % è l'originale.

Se usavi la **grafica nitida** nelle versioni dalla v0.9.9 alla v1.0.5, la mod l'ha trasferita alla risoluzione 3D **Nativa**.

## <a name="the-game-runs-slowly-or-stutters"></a>Il gioco è lento o scatta

Impostazioni grafiche più alte costano prestazioni, e il gioco stesso è già impegnativo in alcune stanze.

1. Attiva **Mostra FPS** nella pagina della grafica per vedere la frequenza dei fotogrammi.
2. Se il **limite di rendering** è sopra 2x, riportalo prima a 2x. La beta è estremamente impegnativa.
3. Poi abbassa la **risoluzione 3D** (per esempio 720p o 1080p con FSR 1.0), poi l'**MSAA**.
4. Nella scheda DETTAGLI, riporta la **risoluzione ombre** a 4096 e il **filtro ombre** su basso.
5. FXAA e nitidezza non costano quasi nulla e rendono comunque i bordi più puliti.
6. Controlla che il **limite FPS** nella scheda SCHERMO sia disattivato o sopra la frequenza dei fotogrammi che vuoi.
7. **[ RIPRISTINA ]** ti restituisce le prestazioni originali del gioco.

## <a name="the-picture-tears-or-the-frame-rate-stays-at-60"></a>L'immagine si strappa, o la frequenza dei fotogrammi resta a 60

Entrambe le cose dipendono dalle impostazioni **VSync** e **limite FPS** nella scheda SCHERMO della pagina [Grafica](Graphics-it#screen).

- **Tearing** (un taglio orizzontale nell'immagine quando la telecamera si muove): imposta il VSync su **Sì**, o su
  **Veloce** se il tuo driver grafico lo supporta.
- **Frequenza dei fotogrammi bloccata a quella del monitor** (per esempio 60): è il VSync su **Sì**, come nell'originale.
  Impostalo su **No** o **Veloce** per avere più FPS. Se la frequenza dei fotogrammi resta a un valore più basso, controlla il **limite FPS**.
- **Veloce** si comporta come **Sì** quando il driver grafico non lo supporta.

## <a name="the-game-froze-after-i-changed-a-graphics-setting"></a>Il gioco si è bloccato dopo che ho cambiato un'impostazione grafica

Molto probabilmente la memoria grafica è finita, di solito con il [limite di rendering beta](Graphics-it#beta-render-limit)
(4x, 8x o 16x) insieme a MSAA o TAA. Il gioco non può intercettarlo e smette di rispondere.

1. Premi **Ctrl+Alt+Canc**, apri **Gestione attività** e chiudi Buckshot Roulette da lì.
2. Avvia di nuovo il gioco. Se la beta era attiva, la mod torna da sola al limite di rendering 2x e mostra
   `LIMITE DI RENDERING TORNATO A 2X: L'ULTIMA PARTITA NON SI È CHIUSA BENE`. Tutte le altre impostazioni restano.
3. Prima di riprovare la beta, **disattiva MSAA e TAA**, e prova prima una risoluzione 3D più bassa o 4x.

## <a name="render-limit-back-to-2x-the-last-game-did-not-end-cleanly"></a>«LIMITE DI RENDERING TORNATO A 2X: L'ULTIMA PARTITA NON SI È CHIUSA BENE»

Il gioco è stato chiuso o è crashato mentre il limite di rendering beta era attivo, quindi la mod l'ha riportato a 2x per
sicurezza. Tutto il resto rimane come l'hai impostato. Puoi riattivare la beta nella pagina [Grafica](Graphics-it).
Se continua a succedere, vedi [la sezione qui sopra](#the-game-froze-after-i-changed-a-graphics-setting).

## <a name="the-mod-shows-the-wrong-language"></a>La mod mostra la lingua sbagliata

La mod usa la lingua impostata nelle impostazioni del gioco. Cambiala lì e la mod la segue subito.
Se un testo nella tua lingua suona male, vedi [Traduzioni](Translations-it).

## <a name="the-mod-stopped-working-after-a-game-update"></a>La mod ha smesso di funzionare dopo un aggiornamento del gioco

Rimuovi la mod per giocare senza (installer → **Rimuovi la mod**, o `uninstall.bat`), e per favore
[apri una issue](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose) con la nuova
versione del gioco.

---

Sei ancora bloccato? [Chiedi in Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)
e indica la versione della mod, la versione del gioco e le righe `[ModMenu]` del log.
