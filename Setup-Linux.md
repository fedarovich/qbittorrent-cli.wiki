# Installing qBittorrent CLI on Linux
## Supported Linux Distributions
The following linux distributions and their derivatives are supported at moment:

| Distro | Minimal version |
| ------ | ------------- |
| Ubuntu | 14.04 |
| Linux Mint | 17 |
| Debian | 8.7 |
| CentOS | 7 |
| Fedora | 26 |
| openSUSE Leap | 42.3 |

**Only x64 (aka x86-64, aka AMD64), ARM and ARM64 platforms are currently supported.**

> Note that the application might run on other distros and platforms (for example, x86). See the [Advanced Setup Guide](Setup-Advanced-PlatformAgnostic) for more details.

## Installation
The installation process is different for the different distributions. Please, find the instructions for your distro below:
+ [Debian](#debian)
+ [Ubuntu, Mint](#ubuntu-mint)
+ [openSUSE](#opensuse)
+ [Fedora](#fedora)
+ [CentOS](#centos)

### Debian
#### Step 1. Install prerequisites.
```bash
sudo apt update
sudo apt install apt-transport-https ca-certificates 
```
#### Step 2. Download and install the gpg key for the qBittorrent CLI repository.
```bash
wget -qO- https://bintray.com/user/downloadSubjectPublicKey?username=fedarovich | gpg --dearmor > qbittorrent-cli.asc.gpg
sudo mv qbittorrent-cli.asc.gpg /etc/apt/trusted.gpg.d/
```

#### Step 3. Add qBittorrent CLI repository.
##### Debian 10.*x* (buster)
```bash
wget -q https://repos.fedarovich.com/debian/buster/qbittorrent-cli.list
sudo mv qbittorrent-cli.list /etc/apt/sources.list.d/
```
##### Debian 9.*x* (stretch)
```bash
wget -q https://repos.fedarovich.com/debian/stretch/qbittorrent-cli.list
sudo mv qbittorrent-cli.list /etc/apt/sources.list.d/
```
##### Debian 8.*x* (jessie)
```bash
wget -q https://repos.fedarovich.com/debian/jessie/qbittorrent-cli.list
sudo mv qbittorrent-cli.list /etc/apt/sources.list.d/
```

#### Step 4. Install qBittorrent CLI
```bash
sudo apt update
sudo apt install qbittorrent-cli
```


### Ubuntu, Mint
#### Step 1. Download and install the gpg key for the qBittorrent CLI repository.
```bash
wget -qO- https://bintray.com/user/downloadSubjectPublicKey?username=fedarovich | gpg --dearmor > qbittorrent-cli.asc.gpg
sudo mv qbittorrent-cli.asc.gpg /etc/apt/trusted.gpg.d/
```
#### Step 2. Add qBittorrent CLI repository.
##### Ubuntu 19.04 (disco)
```bash
wget -q https://repos.fedarovich.com/ubuntu/disco/qbittorrent-cli.list
sudo mv qbittorrent-cli.list /etc/apt/sources.list.d/
```
##### Ubuntu 18.04 (bionic), Ubuntu 18.10 (cosmic), Mint 19.*x*
```bash
wget -q https://repos.fedarovich.com/ubuntu/bionic/qbittorrent-cli.list
sudo mv qbittorrent-cli.list /etc/apt/sources.list.d/
```
##### Ubuntu 17.10 (artful)
```bash
wget -q https://repos.fedarovich.com/ubuntu/artful/qbittorrent-cli.list
sudo mv qbittorrent-cli.list /etc/apt/sources.list.d/
```
##### Ubuntu 16.04 (xenial), Mint 18.*x*
```bash
wget -q https://repos.fedarovich.com/ubuntu/xenial/qbittorrent-cli.list
sudo mv qbittorrent-cli.list /etc/apt/sources.list.d/
```
##### Ubuntu 14.04 (trusty), Mint 17.*x*
```bash
wget -q https://repos.fedarovich.com/ubuntu/trusty/qbittorrent-cli.list
sudo mv qbittorrent-cli.list /etc/apt/sources.list.d/
```

#### Step 3. Install qBittorrent CLI
```bash
sudo apt update
sudo apt install qbittorrent-cli
```

### openSUSE
#### Step 1. Add qBittorrent CLI repository.
##### openSUSE Tumbleweed
```bash
sudo zypper ar -cf -r https://repos.fedarovich.com/opensuse/tw/qbittorrent-cli.repo
```
##### openSUSE Leap 15
```bash
sudo zypper ar -cf -r https://repos.fedarovich.com/opensuse/15/qbittorrent-cli.repo
```
##### openSUSE Leap 42.*x*
```bash
sudo zypper ar -cf -t YUM -r https://repos.fedarovich.com/opensuse/42/qbittorrent-cli.repo
```

#### Step 2. Install qBittorrent CLI
```bash
sudo zypper install qbittorrent-cli
```


### Fedora
#### Step 1. Add qBittorrent CLI repository.
##### Fedora 30
```bash
sudo dnf config-manager --add-repo https://repos.fedarovich.com/fedora/30/qbittorrent-cli.repo
```
##### Fedora 29
```bash
sudo dnf config-manager --add-repo https://repos.fedarovich.com/fedora/29/qbittorrent-cli.repo
```
##### Fedora 28
```bash
sudo dnf config-manager --add-repo https://repos.fedarovich.com/fedora/28/qbittorrent-cli.repo
```
##### Fedora 27
```bash
sudo dnf config-manager --add-repo https://repos.fedarovich.com/fedora/27/qbittorrent-cli.repo
```
##### Fedora 26
```bash
sudo dnf config-manager --add-repo https://repos.fedarovich.com/fedora/26/qbittorrent-cli.repo
```

#### Step 2. Install qBittorrent CLI
```bash
sudo dnf install qbittorrent-cli
```


### CentOS
#### Step 1. Add qBittorrent CLI repository.
##### CentOS 7
```bash
curl https://repos.fedarovich.com/centos/7/qbittorrent-cli.repo -o qbittorrent-cli.repo
sudo mv qbittorrent-cli.repo /etc/yum.repos.d/
```

#### Step 2. Install qBittorrent CLI
```bash
sudo yum install qbittorrent-cli
```