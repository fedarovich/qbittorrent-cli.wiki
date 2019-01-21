# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) monitored-folder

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
| [add](qbt-server-settings-monitored-folder-add) |  | Adds or updates a monitored folder. |
| [clear](qbt-server-settings-monitored-folder-clear) |  | Deletes all monitored folders. |
| [delete](qbt-server-settings-monitored-folder-delete) |  | Deletes a monitored folder. |
| [list](qbt-server-settings-monitored-folder-list) |  | Shows the monitored folder list. |


Run `qbt server settings monitored-folder [command] --help` for more information about a command.
