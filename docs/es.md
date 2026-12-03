# SeeClap Media Server — descargar e instalar

SeeClap Media Server lleva **tus propios vídeos** (películas, series, vídeos de familia) y tus
canales a todas tus teles y a tus móviles, dentro de la app SeeClap. Se instala en un ordenador de
casa, en una Raspberry Pi o en un NAS, y lo hace todo solo: reconoce tus vídeos, los ordena y se los
muestra a tus dispositivos.

En el ordenador, la app se llama **SeeClap Media Server**. Necesitas una cuenta de SeeClap (la misma que
usas en la app SeeClap de tu tele o de tu móvil).

## 1. Descargar

Elige el archivo que corresponde a tu ordenador, en la última versión:
**https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest**

| Tu ordenador | El archivo que debes elegir |
|---|---|
| Mac con chip de Apple o Intel (macOS 12 o posterior) | `SeeClap-Media-Server-mac.dmg` |
| PC con Windows 10 u 11 | `SeeClap-Media-Server-windows-setup.exe` |
| PC con Linux: Debian 12 y posteriores, Ubuntu 24.04 y posteriores, Mint 22… | `SeeClap-Media-Server-linux-amd64.deb` |
| Los mismos, con procesador ARM (incluida una Raspberry Pi con pantalla) | `SeeClap-Media-Server-linux-arm64.deb` |
| Cualquier otro Linux (Fedora, Arch, openSUSE, Ubuntu 22.04, Mint 21…) | `SeeClap-Media-Server-linux-x86_64.AppImage` |
| Los mismos, con procesador ARM | `SeeClap-Media-Server-linux-arm64.AppImage` |
| Raspberry Pi, NAS, servidor sin pantalla | un solo comando, mira la parte 5 |

Descarga SeeClap Media Server solo desde aquí o desde seeclap.com.

## 2. Instalar en un Mac

1. Abre el archivo `.dmg` que has descargado.
2. Arrastra **SeeClap Media Server** a la carpeta **Aplicaciones**.
3. Abre SeeClap Media Server desde la carpeta Aplicaciones (o desde Launchpad).
4. Inicia sesión con tu cuenta de SeeClap. Después, una guía te acompaña paso a paso.

Es posible que el Mac te pida permiso para que SeeClap Media Server **encuentre dispositivos en la red
local y se conecte a ellos**: responde **«Permitir»**. Así es como tus teles encuentran tu Mac.

## 3. Instalar en Windows

1. Haz doble clic en `SeeClap-Media-Server-windows-setup.exe`.
2. Puede que Windows muestre una pantalla azul que dice **«Windows protegió su PC»**. Es normal:
   SeeClap es un pequeño estudio independiente y Windows todavía no conoce esta app.
   Haz clic en **«Más información»** y después en **«Ejecutar de todas formas»**.
3. La instalación dura aproximadamente un minuto y no te pide nada. SeeClap Media Server se abre solo.
4. Inicia sesión con tu cuenta de SeeClap. Después, una guía te acompaña paso a paso.

A continuación, Windows te pregunta si SeeClap Media Server puede **comunicarse en redes públicas y
privadas**: haz clic en **«Permitir acceso»**. Si has hecho clic en «Cancelar», SeeClap Media Server te lo
dice y te ayuda a arreglarlo: Windows te pide entonces tu permiso («Sí») o, en una cuenta sin derechos
de administrador, la contraseña de un administrador.

Después, SeeClap Media Server está en el escritorio, en el menú Inicio, y su icono aparece junto al reloj
(a veces bajo la flechita **^**).

## 4. Instalar en Linux

**Con el archivo `.deb`** (Debian, Ubuntu, Mint):

1. Haz doble clic en el archivo `.deb`: tu tienda de aplicaciones («Ubuntu Software», «Software»)
   te propone instalarlo. O bien, en un terminal, en la carpeta del archivo:
   ```
   sudo apt install ./SeeClap-Media-Server-linux-*.deb
   ```
2. Abre **SeeClap Media Server** desde la lista de tus aplicaciones.
3. Inicia sesión con tu cuenta de SeeClap. Después, una guía te acompaña paso a paso.

En GNOME, el icono junto al reloj solo aparece con la extensión «AppIndicator» (Ubuntu
ya la trae).

**Con la AppImage** (todos los demás Linux):

1. Haz clic derecho en el archivo `.AppImage` → **Propiedades** → marca **«Permitir ejecutar el archivo como un programa»**. O, en una terminal:
   ```
   chmod +x SeeClap-Media-Server-linux-*.AppImage
   ```
2. Haz doble clic en él. SeeClap Media Server se instala en tu carpeta personal y se añade a
   la lista de tus aplicaciones.
3. Inicia sesión con tu cuenta de SeeClap.

## 5. Raspberry Pi, NAS, servidor sin pantalla

Un solo comando, en el terminal de la máquina (cambia la dirección por la de tu cuenta de
SeeClap):

```
curl -fsSL https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest/download/install.sh | sudo sh -s -- --email tu@ejemplo.com
```

Instala el servidor, lo arranca junto con la máquina y muestra un enlace `seeclap://…`. Pega ese
enlace en SeeClap Media Server en tu ordenador (en «Tus servidores»), o ábrelo en tu
móvil: el servidor queda vinculado a tu cuenta. Encontrarás guías paso a paso, para cada NAS, en
**https://seeclap.com/es/media-server/docs**.

## 6. Las actualizaciones

- **Mac y Windows**: no tienes que hacer nada. SeeClap Media Server descarga la nueva versión solo y
  la instala cuando cierras su ventana. Tus teles encuentran el servidor de nuevo unos segundos después.
- **Linux (.deb)**: descarga el nuevo archivo `.deb` e instálalo encima del anterior, y vuelve a abrir SeeClap Media Server: el servidor arranca con él.
- **Linux (AppImage)**: descarga la nueva AppImage, hazla ejecutable como en la instalación y ábrela; sustituye a la versión anterior ella sola.
- **Raspberry Pi, NAS**: vuelve a ejecutar el mismo comando; actualiza sin borrar nada.

## 7. Desinstalar

Tus vídeos **nunca** se borran. La biblioteca y tus ajustes se conservan: si vuelves a instalar,
todo sigue ahí.

- **Mac**: en la app, **Ajustes**, al final del todo: **Quitar…**. El servidor se detiene, deja de
  arrancar con el Mac y la app va a la Papelera.
- **Windows**: Configuración → Aplicaciones → Aplicaciones instaladas → SeeClap Media Server → «…» →
  **Desinstalar**.
- **Linux (.deb)**: `sudo apt remove seeclap-server-desktop`.
- **Linux (AppImage)**: en un terminal, ejecuta `./SeeClap-Media-Server-linux-x86_64.AppImage --uninstall` (el nombre exacto de tu archivo: `arm64` en lugar de `x86_64` en un ordenador ARM) y luego borra el archivo.
- **Raspberry Pi, NAS**: el mismo comando, seguido de `--uninstall`.

## 8. ¿Necesitas ayuda?

- La guía completa, con imágenes: **https://seeclap.com/es/media-server/docs**
- Escríbenos: **https://seeclap.com/es/contact-us**
