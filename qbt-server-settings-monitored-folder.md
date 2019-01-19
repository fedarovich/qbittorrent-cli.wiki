# Command Reference
## [qbt](qbt.md) [server](qbt-server.md) [settings](qbt-server-settings.md) monitored-folder

Manages monitored folders.

### Usage:

```
qbt server settings monitored-folder [options] [command]
```

```
qbt server settings monitoredfolder [options] [command]
```

```
qbt server settings mf [options] [command]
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
| [add](qbt-server-settings-monitored-folder-add.md) |  | Adds or updates a monitored folder. |
| [clear](qbt-server-settings-monitored-folder-clear.md) |  | Deletes all monitored folders. |
| [delete](qbt-server-settings-monitored-folder-delete.md) |  | Deletes a monitored folder. |
| [list](qbt-server-settings-monitored-folder-list.md) |  | Shows the monitored folder list. |


Run `qbt server settings monitored-folder [command] --help` for more information about a command.
