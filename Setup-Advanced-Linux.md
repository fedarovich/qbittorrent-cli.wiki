# Installing Platform-Specific Packages on Linux (Advanced Setup)

## Supported Linux Distributions
The following linux distributions and their derivatives are supported at moment:

| Distro | Minimal version |
| ------ | ------------- |
| Ubuntu | 14.04 |
| Linux Mint | 17 |
| Debian | 8.7 |
| RHEL | 7 |
| CentOS | 7 |
| Fedora | 25 |
| Oracle Linux | 7 |
| openSUSE | 42.2 |
| SLES | 12 SP 2 |

Note that is still quite possible that the application might run on other distros.

> Only x64 (aka x86-64, aka AMD64) and ARM platforms are currently supported.

> It might be possible to run qBittorrent CLI on unsupported platforms using **mono** runtime and [platform-agnostics packages](Setup-Advanced-PlatformAgnostic).

## Installing prerequisites
Some packages must be installed before running qBittorrent CLI. Please, see the corresponding chapter for your distribution:
* Debian-based
  * [Debian 8.x](#debian-8x)
  * [Debian 9.x](#debian-9x)
  * [Linux Mint 17](#linux-mint-17)
  * [Linux Mint 18](#linux-mint-18)
  * [Ubuntu 14.04](#ubuntu-1404)
  * [Ubuntu 16.04](#ubuntu-1604)
  * [Ubuntu 17.10](#ubuntu-1710)
  * [Ubuntu 18.04](#ubuntu-1804)
* Red Hat-based
  * [CentOS 7](#centos-7)
  * [Fedora 25](#fedora-25)
  * [Fedora 26 or later](#fedora-26-or-later)
* SuSE-based
  * [openSUSE 42.3](#opensuse-423)

### Debian 8.x
Run the following commands:
```bash
su -c 'apt install libunwind8 libcurl3 libssl1.0.0 libicu52'
```

### Debian 9.x
Run the following commands:
```bash
su -c 'apt install libunwind8 libcurl3 libssl1.0.2 libicu57'
```

### Linux Mint 17
Run the following commands:
```bash
sudo apt update
sudo apt install libunwind8 libcurl3 libssl1.0.0 libicu52
```

### Linux Mint 18
Run the following commands:
```bash
sudo apt update
sudo apt install libunwind8 libcurl3 libssl1.0.0 libicu55
```

### Ubuntu 14.04
Run the following commands:
```bash
sudo apt update
sudo apt install libunwind8 libcurl3 libssl1.0.0 libicu52
```

### Ubuntu 16.04
Run the following commands:
```bash
sudo apt update
sudo apt install libunwind8 libcurl3 libssl1.0.0 libicu55
```

### Ubuntu 17.10
Run the following commands:
```bash
sudo apt update
sudo apt install libunwind8 libcurl3 libssl1.0.0 libicu57
```

### Ubuntu 18.04
Run the following commands:
```bash
sudo apt update
sudo apt install libunwind8 libcurl4 libssl1.0.0 libicu60
```

### CentOS 7
Run the following commands:
```bash
su -c 'yum install libunwind libcurl openssl-libs libicu'
```

### Fedora 25
The required libraries are typically preinstalled, but you should run the following command to ensure they really are:
```bash
su -c 'dnf install libunwind libcurl openssl-libs compat-openssl10 libicu'
```

### Fedora 26 or later
The required libraries are typically preinstalled, but you should run the following command to ensure they really are:
```bash
su -c 'dnf install libunwind libcurl openssl-libs libicu'
```

### openSUSE 42.3
Run the following commands:
```bash
sudo zypper install libunwind libcurl4 libssl43 libicu
```

## Installing qBittorrent CLI
1. Download the qBittorrent CLI tar.gz-archive from the [Releases](https://github.com/fedarovich/qbittorrent-cli/releases) page. The archive for Linux has the name `qbt-linux-`*`<platform>`*`-`*`<version>`*`.tar.gz`.
1. Create a folder `qbt` in `/usr/local/lib ` directory and cd into it:

   ```bash
   sudo mkdir /usr/local/lib/qbt && cd "$_"
   ```
   > You may want to install qBittorrent CLI in another folder. For example, you can install it to `~/qbt` if you want to do it without root permissions. In this case change the paths in this tutorial correspondingly. 

1. Extract the archive to the newly created folder:

   ```bash
   sudo tar xvf /path/to/archive.tar.gz
   ```

1. Add execute permission to the file `/usr/local/lib/qbt/qbt`:
   ```bash
   sudo chmod +x qbt
   ```

1. Create a symlink `/usr/bin/qbt` pointing to file `/usr/local/lib/qbt/qbt`:
   ```bash
   sudo ln -s /usr/local/lib/qbt/qbt /usr/bin/qbt
   ```
   > Alternatively, you may put this symlink to any other folder in your PATH.

## Getting started with qBittorrent CLI:
Run the following command: 
```bash
qbt --help
```
