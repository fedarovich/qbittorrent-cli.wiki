# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) [authentication](qbt-server-settings-authentication) whitelist

Manages authentication bypass whitelist.

### Usage:

```
qbt server settings authentication whitelist [options] [command]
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
| [clear](qbt-server-settings-authentication-whitelist-clear) |  | Deletes all IP subnets from authentication bypass whitelist. |
| [delete](qbt-server-settings-authentication-whitelist-delete) |  | Deletes IP subnets from authentication bypass whitelist. |
| [list](qbt-server-settings-authentication-whitelist-list) |  | Shows authentication bypass whitelist. |
| [whitelist](qbt-server-settings-authentication-whitelist-whitelist) | white-list<br/>wl | Adds IP subnets to authentication bypass whitelist. |


Run `qbt server settings authentication whitelist [command] --help` for more information about a command.
