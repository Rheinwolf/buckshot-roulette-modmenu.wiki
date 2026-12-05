<!-- translation: Using-the-mod f74393963df0efd9 -->
<!-- languages -->
[English](Using-the-mod) · [Eesti](Using-the-mod-et) · [Русский](Using-the-mod-ru) · [Español (Latinoamérica)](Using-the-mod-es-419) · [Español (España)](Using-the-mod-es) · [Français](Using-the-mod-fr) · **Italiano** · [日本語](Using-the-mod-ja) · [한국어](Using-the-mod-ko) · [Polski](Using-the-mod-pl) · [Português](Using-the-mod-pt) · [Deutsch](Using-the-mod-de) · [Türkçe](Using-the-mod-tr) · [Українська](Using-the-mod-uk) · [简体中文](Using-the-mod-zh-Hans) · [繁體中文](Using-the-mod-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Questa pagina è stata tradotta dall'inglese con l'aiuto dell'IA. La versione principale è quella [in inglese](Using-the-mod): se differiscono, vale l'inglese. Le correzioni sono benvenute: [come aiutare](Translations-it#help-with-the-translations).

## <a name="opening-the-menu"></a>Aprire il menu

Nel menu principale del gioco, la riga in basso a sinistra mostra che la mod è caricata e quale versione
hai, subito dopo la versione del gioco: `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`.

Premi **F1** per aprire e chiudere il menu. La prima volta in ogni sessione di gioco parte una breve introduzione: un clic
mostra tutto il testo, il clic successivo apre il menu.

**Esc** torna indietro: da una pagina alla pagina principale, e dalla pagina principale esce dal menu.
Backspace e i tasti Start e B di un controller fanno lo stesso, come nel menu del gioco stesso. Finché il menu
è aperto, tenere premuto Esc non può farti uscire dalla partita per sbaglio.

Mentre il menu è aperto, il gioco non riceve nessun comando. Fai clic su un'opzione per attivarla o disattivarla.

**F2** usa nel tuo turno l'oggetto proprio [*colpo in fondo*](Cheats-and-mods-it#custom-item-shell-to-the-back),
se è attivo. Altrimenti F2 resta al gioco.

![Menu mod](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/menu.png)

## <a name="options"></a>Opzioni

| Opzione | Predefinito | Cosa fa | Classifica e obiettivi |
|---|---|---|---|
| **Promemoria** | **sì** | Mostra quanti colpi veri e a salve restano, più una fila con un colpo per sparo. I colpi che hai visto con il telefono usa e getta o con la lente d'ingrandimento sono colorati. | restano aperti |
| **Indicatore grande** | no | Raddoppia la dimensione dell'indicatore dei colpi. | nessun effetto |
| **Log di debug** | no | Scrive cosa fa la mod, gli FPS, gli scatti e gli errori in `mods\buckshot_modmenu.log` nella cartella del gioco, riga per riga mentre succede (al massimo 128 MB). Vedi [Risoluzione dei problemi](Troubleshooting-it#the-debug-log). | nessun effetto |
| **Trucchi** | no | Apre la pagina dei trucchi con quattro schede: l'ordine dei colpi, invulnerabile, ricarica le tue vite, il banco a 1 vita, scegli l'oggetto che peschi, i tuoi oggetti per caricamento, inverti il colpo in canna, danno doppio e manette infinite. Vedi [Trucchi e mod](Cheats-and-mods-it). | bloccati |
| **Mod** | originale | Apre la pagina delle mod con tre schede: *il banco sa tutto* (una partita hardcore), vite, colpi e oggetti per caricamento, il pool di oggetti e l'oggetto proprio *colpo in fondo*. Vedi [Trucchi e mod](Cheats-and-mods-it#mods). | bloccati |
| **Grafica** | originale | Apre la pagina della grafica con tre schede: risoluzione 3D fino a 8K, supersampling, un limite di rendering beta fino a 16x, MSAA, FXAA, TAA, filtri texture, qualità delle ombre, bagliore, il filtro retrò, luminosità, nitidezza, anti-banding, VSync, un limite FPS, e la posizione degli FPS e dell'indicatore dei colpi. Vedi [Grafica](Graphics-it). | nessun effetto |

Le tue impostazioni vengono salvate e restano uguali la prossima volta che avvii il gioco.

**Trucchi**, **Mod** e **Grafica** aprono ciascuno una pagina con schede. Fai clic su una scheda per passarci; una stella (\*)
accanto al nome di una scheda significa che lì è stata cambiata un'impostazione. Un clic porta un'impostazione al valore successivo e un
clic destro a quello precedente. **[ RIPRISTINA ]** riporta tutta la pagina all'originale, **[ INDIETRO ]**
torna alla pagina principale. Tutti i dettagli sono nelle pagine [Trucchi e mod](Cheats-and-mods-it) e
[Grafica](Graphics-it).

## <a name="the-shell-display"></a>L'indicatore dei colpi

Durante una partita in singolo, l'indicatore dei colpi mostra le informazioni della mod. Si trova in alto a sinistra;
puoi spostarlo in un altro angolo o al centro in alto o in basso con **Indicatore colpi** nella scheda SCHERMO
della pagina [Grafica](Graphics-it#screen).

![Indicatore dei colpi](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/hud.png)

- **`VERI 2 A SALVE 3`**: i colpi che restano (promemoria). I numeri restano sullo schermo per tutta
  la partita; tra due caricamenti mostrano `VERI 0 A SALVE 0`.
- **La fila dei colpi**: un colpo per sparo, il primo è in canna (segno giallo).
  - **Contorno grigio**: un colpo che non hai visto.
  - **Rosso / blu**: vero / a salve. Senza *ordine dei colpi*, sono colorati solo i colpi che **tu** hai visto con il telefono usa e getta o
    con la lente d'ingrandimento. Avanzano quando i colpi vengono sparati o espulsi, e un invertitore li
    inverte. I colpi che guarda il banco restano grigi. Dopo il caricamento successivo, tutto torna grigio.
  - Con il trucco **ordine dei colpi**, ogni colpo è colorato: l'ordine esatto.
- Quando l'opzione per daltonici del gioco è attiva, i colpi usano i suoi colori per daltonici (bianco = vero, grigio scuro
  = a salve).
- **`HARDCORE`**: la mod *il banco sa tutto* è attiva: il banco conosce ogni colpo.
- **`DUELLO`**: *il banco sa tutto* e *ordine dei colpi* sono attivi entrambi: un duello ad armi pari.
- **`TRUCCHI`** / **`MOD`**: sono attivi altri trucchi o altre mod.
- **`F2 = COLPO IN FONDO (ANCORA 2)`**: l'oggetto proprio
  [*colpo in fondo*](Cheats-and-mods-it#custom-item-shell-to-the-back) è attivo, con questo numero di usi rimasti
  nel caricamento attuale.
- **`IN CANNA: INVERTITO, SCONOSCIUTO`**: un invertitore ha invertito il colpo in canna. Il promemoria non
  rivela cosa è diventato e mantiene i numeri di prima.
- **`TRUCCHI OFF: MANCA LA PROTEZIONE CLASSIFICA`**: trucchi o mod sono attivi, ma la mod al momento non può bloccare
  in modo sicuro l'invio o gli obiettivi, quindi restano inattivi (vedi sotto).
- **`CLASSIFICA: SÌ / NO`**: se questa partita potrebbe ancora essere inviata alla classifica. Questa riga è
  sempre mostrata durante una partita.

## <a name="leaderboard-and-achievements"></a>Classifica e obiettivi

- Il gioco invia i punteggi solo in **Double or Nothing**, alla fine di una partita.
- Il **promemoria** mostra solo quello che potresti tenere a mente da solo (i numeri che il gioco annuncia,
  meno i colpi che hai visto sparare o espellere, più i colpi che ti hanno mostrato il telefono usa e getta o la lente d'ingrandimento).
  La classifica resta aperta con il promemoria.
- Non appena **un trucco o una mod** è stato attivo durante una partita, anche solo per poco, o è stato usato un pulsante di un trucco, quella partita
  viene segnata: la mod blocca il suo invio e impedisce agli **obiettivi di Steam** del gioco di sbloccarsi finché
  la partita non è finita. Disattivarlo di nuovo non toglie il segno. La partita successiva parte pulita.
- *Il banco sa tutto* rende il gioco più difficile, ma cambia le regole, quindi conta come una mod come le altre.
- Per attivare il primo trucco o la prima mod a metà di una partita pulita, devi **fare clic una seconda volta
  entro 4 secondi**, così non perdi una partita per errore.
- Se la mod non può bloccare in modo sicuro l'invio o gli obiettivi (per esempio dopo un aggiornamento del gioco), trucchi
  e mod restano inattivi in quella partita. Il menu mostra allora
  `QUESTA PARTITA: TRUCCHI INATTIVI (MANCA LA PROTEZIONE)`.
- In **multigiocatore** il menu e tutte le funzioni di gioco sono disattivati. Restano attive solo le impostazioni grafiche che hai scelto,
  perché cambiano solo il modo in cui il gioco viene disegnato sul tuo schermo.
- Le impostazioni grafiche non influiscono mai sulla classifica né sugli obiettivi.

La parte bassa del menu ti dice sempre a che punto sei, per esempio `QUESTA PARTITA: CLASSIFICA POSSIBILE` o
`QUESTA PARTITA: NIENTE CLASSIFICA - UN TRUCCO ERA ATTIVO`. Fuori da una partita mostra cosa succederà nella
**prossima** partita.

## <a name="language"></a>Lingua

La mod segue automaticamente l'impostazione della lingua del gioco. Vedi [Traduzioni](Translations-it).
