# Command Reference
## [qbt](qbt.md) [server](qbt-server.md) [settings](qbt-server-settings.md) privacy

Manages BitTorrent privacy settings.

### Usage:

```
qbt server settings privacy [options]
```


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--dht <`*`BOOL`*`>` | `-d <`*`BOOL`*`>` |  | Enable/disable DHT |
| `--pex <`*`BOOL`*`>` | `-p <`*`BOOL`*`>` |  | Enable/disable Peer Exchange |
| `--lpd <`*`BOOL`*`>` | `-l <`*`BOOL`*`>` |  | Enable/disable Local Peer Discovery |
| `--encryption <`*`MODE`*`>` | `-e <`*`MODE`*`>` |  | Encryption mode (ForceOff|Prefer|ForceOn) |
| `--anonymous <`*`BOOL`*`>` | `-a <`*`BOOL`*`>` |  | Enable/disable anonymous mode |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |

### Details

Run this command without options too see the current settings.
