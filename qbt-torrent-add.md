# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) add

Adds new torrents.

### Usage:

```
qbt torrent add [options] [command]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |


### Commands

| Command | Aliases | Description |
| ------- | ------  | ----------- |
| [file](qbt-torrent-add-file) |  | Adds new torrents from torrent files. |
| [url](qbt-torrent-add-url) |  | Adds new torrents by URLS. |


Run `qbt torrent add [command] --help` for more information about a command.
