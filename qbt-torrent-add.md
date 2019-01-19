# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) add

Adds new torrents.

### Usage:

```
qbt torrent add [options] [command]
```


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |


### Commands

| Command | Aliases | Description |
| ------- | ------  | ----------- |
| [file](qbt-torrent-add-file) |  | Adds new torrents from torrent files. |
| [url](qbt-torrent-add-url) |  | Adds new torrents by URLS. |


Run `qbt torrent add [command] --help` for more information about a command.
