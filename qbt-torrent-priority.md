# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) priority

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
| [down](qbt-torrent-priority-down) |  | Decreases torrent priority. |
| [max](qbt-torrent-priority-max) |  | Sets maximal torrent priority. |
| [min](qbt-torrent-priority-min) |  | Sets minimal torrent priority. |
| [up](qbt-torrent-priority-up) |  | Increases torrent priority. |


Run `qbt torrent priority [command] --help` for more information about a command.
