# Command Reference
## [qbt](qbt) server

Manage qBittorrent server.

### Usage:

```
qbt server [options] [command]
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
| [info](qbt-server-info) |  | Gets the qBittorrent server info. |
| [log](qbt-server-log) |  | Gets the qBittorrent log. |
| [settings](qbt-server-settings) |  | Manage qBittorrent server settings. |


Run `qbt server [command] --help` for more information about a command.
