# SeeClap Media Server — download and install

SeeClap Media Server puts **your own videos** (movies, series, family videos) and your channels on
all your TVs and phones, in the SeeClap app. You install it on a computer at home, a Raspberry Pi
or a NAS, and it does everything by itself: it recognizes your videos, sorts them and shows them to
your devices.

On the computer, the app is called **SeeClap Media Server**. You need a SeeClap account (the same one you
use in the SeeClap app on your TV or your phone).

## 1. Download

Pick the file that matches your computer, in the latest version:
**https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest**

| Your computer | The file to pick |
|---|---|
| Mac with an Apple chip or Intel (macOS 12 or later) | `SeeClap-Media-Server-mac.dmg` |
| Windows 10 or 11 PC | `SeeClap-Media-Server-windows-setup.exe` |
| Linux PC: Debian 12+, Ubuntu 24.04+, Mint 22… | `SeeClap-Media-Server-linux-amd64.deb` |
| The same, on an ARM processor (including a Raspberry Pi with a screen) | `SeeClap-Media-Server-linux-arm64.deb` |
| Any other Linux (Fedora, Arch, openSUSE, Ubuntu 22.04, Mint 21…) | `SeeClap-Media-Server-linux-x86_64.AppImage` |
| The same, on an ARM processor | `SeeClap-Media-Server-linux-arm64.AppImage` |
| Raspberry Pi, NAS, server without a screen | one single command, see part 5 |

Only download SeeClap Media Server from here or from seeclap.com.

## 2. Install on a Mac

1. Open the `.dmg` file you downloaded.
2. Drag **SeeClap Media Server** onto the **Applications** folder.
3. Open SeeClap Media Server from the Applications folder (or from Launchpad).
4. Sign in with your SeeClap account. A guide then walks you through it, step by step.

Your Mac may ask you to let SeeClap Media Server **find and connect to devices on your local network**:
click **"Allow"**. This is what lets your TVs find your Mac.

## 3. Install on Windows

1. Double-click `SeeClap-Media-Server-windows-setup.exe`.
2. Windows may show a blue screen saying **"Windows protected your PC"**. This is normal:
   SeeClap is a small independent studio, and Windows doesn't know this app yet.
   Click **"More info"**, then **"Run anyway"**.
3. The installation takes about a minute and doesn't ask you anything. SeeClap Media Server opens by itself.
4. Sign in with your SeeClap account. A guide then walks you through it, step by step.

Windows then asks whether SeeClap Media Server can **access public and private networks**:
click **"Allow access"**. If you clicked "Cancel", SeeClap Media Server tells you and helps you fix it:
Windows then asks for your approval ("Yes") or, on an account without administrator rights, an
administrator's password.

After that, SeeClap Media Server is on your desktop, in the Start menu, and its icon is near the clock
(sometimes under the little **^** arrow).

## 4. Install on Linux

**With the `.deb` file** (Debian, Ubuntu, Mint):

1. Double-click the `.deb` file: your app store ("Ubuntu Software", "Software") offers to install
   it. Or, in a terminal, in the folder where the file is:
   ```
   sudo apt install ./SeeClap-Media-Server-linux-*.deb
   ```
2. Open **SeeClap Media Server** from your list of applications.
3. Sign in with your SeeClap account. A guide then walks you through it, step by step.

On GNOME, the icon near the clock only appears with the "AppIndicator" extension (Ubuntu
already has it).

**With the AppImage** (all other Linux):

1. Right-click the `.AppImage` file → **Properties** → tick **"Allow executing file as program"** (newer versions: **"Executable as Program"**). Or, in a terminal:
   ```
   chmod +x SeeClap-Media-Server-linux-*.AppImage
   ```
2. Double-click it. SeeClap Media Server installs itself in your home folder and adds itself to
   your list of applications.
3. Sign in with your SeeClap account.

## 5. Raspberry Pi, NAS, server without a screen

One single command, in the terminal of the machine (replace the address with the one of your
SeeClap account):

```
curl -fsSL https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest/download/install.sh | sudo sh -s -- --email you@example.com
```

It installs the server, starts it with the machine and shows a `seeclap://…` link. Paste this link
into SeeClap Media Server on your computer (under "Your servers"), or open it on your phone:
the server is now linked to your account. Step-by-step guides for each NAS are at
**https://seeclap.com/en/media-server/docs**.

## 6. Updates

- **Mac and Windows**: nothing to do. SeeClap Media Server downloads the new version by itself and
  installs it when you close its window. Your TVs find the server again a few seconds later.
- **Linux (.deb)**: download the new `.deb` file and install it over the old one, then open SeeClap Media Server again: the server starts with it.
- **Linux (AppImage)**: download the new AppImage, make it executable as during installation, then open it; it replaces the old version by itself.
- **Raspberry Pi, NAS**: run the same command again; it updates without erasing anything.

## 7. Uninstall

Your videos are **never** erased. Your library and your settings are kept: if you reinstall,
everything is still there.

- **Mac**: in the app, **Settings**, at the very bottom: **Remove…**. The server stops, no longer
  starts with the Mac, and the app goes to the Trash.
- **Windows**: Settings → Apps → Installed apps → SeeClap Media Server → "…" →
  **Uninstall**.
- **Linux (.deb)**: `sudo apt remove seeclap-server-desktop`.
- **Linux (AppImage)**: in a terminal, run `./SeeClap-Media-Server-linux-x86_64.AppImage --uninstall` (the exact name of your file: `arm64` instead of `x86_64` on an ARM computer), then delete the file.
- **Raspberry Pi, NAS**: the same command, followed by `--uninstall`.

## 8. Need help?

- The full guide, with pictures: **https://seeclap.com/en/media-server/docs**
- Write to us: **https://seeclap.com/en/contact-us**
