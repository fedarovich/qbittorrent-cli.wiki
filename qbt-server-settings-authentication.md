# Command Reference
## [qbt](qbt.md) [server](qbt-server.md) [settings](qbt-server-settings.md) authentication

Manages authentication settings.

### Usage:

```
qbt server settings authentication [options] [command]
```

```
qbt server settings auth [options] [command]
```


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--server-username <`*`USERNAME`*`>` | `-u <`*`USERNAME`*`>` |  | qBittorrent web interface username. |
| `--server-password <`*`PASSWORD`*`>` | `-p <`*`PASSWORD`*`>` |  | qBittorrent web interface password. |
| `--ask-server-password` | `-P` |  | Ask for qBittorrent web interface password. |
| `--bypass-local <`*`BOOL`*`>` | `-l <`*`BOOL`*`>` |  | Bypass authentication on localhost |
| `--bypass-whitelist <`*`BOOL`*`>` | `-w <`*`BOOL`*`>` |  | Bypass authentication on whitelist |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |


### Commands

| Command | Aliases | Description |
| ------- | ------  | ----------- |
| [whitelist](qbt-server-settings-authentication-whitelist.md) |  | Manages authentication bypass whitelist. |


Run `qbt server settings authentication [command] --help` for more information about a command.
