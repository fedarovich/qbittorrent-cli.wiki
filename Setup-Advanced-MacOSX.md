# Installing Platform-Specific Packages on macOS (Advanced Setup)

## Supported macOS versions
The following macOS versions are supported:
+ 10.13 (High Sierra)
+ 10.14 (Mojave)
+ 10.15 (Catalina)
+ 11 (Big Sur)

> It might be possible to run qBittorrent CLI on earlier Mac OS X versions using **mono** runtime and [platform-agnostics packages](Setup-Advanced-PlatformAgnostic).

## Installing qBittorrent CLI
1. Download the qBittorrent CLI tar.gz-archive from the [Releases](https://github.com/fedarovich/qbittorrent-cli/releases) page. The archive for macOS has the name `qbt-osx-x64-`*`<version>`*`.tar.gz`.
1. Create a folder `qbt` in `/usr/local ` directory and cd into it:

   ```bash
   sudo mkdir /usr/local/qbt && cd "$_"
   ```
   > You may want to install qBittorrent CLI in another folder. In this case change the paths in this tutorial correspondingly. 

1. Extract the archive to the newly created folder:

   ```bash
   sudo tar xvf /path/to/downloaded/archive.tar.gz
   ```
1. Add execute permission to the file `/usr/local/qbt/qbt`:
   ```bash
   sudo chmod +x qbt
   ```

1. Create a symlink `/usr/bin/qbt` pointing to file `/usr/local/qbt/qbt`:
   ```bash
   sudo ln -s /usr/local/qbt/qbt /usr/bin/qbt
   ```
   > Alternatively, you may put this symlink to any other folder in your PATH.

## Getting started with qBittorrent CLI:
Run the following command: 
```bash
qbt --help
```