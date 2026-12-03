# SeeClap Media Server — indirin ve kurun

SeeClap Media Server, **kendi videolarınızı** (filmler, diziler, aile videoları) ve kanallarınızı SeeClap uygulaması aracılığıyla tüm televizyonlarınıza ve telefonlarınıza ulaştırır. Evdeki bir bilgisayara, bir Raspberry Pi'ye ya da bir NAS'a kurulur ve gerisini kendisi halleder: videolarınızı tanır, düzenler ve cihazlarınıza gösterir.

Bilgisayarda uygulamanın adı **SeeClap Media Server**'dır. Bir SeeClap hesabına ihtiyacınız var (televizyonunuzdaki ya da telefonunuzdaki SeeClap uygulamasında kullandığınız hesabın aynısı).

## 1. İndirin

Son sürümden, bilgisayarınıza uygun dosyayı alın:
**https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest**

| Bilgisayarınız | Alınacak dosya |
|---|---|
| Apple çipli veya Intel işlemcili Mac (macOS 12 ve üzeri) | `SeeClap-Media-Server-mac.dmg` |
| Windows 10 veya 11 bilgisayar | `SeeClap-Media-Server-windows-setup.exe` |
| Linux bilgisayar: Debian 12 ve üzeri, Ubuntu 24.04 ve üzeri, Mint 22… | `SeeClap-Media-Server-linux-amd64.deb` |
| Aynıları, ARM işlemcili (ekranlı Raspberry Pi dahil) | `SeeClap-Media-Server-linux-arm64.deb` |
| Diğer tüm Linux sürümleri (Fedora, Arch, openSUSE, Ubuntu 22.04, Mint 21…) | `SeeClap-Media-Server-linux-x86_64.AppImage` |
| Aynıları, ARM işlemcili | `SeeClap-Media-Server-linux-arm64.AppImage` |
| Raspberry Pi, NAS, ekransız sunucu | tek bir komut, 5. bölüme bakın |

SeeClap Media Server'ı yalnızca buradan ya da seeclap.com üzerinden indirin.

## 2. Mac'e kurulum

1. İndirdiğiniz `.dmg` dosyasını açın.
2. **SeeClap Media Server**'ı **Uygulamalar** klasörünün üzerine sürükleyin.
3. SeeClap Media Server'ı Uygulamalar klasöründen (ya da Launchpad'den) açın.
4. SeeClap hesabınızla giriş yapın. Ardından bir rehber sizi adım adım yönlendirir.

Mac, SeeClap Media Server'ın **yerel ağdaki cihazları bulmasına** izin verip vermediğinizi sorabilir: **“İzin Ver”**'e basın. Televizyonlarınız Mac'inizi ancak böyle bulabilir.

## 3. Windows'a kurulum

1. `SeeClap-Media-Server-windows-setup.exe` dosyasına çift tıklayın.
2. Windows mavi bir ekranda **“Windows bilgisayarınızı korudu”** yazısını gösterebilir. Bu normaldir: SeeClap küçük ve bağımsız bir stüdyodur, Windows bu uygulamayı henüz tanımıyor.
   **“Daha fazla bilgi”**'ye, ardından **“Yine de çalıştır”**'a tıklayın.
3. Kurulum yaklaşık bir dakika sürer ve size hiçbir şey sormaz. SeeClap Media Server kendiliğinden açılır.
4. SeeClap hesabınızla giriş yapın. Ardından bir rehber sizi adım adım yönlendirir.

Sonra Windows, SeeClap Media Server'ın **genel ve özel ağlara erişmesine** izin verip vermediğinizi sorar: **“Erişime izin ver”**'e tıklayın. “İptal”'e tıkladıysanız SeeClap Media Server bunu size söyler ve düzeltmenize yardım eder: Windows o zaman onayınızı (“Evet”) ya da, yönetici hakları olmayan bir hesapta, bir yöneticinin parolasını ister.

Bundan sonra SeeClap Media Server masaüstünüzde, Başlat menüsünde ve saatin yanındaki simgede bulunur (bazen küçük **^** okunun altındadır).

