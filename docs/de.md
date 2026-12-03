# SeeClap Media Server — herunterladen und installieren

SeeClap Media Server bringt **Ihre eigenen Videos** (Filme, Serien, Familienvideos) und Ihre Sender
auf alle Ihre Fernseher und Smartphones, in der SeeClap-App. Er wird auf einem Computer zu Hause,
einem Raspberry Pi oder einem NAS installiert und erledigt alles von selbst: Er erkennt Ihre Videos,
sortiert sie und zeigt sie Ihren Geräten.

Auf dem Computer heißt die App **SeeClap Media Server**. Sie brauchen ein SeeClap-Konto (dasselbe wie in
der SeeClap-App auf Ihrem Fernseher oder Smartphone).

## 1. Herunterladen

Nehmen Sie die Datei, die zu Ihrem Computer passt, aus der neuesten Version:
**https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest**

| Ihr Computer | Die passende Datei |
|---|---|
| Mac mit Apple-Chip oder Intel (macOS 12 oder neuer) | `SeeClap-Media-Server-mac.dmg` |
| Windows-PC mit Windows 10 oder 11 | `SeeClap-Media-Server-windows-setup.exe` |
| Linux-PC: Debian 12 und neuer, Ubuntu 24.04 und neuer, Mint 22 … | `SeeClap-Media-Server-linux-amd64.deb` |
| Dieselben, mit ARM-Prozessor (auch Raspberry Pi mit Bildschirm) | `SeeClap-Media-Server-linux-arm64.deb` |
| Jedes andere Linux (Fedora, Arch, openSUSE, Ubuntu 22.04, Mint 21 …) | `SeeClap-Media-Server-linux-x86_64.AppImage` |
| Dieselben, mit ARM-Prozessor | `SeeClap-Media-Server-linux-arm64.AppImage` |
| Raspberry Pi, NAS, Server ohne Bildschirm | ein einziger Befehl, siehe Teil 5 |

Laden Sie SeeClap Media Server nur hier oder von seeclap.com herunter.

## 2. Auf einem Mac installieren

1. Öffnen Sie die heruntergeladene `.dmg`-Datei.
2. Ziehen Sie **SeeClap Media Server** auf den Ordner **Programme**.
3. Öffnen Sie SeeClap Media Server aus dem Ordner „Programme“ (oder aus dem Launchpad).
4. Melden Sie sich mit Ihrem SeeClap-Konto an. Danach führt Sie ein Assistent Schritt für Schritt.

Der Mac fragt Sie vielleicht, ob SeeClap Media Server **Geräte im lokalen Netzwerk finden** darf:
Antworten Sie mit **„Erlauben“**. Nur so können Ihre Fernseher Ihren Mac finden.

## 3. Unter Windows installieren

1. Doppelklicken Sie auf `SeeClap-Media-Server-windows-setup.exe`.
2. Windows zeigt vielleicht einen blauen Bildschirm **„Der Computer wurde durch Windows geschützt“**.
   Das ist normal: SeeClap ist ein kleines, unabhängiges Studio, und Windows kennt diese App noch nicht.
   Klicken Sie auf **„Weitere Informationen“** und dann auf **„Trotzdem ausführen“**.
3. Die Installation dauert etwa eine Minute und fragt nichts ab. SeeClap Media Server öffnet sich von selbst.
4. Melden Sie sich mit Ihrem SeeClap-Konto an. Danach führt Sie ein Assistent Schritt für Schritt.

Windows fragt anschließend, ob SeeClap Media Server **auf öffentliche und private Netzwerke zugreifen** darf:
Klicken Sie auf **„Zugriff zulassen“**. Falls Sie auf „Abbrechen“ geklickt haben, sagt Ihnen SeeClap
Media Server das und hilft Ihnen, es zu korrigieren: Windows fragt dann nach Ihrer Zustimmung („Ja“)
oder, bei einem Konto ohne Administratorrechte, nach dem Kennwort eines Administrators.

SeeClap Media Server finden Sie danach auf dem Desktop, im Startmenü und mit seinem Symbol neben der
Uhr (manchmal unter dem kleinen Pfeil **^**).

## 4. Unter Linux installieren

**Mit der `.deb`-Datei** (Debian, Ubuntu, Mint):

