# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) privacy

Manages BitTorrent privacy settings.

### Usage:

```
qbt server settings privacy [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--dht <`*`BOOL`*`>`<br/>`-d <`*`BOOL`*`>`<br/> | Enable/disable DHT |
| `--pex <`*`BOOL`*`>`<br/>`-p <`*`BOOL`*`>`<br/> | Enable/disable Peer Exchange |
| `--lpd <`*`BOOL`*`>`<br/>`-l <`*`BOOL`*`>`<br/> | Enable/disable Local Peer Discovery |
| `--encryption <`*`MODE`*`>`<br/>`-e <`*`MODE`*`>`<br/> | Encryption mode (ForceOff|Prefer|ForceOn) |
| `--anonymous <`*`BOOL`*`>`<br/>`-a <`*`BOOL`*`>`<br/> | Enable/disable anonymous mode |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.
