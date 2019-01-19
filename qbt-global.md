# Command Reference
## [qbt](qbt.md) global

Gets or sets global qBittorrent settings.

### Usage:

```
qbt global [options] [command]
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
| [info](qbt-global-info.md) |  | Gets the global transfer info. |
| [limit](qbt-global-limit.md) |  | Gets or sets global download and upload speed limits. |
| [save-path](qbt-global-save-path.md) |  | Gets the default folder for downloaded torrents. |


Run `qbt global [command] --help` for more information about a command.
