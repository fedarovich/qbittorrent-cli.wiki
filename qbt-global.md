# Command Reference
## [qbt](qbt) global

Gets or sets global qBittorrent settings.

### Usage:

```
qbt global [options] [command]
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
| [info](qbt-global-info) |  | Gets the global transfer info. |
| [limit](qbt-global-limit) |  | Gets or sets global download and upload speed limits. |
| [save-path](qbt-global-save-path) |  | Gets the default folder for downloaded torrents. |


Run `qbt global [command] --help` for more information about a command.
