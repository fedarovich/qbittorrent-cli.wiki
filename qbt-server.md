# Command Reference
## [qbt](qbt.md) server

Manage qBittorrent server.

### Usage:

```
qbt server [options] [command]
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
| [info](qbt-server-info.md) |  | Gets the qBittorrent server info. |
| [log](qbt-server-log.md) |  | Gets the qBittorrent log. |
| [settings](qbt-server-settings.md) |  | Manage qBittorrent server settings. |


Run `qbt server [command] --help` for more information about a command.
