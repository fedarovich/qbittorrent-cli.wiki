# Command Reference
## [qbt](qbt.md) [torrent](qbt-torrent.md) tracker

Gets or adds torrent trackers.

### Usage:

```
qbt torrent tracker [options] [command]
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
| [add](qbt-torrent-tracker-add.md) |  | Adds trackers to the torrent. |
| [list](qbt-torrent-tracker-list.md) |  | Shows the torrent trackers. |


Run `qbt torrent tracker [command] --help` for more information about a command.
