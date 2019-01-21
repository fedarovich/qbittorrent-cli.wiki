# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) queue

Manages BitTorrent queueing settings.

### Usage:

```
qbt server settings queue [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--queueing <`*`BOOL`*`>`<br/>`-q <`*`BOOL`*`>`<br/> | Enable/disable torrent queueing |
| `--max-downloads <`*`COUNT`*`>`<br/>`-d <`*`COUNT`*`>`<br/> | Maximum active downloads |
| `--max-torrents <`*`COUNT`*`>`<br/>`-t <`*`COUNT`*`>`<br/> | Maximum active torrents |
| `--max-uploads <`*`COUNT`*`>`<br/>`-u <`*`COUNT`*`>`<br/> | Maximum active uploads |
| `--no-slow <`*`BOOL`*`>`<br/>`-n <`*`BOOL`*`>`<br/> | Do not count slow torrents in these limits |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.
