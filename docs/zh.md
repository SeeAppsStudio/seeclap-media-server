# SeeClap Media Server — 下载与安装

SeeClap Media Server 可以把**您自己的视频**（电影、剧集、家庭视频）和您的频道，通过 SeeClap 应用送到您所有的电视和手机上。它安装在家里的一台电脑、树莓派（Raspberry Pi）或 NAS 上，之后一切自动完成：自动认出您的视频、整理好，再展示给您的设备。

在电脑上，这个应用叫 **SeeClap Media Server**。您需要一个 SeeClap 账号（和您电视或手机上的 SeeClap 应用用的是同一个）。

## 1. 下载

请在最新版本里，选择与您的电脑对应的文件：
**https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest**

| 您的电脑 | 要下载的文件 |
|---|---|
| 搭载 Apple 芯片或 Intel 的 Mac（macOS 12 及以上） | `SeeClap-Media-Server-mac.dmg` |
| Windows 10 或 11 电脑 | `SeeClap-Media-Server-windows-setup.exe` |
| Linux 电脑：Debian 12 及以上、Ubuntu 24.04 及以上、Mint 22…… | `SeeClap-Media-Server-linux-amd64.deb` |
| 同上，ARM 处理器（包括带屏幕的树莓派） | `SeeClap-Media-Server-linux-arm64.deb` |
| 其他所有 Linux（Fedora、Arch、openSUSE、Ubuntu 22.04、Mint 21……） | `SeeClap-Media-Server-linux-x86_64.AppImage` |
| 同上，ARM 处理器 | `SeeClap-Media-Server-linux-arm64.AppImage` |
| 树莓派、NAS、没有屏幕的服务器 | 只需一条命令，见第 5 部分 |

请只在这里或 seeclap.com 下载 SeeClap Media Server。

## 2. 在 Mac 上安装

1. 打开下载好的 `.dmg` 文件。
2. 把 **SeeClap Media Server** 拖到**“应用程序”**文件夹里。
3. 从“应用程序”文件夹（或“启动台”）打开 SeeClap Media Server。
4. 用您的 SeeClap 账号登录。接着会有向导一步一步地带着您操作。

Mac 可能会询问是否允许 SeeClap Media Server **查找本地网络上的设备**：请点**“允许”**。这样您的电视才能找到您的 Mac。

## 3. 在 Windows 上安装

1. 双击 `SeeClap-Media-Server-windows-setup.exe`。
2. Windows 可能会显示一个蓝色的屏幕：**“Windows 已保护你的电脑”**。这很正常：SeeClap 是一家独立的小型工作室，Windows 还不认识这个应用。
   请点**“更多信息”**，然后点**“仍要运行”**。
3. 安装大约需要一分钟，中间不会问您任何问题。SeeClap Media Server 会自动打开。
4. 用您的 SeeClap 账号登录。接着会有向导一步一步地带着您操作。

随后 Windows 会询问 SeeClap Media Server 是否可以**访问公用网络和专用网络**：请点**“允许访问”**。如果您点了“取消”，SeeClap Media Server 会告诉您，并帮您改正过来：Windows 随后会请求您的同意（“是”），如果是没有管理员权限的帐户，则会要求输入管理员的密码。

之后，您可以在桌面、“开始菜单”里找到 SeeClap Media Server，它的图标也会出现在时钟旁边（有时藏在小箭头 **^** 下面）。

## 4. 在 Linux 上安装

**使用 `.deb` 文件**（Debian、Ubuntu、Mint）：

1. 双击 `.deb` 文件：您的软件商店（“软件”）会提示您安装。或者，在终端里，进入该文件所在的文件夹后输入：
   ```
   sudo apt install ./SeeClap-Media-Server-linux-*.deb
   ```
2. 在应用列表里打开 **SeeClap Media Server**。
3. 用您的 SeeClap 账号登录。接着会有向导一步一步地带着您操作。

在 GNOME 桌面下，时钟旁边的图标需要安装“AppIndicator”扩展才会显示（Ubuntu 已经自带）。

**使用 AppImage**（其他所有 Linux）：

1. 右键点击 `.AppImage` 文件 → **“属性”** → 勾选 **“允许以程序执行文件”**。或者在终端里输入：
   ```
   chmod +x SeeClap-Media-Server-linux-*.AppImage
   ```
2. 双击该文件。SeeClap Media Server 会安装到您的个人文件夹，并加入应用列表。
3. 用您的 SeeClap 账号登录。

## 5. 树莓派、NAS、没有屏幕的服务器

在这台机器的终端里输入一条命令（请把邮箱地址换成您的 SeeClap 账号邮箱）：

```
curl -fsSL https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest/download/install.sh | sudo sh -s -- --email zhangsan@example.com
```

它会安装服务器，让它随机器一起启动，并显示一个 `seeclap://…` 链接。请把这个链接粘贴到您电脑上的 SeeClap Media Server 里（在“你的服务器”里），或者在您的手机上打开它：服务器就和您的账号连上了。针对各种 NAS 的分步指南在 **https://seeclap.com/zh/media-server/docs**。

## 6. 更新

- **Mac 和 Windows**：什么都不用做。SeeClap Media Server 会自己下载新版本，并在您关闭它的窗口时安装。几秒钟后，您的电视就会重新找到服务器。
- **Linux（.deb）**：下载新的 `.deb` 文件，直接覆盖安装即可，然后重新打开 SeeClap Media Server：服务器会随之启动。
- **Linux（AppImage）**：下载新的 AppImage，像安装时一样将其设为可执行，然后打开，它会自动替换旧版本。
- **树莓派、NAS**：重新运行同一条命令；它会更新，而且不会删除任何东西。

## 7. 卸载

您的视频**绝不会**被删除。媒体库和您的设置都会保留：如果您以后重新安装，一切都还在。

- **Mac**：在应用里打开 **设置**，最下方：**移除…**。服务器会停止，不再随 Mac 启动，应用会移到“废纸篓”。
- **Windows**：设置 → 应用 → 已安装的应用 → SeeClap Media Server → “…” → **卸载**。
- **Linux（.deb）**：`sudo apt remove seeclap-server-desktop`。
- **Linux（AppImage）**：在终端中运行 `./SeeClap-Media-Server-linux-x86_64.AppImage --uninstall`（使用您文件的确切名称：ARM 电脑上用 `arm64` 代替 `x86_64`），然后删除该文件。
- **树莓派、NAS**：同一条命令，后面加上 `--uninstall`。

## 8. 需要帮助？

- 带图片的完整指南：**https://seeclap.com/zh/media-server/docs**
- 联系我们：**https://seeclap.com/zh/contact-us**
