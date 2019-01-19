# Command Reference
## [qbt](qbt.md) [server](qbt-server.md) [settings](qbt-server-settings.md) tracker

Manages additional trackers.

### Usage:

```
qbt server settings tracker [options] [command]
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
| [add](qbt-server-settings-tracker-add.md) |  | Adds additional trackers. |
| [clear](qbt-server-settings-tracker-clear.md) |  | Deletes all additional trackers. |
| [delete](qbt-server-settings-tracker-delete.md) |  | Deletes additional trackers. |
| [list](qbt-server-settings-tracker-list.md) |  | Shows the list of additional trackers. |


Run `qbt server settings tracker [command] --help` for more information about a command.
### Details

Additional trackers are automatically added to each new torrent.
