# Installing qBittorrent CLI on macOS
## Supported macOS Versions
The following macOS versions are supported:
+ 10.13 (High Sierra)
+ 10.14 (Mojave)
+ 10.15 (Catalina)
+ 11 (Big Sur)

> It might be possible to run qBittorrent CLI on earlier Mac OS X versions using **mono** runtime and [platform-agnostics packages](Setup-Advanced-PlatformAgnostic).

> The application package is not signed, so you have to override Gatekeeper settings on macOS 10.15 and newer.

## Getting Installation Package
The installation package is a macOS Installer file with **.pkg** extensions. It is named in the following way:

`qbittorrent-cli-`*`<version>`*`.pkg`

where *`<version>`* is the version of the package.

For example the package of version 1.0.0.0 will have name `qbittorrent-cli-1.0.0.0.pkg`.

You can download the installation package either from BinTray **(recommended)** or Github Releases page:

[ ![bintray](https://api.bintray.com/packages/fedarovich/qbittorrent-cli-mac/qbittorrent-cli/images/download.svg) ](https://bintray.com/fedarovich/qbittorrent-cli-mac/qbittorrent-cli/_latestVersion#files)
[https://bintray.com/fedarovich/qbittorrent-cli-mac/qbittorrent-cli/_latestVersion#files](https://bintray.com/fedarovich/qbittorrent-cli-mac/qbittorrent-cli/_latestVersion#files)

[![github](https://img.shields.io/badge/github-releases-blue.svg?logo=github)](https://github.com/fedarovich/qbittorrent-cli/releases) [https://github.com/fedarovich/qbittorrent-cli/releases](https://github.com/fedarovich/qbittorrent-cli/releases)

## Installation
1. Open the **Finder** and go to the folder where the downloaded package file resides (`~/Downloads` by default).
2. Right-click (or Ctrl+click) on the downloaded file and click **Open** in the context menu.
3. Click **Open** in the popup window.
4. Follow the setup wizard to complete the installation.

## Installing from the Terminal
Alternatively you can install the package from the Terminal:
1. `cd` to the folder where the downloaded package file resides (`~/Downloads` by default):
   ```bash
   cd ~/Downloads/
   ```
2. Run the following command (replace `<version>` with actual package version):
   ```bash
   sudo installer -pkg qbittorrent-cli-<version>.pkg -target /
   ```

## Uninstalling
Open the Terminal and run the following command:
```bash
sudo /usr/local/qbittorrent-cli/uninstall
```
