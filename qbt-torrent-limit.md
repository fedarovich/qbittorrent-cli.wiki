# Command Reference
## [qbt](qbt.md) [torrent](qbt-torrent.md) limit

Gets or sets download and upload speed limits.

### Usage:

```
qbt torrent limit [options] [command]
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
| [download](qbt-torrent-limit-download.md) |  | Gets or sets torrent download speed limit. |
| [upload](qbt-torrent-limit-upload.md) |  | Gets or sets torrent upload speed limit. |


Run `qbt torrent limit [command] --help` for more information about a command.
