# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) priority

Changes torrent priority.

### Usage:

```
qbt torrent priority [options] [command]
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
| [down](qbt-torrent-priority-down) |  | Decreases torrent priority. |
| [max](qbt-torrent-priority-max) |  | Sets maximal torrent priority. |
| [min](qbt-torrent-priority-min) |  | Sets minimal torrent priority. |
| [up](qbt-torrent-priority-up) |  | Increases torrent priority. |


Run `qbt torrent priority [command] --help` for more information about a command.
