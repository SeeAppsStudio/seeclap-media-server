# SeeClap Media Server — डाउनलोड और इंस्टॉल करें

SeeClap Media Server **आपके अपने वीडियो** (फ़िल्में, सीरीज़, परिवार के वीडियो) और आपके चैनलों को SeeClap ऐप के ज़रिए आपके सभी टीवी और फ़ोन तक पहुँचाता है। इसे घर के किसी कंप्यूटर, Raspberry Pi या NAS पर इंस्टॉल किया जाता है, और बाक़ी सब यह अपने आप करता है: आपके वीडियो पहचानता है, उन्हें सजाकर रखता है और आपके डिवाइसों को दिखाता है।

कंप्यूटर पर इस ऐप का नाम **SeeClap Media Server** है। आपके पास एक SeeClap खाता होना चाहिए (वही, जो आपके टीवी या फ़ोन के SeeClap ऐप में है)।

## 1. डाउनलोड करें

सबसे नए संस्करण में से वह फ़ाइल लें जो आपके कंप्यूटर के लिए है:
**https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest**

| आपका कंप्यूटर | कौन-सी फ़ाइल लें |
|---|---|
| Apple चिप या Intel वाला Mac (macOS 12 या उससे नया) | `SeeClap-Media-Server-mac.dmg` |
| Windows 10 या 11 वाला PC | `SeeClap-Media-Server-windows-setup.exe` |
| Linux PC: Debian 12 और उससे नया, Ubuntu 24.04 और उससे नया, Mint 22… | `SeeClap-Media-Server-linux-amd64.deb` |
| वही, ARM प्रोसेसर पर (स्क्रीन वाले Raspberry Pi समेत) | `SeeClap-Media-Server-linux-arm64.deb` |
| कोई भी दूसरा Linux (Fedora, Arch, openSUSE, Ubuntu 22.04, Mint 21…) | `SeeClap-Media-Server-linux-x86_64.AppImage` |
| वही, ARM प्रोसेसर पर | `SeeClap-Media-Server-linux-arm64.AppImage` |
| Raspberry Pi, NAS, बिना स्क्रीन वाला सर्वर | बस एक कमांड, भाग 5 देखें |

SeeClap Media Server को सिर्फ़ यहीं से या seeclap.com से डाउनलोड करें।

## 2. Mac पर इंस्टॉल करें

1. डाउनलोड की हुई `.dmg` फ़ाइल खोलें।
2. **SeeClap Media Server** को खींचकर **Applications** (ऐप्लिकेशन) फ़ोल्डर पर छोड़ दें।
3. SeeClap Media Server को Applications फ़ोल्डर (या Launchpad) से खोलें।
4. अपने SeeClap खाते से साइन इन करें। इसके बाद एक गाइड आपको क़दम-दर-क़दम रास्ता दिखाएगी।

Mac आपसे पूछ सकता है कि क्या SeeClap Media Server को **लोकल नेटवर्क पर डिवाइस ढूँढने** दें: **“अनुमति दें” (Allow)** चुनें। इसी से आपके टीवी आपके Mac को ढूँढ पाते हैं।

## 3. Windows पर इंस्टॉल करें

1. `SeeClap-Media-Server-windows-setup.exe` पर डबल-क्लिक करें।
2. Windows शायद एक नीली स्क्रीन दिखाए: **“Windows ने आपके पीसी को सुरक्षित रखा” (Windows protected your PC)**। यह सामान्य है: SeeClap एक छोटा स्वतंत्र स्टूडियो है और Windows अभी इस ऐप को नहीं पहचानता।
   **“अधिक जानकारी” (More info)** पर क्लिक करें, फिर **“फिर भी चलाएँ” (Run anyway)** पर।
3. इंस्टॉल होने में लगभग एक मिनट लगता है और बीच में कुछ नहीं पूछा जाता। SeeClap Media Server अपने आप खुल जाएगा।
4. अपने SeeClap खाते से साइन इन करें। इसके बाद एक गाइड आपको क़दम-दर-क़दम रास्ता दिखाएगी।

इसके बाद Windows पूछेगा कि क्या SeeClap Media Server को **सार्वजनिक और निजी नेटवर्क तक पहुँचने** दें: **“पहुँच की अनुमति दें” (Allow access)** पर क्लिक करें। अगर आपने “रद्द करें” (Cancel) दबा दिया था, तो SeeClap Media Server आपको बता देगा और इसे ठीक करने में मदद करेगा: तब Windows आपकी अनुमति (“हाँ”) माँगेगा, या, बिना व्यवस्थापक अधिकारों वाले खाते में, किसी व्यवस्थापक का पासवर्ड।

इसके बाद SeeClap Media Server आपको डेस्कटॉप पर, स्टार्ट मेनू (Start menu) में और घड़ी के पास के आइकन के रूप में मिलेगा (कभी-कभी छोटे तीर **^** के नीचे)।

## 4. Linux पर इंस्टॉल करें

**`.deb` फ़ाइल से** (Debian, Ubuntu, Mint):

