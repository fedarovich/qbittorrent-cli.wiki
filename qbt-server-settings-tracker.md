# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) tracker

Manages additional trackers.

### Usage:

```
qbt server settings tracker [options] [command]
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
| [add](qbt-server-settings-tracker-add) |  | Adds additional trackers. |
| [clear](qbt-server-settings-tracker-clear) |  | Deletes all additional trackers. |
| [delete](qbt-server-settings-tracker-delete) |  | Deletes additional trackers. |
| [list](qbt-server-settings-tracker-list) |  | Shows the list of additional trackers. |


Run `qbt server settings tracker [command] --help` for more information about a command.
### Details

Additional trackers are automatically added to each new torrent.