## 4. Linux'a kurulum

**`.deb` dosyasıyla** (Debian, Ubuntu, Mint):

1. `.deb` dosyasına çift tıklayın: yazılım mağazanız (“Yazılım”) kurmayı önerir. Ya da bir terminalde, dosyanın bulunduğu klasörde:
   ```
   sudo apt install ./SeeClap-Media-Server-linux-*.deb
   ```
2. Uygulama listenizden **SeeClap Media Server**'ı açın.
3. SeeClap hesabınızla giriş yapın. Ardından bir rehber sizi adım adım yönlendirir.

GNOME'da saatin yanındaki simge yalnızca “AppIndicator” eklentisi varsa görünür (Ubuntu'da zaten vardır).

**AppImage ile** (diğer tüm Linux sürümleri):

1. `.AppImage` dosyasına sağ tıklayın → **Özellikler** → **“Dosyanın program olarak çalıştırılmasına izin ver”** kutusunu işaretleyin. Ya da bir terminalde:
   ```
   chmod +x SeeClap-Media-Server-linux-*.AppImage
   ```
2. Dosyaya çift tıklayın. SeeClap Media Server kişisel klasörünüze kurulur ve uygulama listenize
   eklenir.
3. SeeClap hesabınızla giriş yapın.

## 5. Raspberry Pi, NAS, ekransız sunucu

Makinenin terminalinde tek bir komut (e-posta adresini SeeClap hesabınızınkiyle değiştirin):

```
curl -fsSL https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest/download/install.sh | sudo sh -s -- --email siz@ornek.com
```

Bu komut sunucuyu kurar, makineyle birlikte başlatır ve bir `seeclap://…` bağlantısı gösterir. Bu bağlantıyı bilgisayarınızdaki SeeClap Media Server'a yapıştırın (“Sunucularınız” bölümünde) ya da telefonunuzda açın: sunucu hesabınıza bağlanır. Her NAS için adım adım rehberler **https://seeclap.com/tr/media-server/docs** adresinde.

## 6. Güncellemeler

- **Mac ve Windows**: yapmanız gereken bir şey yok. SeeClap Media Server yeni sürümü kendisi indirir ve penceresini kapattığınızda kurar. Televizyonlarınız sunucuyu birkaç saniye sonra yeniden bulur.
- **Linux (.deb)**: yeni `.deb` dosyasını indirin ve üzerine kurun, ardından SeeClap Media Server'ı yeniden açın: sunucu onunla birlikte başlar.
- **Linux (AppImage)**: yeni AppImage dosyasını indirin, kurulumdaki gibi çalıştırılabilir yapın ve açın; eski sürümün yerine kendiliğinden geçer.
- **Raspberry Pi, NAS**: aynı komutu yeniden çalıştırın; hiçbir şeyi silmeden günceller.

## 7. Kaldırma

Videolarınız **asla** silinmez. Kitaplığınız ve ayarlarınız saklanır: yeniden kurarsanız her şey yerinde olur.

- **Mac**: uygulamada **Ayarlar**, en altta: **Kaldır…**. Sunucu durur, artık Mac ile birlikte açılmaz ve uygulama Çöp Sepeti'ne gider.
- **Windows**: Ayarlar → Uygulamalar → Yüklü uygulamalar → SeeClap Media Server → “…” → **Kaldır**.
- **Linux (.deb)**: `sudo apt remove seeclap-server-desktop`.
- **Linux (AppImage)**: bir terminalde `./SeeClap-Media-Server-linux-x86_64.AppImage --uninstall` (dosyanızın tam adı: ARM bilgisayarda `x86_64` yerine `arm64`) komutunu çalıştırın, ardından dosyayı silin.
- **Raspberry Pi, NAS**: aynı komut, sonuna `--uninstall` ekleyerek.

## 8. Yardım mı lazım?

- Görsellerle tam rehber: **https://seeclap.com/tr/media-server/docs**
- Bize yazın: **https://seeclap.com/tr/contact-us**
