# Supported Linux Distributions
The following linux distributions and their derivatives are supported at moment:
| Distro | Minimal version |
| ------ | :-------------: |
| Ubuntu | 14.04 |
| Linux Mint | 17 |
| Debian | 8.7 |
| RHEL | 7 |
| CentOS | 7 |
| Fedora | 25 |
| Oracle Linux | 7 |
| openSUSE | 42.2 |
| SLES | 12 SP 2 |

Note that is still quite possible that the application will run on other distros.

> Only x64 (aka x86-64, aka AMD64) and ARM platforms are currently supported.

# Setup Types
At the moment no DEB or RPM packages are provided, so the application must be installed manually. The packages will be available in the release version 1.0.

# Manual Setup
## Installing prerequisites
Some packages must be installed before running qBittorrent CLI. Please, see the corresponding chapter for your distribution:
* Debian-based
  * [Linux Mint 18](#linux-mint-18)
  * [Ubuntu 16.04](#ubuntu-1604)
  * [Ubuntu 17.10](#ubuntu-1710)
* SUSE
  * [openSUSE 42.3](#opensuse-423)

### Linux Mint 18
Run the following commands:
```
sudo apt update
sudo apt install libunwind8 libcurl3 libssl1.0.0 libicu55
```

### openSUSE 42.3
Run the following commands:
```
sudo zypper install libunwind libcurl4 libssl43 libicu
```

### Ubuntu 16.04
Run the following commands:
```
sudo apt update
sudo apt install libunwind8 libcurl3 libssl1.0.0 libicu55
```

### Ubuntu 17.10
Run the following commands:
```
sudo apt update
sudo apt install libunwind8 libcurl3 libssl1.0.0 libicu57
```

## Installing qBittorrent CLI
1. Download the qBittorrent CLI tar.gz-archive from the [Releases](https://github.com/fedarovich/qbittorrent-cli/releases) page.
1. Create a folder qbt in /opt directory and cd into it:

   ```
   sudo mkdir /opt/qbt && cd "$_"
   ```

1. Extract the archive to the newly created folder:

   ```
   sudo tar xvf /path/to/archive.tar.gz
   ```
1. Create a symlink /usr/bin/qbt pointing to /opt/qbt/qbt file:
   ```
   sudo ln -s /opt/qbt/qbt /usr/bin/qbt

# Getting started with qBittorrent CLI:
Run the following command: 
```
qbt --help
```
