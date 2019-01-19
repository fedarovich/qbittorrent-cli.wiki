# Command Reference
## [qbt](qbt.md) [server](qbt-server.md) [settings](qbt-server-settings.md) queue

Manages BitTorrent queueing settings.

### Usage:

```
qbt server settings queue [options]
```


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--queueing <`*`BOOL`*`>` | `-q <`*`BOOL`*`>` |  | Enable/disable torrent queueing |
| `--max-downloads <`*`COUNT`*`>` | `-d <`*`COUNT`*`>` |  | Maximum active downloads |
| `--max-torrents <`*`COUNT`*`>` | `-t <`*`COUNT`*`>` |  | Maximum active torrents |
| `--max-uploads <`*`COUNT`*`>` | `-u <`*`COUNT`*`>` |  | Maximum active uploads |
| `--no-slow <`*`BOOL`*`>` | `-n <`*`BOOL`*`>` |  | Do not count slow torrents in these limits |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |

### Details

Run this command without options too see the current settings.
