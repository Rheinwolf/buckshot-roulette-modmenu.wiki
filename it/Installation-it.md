<!-- translation: Installation e4a43054fb9698ad -->
<!-- languages -->
[English](Installation) · [Eesti](Installation-et) · [Русский](Installation-ru) · [Español (Latinoamérica)](Installation-es-419) · [Español (España)](Installation-es) · [Français](Installation-fr) · **Italiano** · [日本語](Installation-ja) · [한국어](Installation-ko) · [Polski](Installation-pl) · [Português](Installation-pt) · [Deutsch](Installation-de) · [Türkçe](Installation-tr) · [Українська](Installation-uk) · [简体中文](Installation-zh-Hans) · [繁體中文](Installation-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Questa pagina è stata tradotta dall'inglese con l'aiuto dell'IA. La versione principale è quella [in inglese](Installation): se differiscono, vale l'inglese. Le correzioni sono benvenute: [come aiutare](Translations-it#help-with-the-translations).

> [!IMPORTANT]
> Usa sempre l'[ultima versione](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest).
> Tutte le versioni precedenti restano su GitHub perché la cronologia sia completa, ma i loro installer hanno
> problemi di sicurezza noti: vedi [Problemi noti delle versioni precedenti](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/it/SECURITY.md#known-problems-in-older-versions).

## <a name="requirements"></a>Requisiti

- Buckshot Roulette, **versione Steam, su Windows** (testato con la V2.2.0).
- La tua copia del gioco. La mod non contiene file del gioco.

## <a name="install-with-the-setup-easiest"></a>Installare con l'installer (il modo più semplice)

1. Scarica `buckshot-roulette-modmenu-vX.Y.Z-setup.exe` dall'
   [ultima versione](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) e avvialo.
2. L'installer trova il gioco da solo, anche in altre librerie Steam. Se mostra «Buckshot Roulette non è stato
   trovato automaticamente.», fai clic su **Cambia...** e scegli `Buckshot Roulette.exe` nella cartella del gioco.
   Per trovare la cartella: in Steam, clic destro su Buckshot Roulette → **Gestisci** → **Sfoglia file locali**.
3. Fai clic su **Installa**. Quando dice «Fatto!», fai clic su **Avvia il gioco** (o avvialo da Steam) e premi
   **F1**. Puoi chiudere subito l'installer, non deve restare aperto.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup.png" width="49%" alt="L'installer ha trovato il gioco ed è pronto per l'installazione">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-done.png" width="49%" alt="L'installer ha finito: avvia il gioco e premi F1">
</p>

In basso a sinistra nel menu principale del gioco, la versione del gioco è ora seguita da
`- VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` (con la versione della mod che hai installato).

L'installer si apre nella lingua in cui giochi (o nella lingua di Windows, se non hai ancora avviato
il gioco). Il pulsante con il globo in alto a destra passa da una all'altra delle 16 lingue.

L'installer funziona anche con la tastiera: **Tab** passa da un pulsante all'altro, **Invio** avvia l'azione
principale ed **Esc** chiude la finestra.

### <a name="windows-protected-your-pc"></a>«PC protetto da Windows»

L'installer non ha una firma digitale, quindi Windows SmartScreen può bloccarlo la prima volta. Fai clic su **Ulteriori informazioni**,
poi su **Esegui comunque**. Anche il browser potrebbe chiederti se vuoi conservare il file.

Per essere sicuro che il file sia quello vero, confronta il suo checksum con lo SHA256 nelle
[note di rilascio](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest):

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\buckshot-roulette-modmenu-vX.Y.Z-setup.exe"
```

Il codice sorgente dell'installer è [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs)
nel repository, con i suoi testi in [`setup/Strings.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Strings.cs). Se preferisci non avviare nessun exe, usa lo zip qui sotto.

### <a name="no-write-access-to-the-game-folder"></a>«Nessun accesso in scrittura alla cartella del gioco.»

Steam è spesso installato in `C:\Program Files (x86)`, che richiede i diritti di amministratore. L'installer mostra allora
un pulsante **Esegui come amministratore**: fai clic e conferma la domanda di Windows.

## <a name="install-with-the-zip-installbat"></a>Installare con lo zip (install.bat)

1. Scarica `buckshot-roulette-modmenu-vX.Y.Z.zip` dall'
   [ultima versione](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) ed estrailo.
2. Fai doppio clic su **`install.bat`**. Trova l'installazione di Steam automaticamente, anche in altre librerie
   Steam.
3. Avvia il gioco e premi **F1**.

### <a name="installbat-cant-find-the-game"></a>install.bat non trova il gioco

Avvia l'installer da PowerShell e indica la cartella che contiene `Buckshot Roulette.exe`:

```powershell
.\install.ps1 -GamePath "D:\SteamLibrary\steamapps\common\Buckshot Roulette\Buckshot Roulette_windows"
```

### <a name="installbat-says-no-write-access-to-the-game-folder"></a>install.bat dice «No write access to the game folder»

Fai clic destro su `install.bat` e scegli **Esegui come amministratore**.

## <a name="what-the-installers-change"></a>Cosa cambiano gli installer

L'installer e `install.bat` fanno esattamente la stessa cosa:

| Dove | File | Cos'è |
|---|---|---|
| Cartella del gioco | `mods\buckshot_modmenu.gd` | La mod stessa. |
| Cartella del gioco | `override.cfg` | Dice al gioco di caricare la mod all'avvio. |
| Cartella del gioco | `override.cfg.bak` | Solo se avevi già un `override.cfg`: il tuo vecchio file, ripristinato alla disinstallazione. |
| `%APPDATA%\Godot\app_userdata\Buckshot Roulette` | `buckshot_modmenu.cfg` | Le tue impostazioni della mod, create quando cambi un'opzione. |

Nessun file del gioco viene modificato, non viene scaricato nulla e non viene toccato nient'altro sul tuo PC. Per sicurezza, entrambi
si rifiutano di lavorare se la cartella del gioco, la cartella `mods` o uno di questi file è un collegamento (collegamento simbolico,
giunzione o collegamento fisico), e tengono aperte le cartelle mentre lavorano, così non possono mai essere deviati
per scrivere altrove.

## <a name="update"></a>Aggiornare

Scarica l'installer più recente e avvialo: mostra la versione che hai e propone **Aggiorna alla X.Y.Z**.
Oppure scarica il nuovo zip e avvia di nuovo `install.bat`. In entrambi i casi viene sostituito solo il file della mod e le tue
impostazioni restano.

## <a name="uninstall"></a>Disinstallare

Avvia l'installer e fai clic su **Rimuovi la mod**, poi su **Sì, rimuovila**. Oppure fai doppio clic su **`uninstall.bat`** dallo
zip. Entrambi rimuovono `override.cfg` (solo se è stato scritto da questa mod), ripristinano un
`override.cfg` salvato ed eliminano il file della mod, le tue impostazioni della mod e il log di debug.

A mano: chiudi il gioco ed elimina `override.cfg` e `mods\buckshot_modmenu.gd` nella cartella del gioco.

## <a name="manual-installation"></a>Installazione manuale

1. Nella cartella del gioco (dove si trova `Buckshot Roulette.exe`), crea una cartella `mods` e copiaci dentro
   `mods/buckshot_modmenu.gd`.
2. Accanto all'exe, crea un file `override.cfg` (UTF-8 senza BOM). Il percorso deve essere **assoluto** e usare
   barre `/`:

   ```ini
   [autoload]

   BuckshotModMenu="C:/Program Files (x86)/Steam/steamapps/common/Buckshot Roulette/Buckshot Roulette_windows/mods/buckshot_modmenu.gd"
   ```

Se hai già un `override.cfg` di un'altra mod, aggiungi la riga `BuckshotModMenu=...` alla sua
sezione `[autoload]` invece di sostituire il file.

Sei ancora bloccato? Vedi [Risoluzione dei problemi](Troubleshooting-it) oppure
[chiedi in Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