1. `.deb` फ़ाइल पर डबल-क्लिक करें: आपका सॉफ़्टवेयर स्टोर (“सॉफ़्टवेयर”, Software) उसे इंस्टॉल करने का सुझाव देगा। या फिर टर्मिनल में, फ़ाइल वाले फ़ोल्डर में यह लिखें:
   ```
   sudo apt install ./SeeClap-Media-Server-linux-*.deb
   ```
2. अपने ऐप्स की सूची से **SeeClap Media Server** खोलें।
3. अपने SeeClap खाते से साइन इन करें। इसके बाद एक गाइड आपको क़दम-दर-क़दम रास्ता दिखाएगी।

GNOME में घड़ी के पास का आइकन तभी दिखता है जब “AppIndicator” एक्सटेंशन लगा हो (Ubuntu में यह पहले से होता है)।

**AppImage से** (बाक़ी सभी Linux):

1. `.AppImage` फ़ाइल पर राइट-क्लिक करें → **“गुण” (Properties)** → **“Allow executing file as program”** (फ़ाइल को प्रोग्राम की तरह चलाने की अनुमति) पर निशान लगाएँ। या फिर टर्मिनल में:
   ```
   chmod +x SeeClap-Media-Server-linux-*.AppImage
   ```
2. उस पर डबल-क्लिक करें। SeeClap Media Server आपके होम फ़ोल्डर में इंस्टॉल हो जाता है और आपके ऐप्स की सूची में जुड़ जाता है।
3. अपने SeeClap खाते से साइन इन करें।

## 5. Raspberry Pi, NAS, बिना स्क्रीन वाला सर्वर

मशीन के टर्मिनल में बस एक कमांड (ईमेल पता अपने SeeClap खाते के पते से बदल लें):

```
curl -fsSL https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest/download/install.sh | sudo sh -s -- --email aap@example.com
```

यह कमांड सर्वर को इंस्टॉल करती है, उसे मशीन के साथ चालू होने के लिए सेट करती है और एक `seeclap://…` लिंक दिखाती है। इस लिंक को अपने कंप्यूटर पर SeeClap Media Server में चिपका दें (“Your servers” में), या इसे अपने फ़ोन पर खोलें: सर्वर आपके खाते से जुड़ जाएगा। हर NAS के लिए क़दम-दर-क़दम गाइड **https://seeclap.com/hi/media-server/docs** पर हैं।

## 6. अपडेट

- **Mac और Windows**: आपको कुछ नहीं करना है। SeeClap Media Server नया संस्करण अपने आप डाउनलोड करता है और जब आप उसकी विंडो बंद करते हैं तब उसे इंस्टॉल कर देता है। कुछ सेकंड बाद आपके टीवी सर्वर को फिर से ढूँढ लेते हैं।
- **Linux (.deb)**: नई `.deb` फ़ाइल डाउनलोड करें और उसे पुराने के ऊपर इंस्टॉल कर दें, फिर SeeClap Media Server दोबारा खोलें: सर्वर उसके साथ शुरू हो जाएगा।
- **Linux (AppImage)**: नई AppImage डाउनलोड करें, इंस्टॉल करते समय की तरह उसे चलाने योग्य बनाएँ, फिर उसे खोलें; वह पुराने संस्करण की जगह अपने आप ले लेती है।
- **Raspberry Pi, NAS**: वही कमांड दोबारा चलाएँ; वह बिना कुछ मिटाए अपडेट कर देती है।

## 7. अनइंस्टॉल करें

आपके वीडियो **कभी** नहीं मिटाए जाते। लाइब्रेरी और आपकी सेटिंग्स बची रहती हैं: अगर आप दोबारा इंस्टॉल करें, तो सब कुछ वैसा ही मिलेगा।

- **Mac**: ऐप में **Settings** खोलें, सबसे नीचे: **Remove…**। सर्वर रुक जाता है, Mac के साथ अपने-आप शुरू नहीं होता, और ऐप ट्रैश (Trash) में चला जाता है।
- **Windows**: सेटिंग्स (Settings) → ऐप्स (Apps) → इंस्टॉल किए गए ऐप्स (Installed apps) → SeeClap Media Server → “…” → **अनइंस्टॉल करें (Uninstall)**।
- **Linux (.deb)**: `sudo apt remove seeclap-server-desktop`।
- **Linux (AppImage)**: टर्मिनल में `./SeeClap-Media-Server-linux-x86_64.AppImage --uninstall` (अपनी फ़ाइल का सटीक नाम: ARM कंप्यूटर पर `x86_64` की जगह `arm64`) चलाएँ, फिर फ़ाइल हटा दें।
- **Raspberry Pi, NAS**: वही कमांड, आख़िर में `--uninstall` जोड़कर।

## 8. मदद चाहिए?

- तस्वीरों के साथ पूरी गाइड: **https://seeclap.com/hi/media-server/docs**
- हमें लिखें: **https://seeclap.com/hi/contact-us**
