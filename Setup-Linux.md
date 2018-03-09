# Supported Linux Distributions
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

Note that is still quite possible that the application will run on other distros.

> Only x64 (aka x86-64, aka AMD64) and ARM platforms are currently supported.

# Setup Types
At the moment no DEB or RPM packages are provided, so the application must be installed manually. The packages will be available in the release version 1.0.

# Manual Setup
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
* Red Hat-based
  * [CentOS 7](#centos-7)
  * [Fedora](#fedora)
* SuSE-based
  * [openSUSE 42.3](#opensuse-423)

### Debian 8.x
Run the following commands:
```
su -c 'apt install libunwind8 libcurl3 libssl1.0.0 libicu52'
```

### Debian 9.x
Run the following commands:
```
su -c 'apt install libunwind8 libcurl3 libssl1.0.2 libicu57'
```

### Linux Mint 17
Run the following commands:
```
sudo apt update
sudo apt install libunwind8 libcurl3 libssl1.0.0 libicu52
```

### Linux Mint 18
Run the following commands:
```
sudo apt update
sudo apt install libunwind8 libcurl3 libssl1.0.0 libicu55
```

### Ubuntu 14.04
Run the following commands:
```
sudo apt update
sudo apt install libunwind8 libcurl3 libssl1.0.0 libicu52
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

### CentOS 7
Run the following commands:
```
su -c 'yum install libunwind libcurl openssl-libs libicu'
```

### Fedora
The required libraries are typically preinstalled, but you should run the following command to ensure they really are:
```
su -c 'dnf install libunwind libcurl openssl-libs libicu'
```

### openSUSE 42.3
Run the following commands:
```
sudo zypper install libunwind libcurl4 libssl43 libicu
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
