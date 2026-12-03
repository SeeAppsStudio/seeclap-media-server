# SeeClap Media Server — scaricare e installare

SeeClap Media Server porta **i tuoi video** (film, serie, video di famiglia) e i tuoi canali su
tutte le tue TV e sui tuoi telefoni, nell'app SeeClap. Si installa su un computer di casa,
su un Raspberry Pi o su un NAS, e fa tutto da solo: riconosce i tuoi video, li mette in ordine e li
mostra ai tuoi dispositivi.

Sul computer l'app si chiama **SeeClap Media Server**. Ti serve un account SeeClap (lo stesso che usi
nell'app SeeClap della tua TV o del tuo telefono).

## 1. Scaricare

Scegli il file adatto al tuo computer, nell'ultima versione:
**https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest**

| Il tuo computer | Il file da scegliere |
|---|---|
| Mac con chip Apple o Intel (macOS 12 o più recente) | `SeeClap-Media-Server-mac.dmg` |
| PC Windows 10 o 11 | `SeeClap-Media-Server-windows-setup.exe` |
| PC Linux: Debian 12 e successive, Ubuntu 24.04 e successive, Mint 22… | `SeeClap-Media-Server-linux-amd64.deb` |
| Gli stessi, con processore ARM (compreso un Raspberry Pi con schermo) | `SeeClap-Media-Server-linux-arm64.deb` |
| Qualsiasi altro Linux (Fedora, Arch, openSUSE, Ubuntu 22.04, Mint 21…) | `SeeClap-Media-Server-linux-x86_64.AppImage` |
| Gli stessi, con processore ARM | `SeeClap-Media-Server-linux-arm64.AppImage` |
| Raspberry Pi, NAS, server senza schermo | un solo comando, vedi la parte 5 |

Scarica SeeClap Media Server solo da qui o da seeclap.com.

## 2. Installare su un Mac

1. Apri il file `.dmg` scaricato.
2. Trascina **SeeClap Media Server** sulla cartella **Applicazioni**.
3. Apri SeeClap Media Server dalla cartella Applicazioni (o dal Launchpad).
4. Accedi con il tuo account SeeClap. Poi una guida ti accompagna, passo dopo passo.

Il Mac potrebbe chiederti di autorizzare SeeClap Media Server a **trovare dispositivi sulla rete
locale**: rispondi **«Consenti»**. È questo che permette alle tue TV di trovare il tuo Mac.

## 3. Installare su Windows

1. Fai doppio clic su `SeeClap-Media-Server-windows-setup.exe`.
2. Windows potrebbe mostrare una schermata blu **«Windows ha protetto il PC»**. È normale:
   SeeClap è un piccolo studio indipendente e Windows non conosce ancora questa app.
   Fai clic su **«Ulteriori informazioni»**, poi su **«Esegui comunque»**.
3. L'installazione dura circa un minuto, senza chiederti nulla. SeeClap Media Server si apre da solo.
4. Accedi con il tuo account SeeClap. Poi una guida ti accompagna, passo dopo passo.

Subito dopo Windows ti chiede se SeeClap Media Server può **accedere alle reti pubbliche e private**:
fai clic su **«Consenti accesso»**. Se hai fatto clic su «Annulla», SeeClap Media Server te lo dice e
ti aiuta a sistemare tutto: Windows ti chiede allora il consenso («Sì») o, su un account senza diritti
di amministratore, la password di un amministratore.

Poi trovi SeeClap Media Server sul desktop, nel menu Start, e la sua icona vicino all'orologio
(a volte sotto la piccola freccia **^**).

## 4. Installare su Linux

**Con il file `.deb`** (Debian, Ubuntu, Mint):

1. Fai doppio clic sul file `.deb`: il tuo gestore di software («Ubuntu Software», «Software») ti propone di
   installarlo. Oppure, in un terminale, nella cartella del file:
   ```
   sudo apt install ./SeeClap-Media-Server-linux-*.deb
   ```
2. Apri **SeeClap Media Server** dall'elenco delle tue applicazioni.
3. Accedi con il tuo account SeeClap. Poi una guida ti accompagna, passo dopo passo.

Con GNOME, l'icona vicino all'orologio compare solo con l'estensione «AppIndicator» (Ubuntu
ce l'ha già).

**Con l'AppImage** (tutti gli altri Linux):

1. Fai clic con il tasto destro sul file `.AppImage` → **Proprietà** → spunta **«Consenti l'esecuzione del file come programma»**. Oppure, in un terminale:
   ```
   chmod +x SeeClap-Media-Server-linux-*.AppImage
   ```
2. Fai doppio clic sul file. SeeClap Media Server si installa nella tua cartella personale e si
   aggiunge all'elenco delle tue applicazioni.
3. Accedi con il tuo account SeeClap.

## 5. Raspberry Pi, NAS, server senza schermo

Un solo comando, nel terminale della macchina (sostituisci l'indirizzo con quello del tuo account
SeeClap):

```
curl -fsSL https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest/download/install.sh | sudo sh -s -- --email tu@esempio.it
```

Installa il server, lo avvia insieme alla macchina e mostra un link `seeclap://…`. Incolla questo link
in SeeClap Media Server sul tuo computer (in «I tuoi server»), oppure aprilo
sul tuo telefono: il server viene collegato al tuo account. Trovi guide passo passo, per ogni NAS,
su **https://seeclap.com/it/media-server/docs**.

## 6. Gli aggiornamenti

- **Mac e Windows**: non devi fare nulla. SeeClap Media Server scarica da solo la nuova versione e
  la installa quando chiudi la sua finestra. Le tue TV ritrovano il server qualche secondo dopo.
- **Linux (.deb)**: scarica il nuovo file `.deb` e installalo sopra quello vecchio, poi riapri SeeClap Media Server: il server riparte con lui.
- **Linux (AppImage)**: scarica la nuova AppImage, rendila eseguibile come all'installazione, poi aprila; sostituisce da sola la versione precedente.
- **Raspberry Pi, NAS**: riesegui lo stesso comando; aggiorna senza cancellare nulla.

## 7. Disinstallare

I tuoi video non vengono **mai** cancellati. La libreria e le tue impostazioni vengono conservate:
se reinstalli, trovi tutto com'era.

- **Mac**: nell'app, **Impostazioni**, in fondo: **Rimuovi…**. Il server si ferma, non parte più
  con il Mac e l'app finisce nel Cestino.
- **Windows**: Impostazioni → App → App installate → SeeClap Media Server → «…» →
  **Disinstalla**.
- **Linux (.deb)**: `sudo apt remove seeclap-server-desktop`.
- **Linux (AppImage)**: in un terminale, esegui `./SeeClap-Media-Server-linux-x86_64.AppImage --uninstall` (il nome esatto del tuo file: `arm64` al posto di `x86_64` su un computer ARM), poi elimina il file.
- **Raspberry Pi, NAS**: lo stesso comando, seguito da `--uninstall`.

## 8. Hai bisogno di aiuto?

- La guida completa, con le immagini: **https://seeclap.com/it/media-server/docs**
- Scrivici: **https://seeclap.com/it/contact-us**
