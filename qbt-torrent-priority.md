# Command Reference
## [qbt](qbt.md) [torrent](qbt-torrent.md) priority

Changes torrent priority.

### Usage:

```
qbt torrent priority [options] [command]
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
| [down](qbt-torrent-priority-down.md) |  | Decreases torrent priority. |
| [max](qbt-torrent-priority-max.md) |  | Sets maximal torrent priority. |
| [min](qbt-torrent-priority-min.md) |  | Sets minimal torrent priority. |
| [up](qbt-torrent-priority-up.md) |  | Increases torrent priority. |


Run `qbt torrent priority [command] --help` for more information about a command.
