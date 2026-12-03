# SeeClap Media Server — télécharger et installer

SeeClap Media Server met **vos propres vidéos** (films, séries, vidéos de famille) et vos chaînes sur
toutes vos télés et vos téléphones, dans l'app SeeClap. Il s'installe sur un ordinateur de la maison,
un Raspberry Pi ou un NAS, et il fait tout seul : il reconnaît vos vidéos, les range et les montre à
vos appareils.

Sur l'ordinateur, l'app s'appelle **SeeClap Media Server**. Il vous faut un compte SeeClap (le même que
dans l'app SeeClap de votre télé ou de votre téléphone).

## 1. Télécharger

Prenez le fichier qui correspond à votre ordinateur, dans la dernière version :
**https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest**

| Votre ordinateur | Le fichier à prendre |
|---|---|
| Mac, avec puce Apple ou Intel (macOS 12 ou plus récent) | `SeeClap-Media-Server-mac.dmg` |
| PC Windows 10 ou 11 | `SeeClap-Media-Server-windows-setup.exe` |
| PC Linux : Debian 12 et plus, Ubuntu 24.04 et plus, Mint 22… | `SeeClap-Media-Server-linux-amd64.deb` |
| Les mêmes, sur processeur ARM (dont le Raspberry Pi avec écran) | `SeeClap-Media-Server-linux-arm64.deb` |
| Tout autre Linux (Fedora, Arch, openSUSE, Ubuntu 22.04, Mint 21…) | `SeeClap-Media-Server-linux-x86_64.AppImage` |
| Les mêmes, sur processeur ARM | `SeeClap-Media-Server-linux-arm64.AppImage` |
| Raspberry Pi, NAS, serveur sans écran | une seule commande, voir la partie 5 |

Ne téléchargez SeeClap Media Server qu'ici ou depuis seeclap.com.

## 2. Installer sur un Mac

1. Ouvrez le fichier `.dmg` téléchargé.
2. Faites glisser **SeeClap Media Server** sur le dossier **Applications**.
3. Ouvrez SeeClap Media Server depuis le dossier Applications (ou le Launchpad).
4. Connectez-vous avec votre compte SeeClap. Un guide vous accompagne ensuite, pas à pas.

Le Mac peut vous demander d'autoriser SeeClap Media Server à **trouver des appareils sur le réseau
local** : répondez **« Autoriser »**. C'est ce qui permet à vos télés de trouver votre Mac.

## 3. Installer sur Windows

1. Double-cliquez sur `SeeClap-Media-Server-windows-setup.exe`.
2. Windows affiche peut-être un écran bleu **« Windows a protégé votre ordinateur »**. C'est normal :
   SeeClap est un petit studio indépendant, et Windows ne connaît pas encore cette app.
   Cliquez sur **« Informations complémentaires »**, puis sur **« Exécuter quand même »**.
3. L'installation dure environ une minute, sans rien vous demander. SeeClap Media Server s'ouvre tout seul.
4. Connectez-vous avec votre compte SeeClap. Un guide vous accompagne ensuite, pas à pas.

Windows demande ensuite si SeeClap Media Server peut **accéder aux réseaux publics et privés** :
cliquez sur **« Autoriser »**. Si vous avez cliqué sur « Annuler », SeeClap Media Server vous le dit et
vous aide à corriger : Windows demande alors votre accord (« Oui ») ou, sur un compte sans droits
d'administrateur, le mot de passe d'un administrateur.

SeeClap Media Server se trouve ensuite sur le bureau, dans le menu Démarrer, et son icône près de
l'horloge (parfois sous la petite flèche **^**).

## 4. Installer sur Linux

**Avec le fichier `.deb`** (Debian, Ubuntu, Mint) :

1. Double-cliquez sur le fichier `.deb` : votre logithèque (« Logiciels », « Software ») propose de
   l'installer. Ou, dans un terminal, dans le dossier du fichier :
   ```
   sudo apt install ./SeeClap-Media-Server-linux-*.deb
   ```
2. Ouvrez **SeeClap Media Server** depuis la liste de vos applications.
3. Connectez-vous avec votre compte SeeClap. Un guide vous accompagne ensuite, pas à pas.

Sous GNOME, l'icône près de l'horloge n'apparaît qu'avec l'extension « AppIndicator » (Ubuntu
l'a déjà).

**Avec l'AppImage** (tous les autres Linux) :

1. Faites un clic droit sur le fichier `.AppImage` → **Propriétés** → cochez **« Autoriser
   l'exécution du fichier comme un programme »**. Ou, dans un terminal :
   ```
   chmod +x SeeClap-Media-Server-linux-*.AppImage
   ```
2. Double-cliquez dessus. SeeClap Media Server s'installe dans votre dossier personnel et s'ajoute
   à la liste de vos applications.
3. Connectez-vous avec votre compte SeeClap.

## 5. Raspberry Pi, NAS, serveur sans écran

Une seule commande, dans le terminal de la machine (remplacez l'adresse par celle de votre compte
SeeClap) :

```
curl -fsSL https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest/download/install.sh | sudo sh -s -- --email vous@exemple.com
```

Elle installe le serveur, le démarre avec la machine et affiche un lien `seeclap://…`. Collez ce lien
dans SeeClap Media Server sur votre ordinateur (dans « Vos serveurs »), ou ouvrez-le
sur votre téléphone : le serveur est relié à votre compte. Des guides pas à pas, pour chaque NAS,
sont sur **https://seeclap.com/fr/media-server/docs**.

## 6. Les mises à jour

- **Mac et Windows** : rien à faire. SeeClap Media Server télécharge la nouvelle version tout seul et
  l'installe quand vous fermez sa fenêtre. Vos télés retrouvent le serveur quelques secondes après.
- **Linux (.deb)** : téléchargez le nouveau fichier `.deb` et installez-le par-dessus, puis rouvrez SeeClap Media Server : le serveur repart avec lui.
- **Linux (AppImage)** : téléchargez la nouvelle AppImage, rendez-la exécutable comme à l'installation, puis ouvrez-la ; elle remplace l'ancienne
  version toute seule.
- **Raspberry Pi, NAS** : relancez la même commande ; elle met à jour sans rien effacer.

## 7. Désinstaller

Vos vidéos ne sont **jamais** effacées. La bibliothèque et vos réglages sont gardés : si vous
réinstallez, tout est encore là.

- **Mac** : dans l'app, **Réglages**, tout en bas : **Retirer…**. Le serveur s'arrête, ne démarre
  plus avec le Mac, et l'app va dans la Corbeille.
- **Windows** : Paramètres → Applications → Applications installées → SeeClap Media Server → « … » →
  **Désinstaller**.
- **Linux (.deb)** : `sudo apt remove seeclap-server-desktop`.
- **Linux (AppImage)** : dans un terminal, `./SeeClap-Media-Server-linux-x86_64.AppImage --uninstall` (le nom exact de votre fichier : `arm64` à la place de `x86_64` sur un ordinateur ARM), puis supprimez le fichier.
- **Raspberry Pi, NAS** : la même commande, suivie de `--uninstall`.

## 8. Besoin d'aide ?

- Le guide complet, avec des images : **https://seeclap.com/fr/media-server/docs**
- Nous écrire : **https://seeclap.com/fr/contact-us**