1. Doppelklicken Sie auf die `.deb`-Datei: Ihre Software-Verwaltung („Ubuntu Software“, „Software“)
   bietet an, sie zu installieren. Oder in einem Terminal, im Ordner der Datei:
   ```
   sudo apt install ./SeeClap-Media-Server-linux-*.deb
   ```
2. Öffnen Sie **SeeClap Media Server** aus der Liste Ihrer Anwendungen.
3. Melden Sie sich mit Ihrem SeeClap-Konto an. Danach führt Sie ein Assistent Schritt für Schritt.

Unter GNOME erscheint das Symbol neben der Uhr nur mit der Erweiterung „AppIndicator“ (Ubuntu
hat sie schon).

**Mit der AppImage** (alle anderen Linux-Systeme):

1. Klicken Sie mit der rechten Maustaste auf die `.AppImage`-Datei → **Eigenschaften** → setzen Sie das Häkchen bei **„Datei als Programm ausführen“**. Oder in einem Terminal:
   ```
   chmod +x SeeClap-Media-Server-linux-*.AppImage
   ```
2. Doppelklicken Sie darauf. SeeClap Media Server installiert sich in Ihrem persönlichen Ordner und
   fügt sich der Liste Ihrer Anwendungen hinzu.
3. Melden Sie sich mit Ihrem SeeClap-Konto an.

## 5. Raspberry Pi, NAS, Server ohne Bildschirm

Ein einziger Befehl, im Terminal des Geräts (ersetzen Sie die Adresse durch die Ihres
SeeClap-Kontos):

```
curl -fsSL https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest/download/install.sh | sudo sh -s -- --email sie@beispiel.de
```

Er installiert den Server, startet ihn zusammen mit dem Gerät und zeigt einen Link `seeclap://…` an.
Fügen Sie diesen Link in SeeClap Media Server auf Ihrem Computer ein (unter „Ihre Server“)
oder öffnen Sie ihn auf Ihrem Smartphone: Der Server ist dann mit Ihrem Konto verbunden. Schritt-für-Schritt-
Anleitungen für jedes NAS finden Sie unter **https://seeclap.com/de/media-server/docs**.

## 6. Die Updates

- **Mac und Windows**: Sie müssen nichts tun. SeeClap Media Server lädt die neue Version von selbst herunter
  und installiert sie, wenn Sie sein Fenster schließen. Ihre Fernseher finden den Server einige Sekunden später wieder.
- **Linux (.deb)**: Laden Sie die neue `.deb`-Datei herunter und installieren Sie sie über die alte; öffnen Sie danach SeeClap Media Server wieder: Der Server startet mit ihm.
- **Linux (AppImage)**: Laden Sie die neue AppImage herunter, machen Sie sie wie bei der Installation ausführbar und öffnen Sie sie; sie ersetzt die alte Version von selbst.
- **Raspberry Pi, NAS**: Führen Sie denselben Befehl noch einmal aus; er aktualisiert, ohne etwas zu löschen.

## 7. Deinstallieren

Ihre Videos werden **nie** gelöscht. Die Bibliothek und Ihre Einstellungen bleiben erhalten: Wenn Sie
neu installieren, ist alles noch da.

- **Mac**: in der App **Einstellungen**, ganz unten: **Entfernen…**. Der Server hält an, startet
  nicht mehr mit dem Mac, und die App kommt in den Papierkorb.
- **Windows**: Einstellungen → Apps → Installierte Apps → SeeClap Media Server → „…“ →
  **Deinstallieren**.
- **Linux (.deb)**: `sudo apt remove seeclap-server-desktop`.
- **Linux (AppImage)**: Führen Sie in einem Terminal `./SeeClap-Media-Server-linux-x86_64.AppImage --uninstall` (der genaue Name Ihrer Datei: `arm64` statt `x86_64` auf einem ARM-Computer) aus und löschen Sie dann die Datei.
- **Raspberry Pi, NAS**: derselbe Befehl, gefolgt von `--uninstall`.

## 8. Brauchen Sie Hilfe?

- Die vollständige Anleitung, mit Bildern: **https://seeclap.com/de/media-server/docs**
- Schreiben Sie uns: **https://seeclap.com/de/contact-us**
