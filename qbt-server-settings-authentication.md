# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) authentication

Manages authentication settings.

### Usage:

```
qbt server settings authentication [options] [command]
```

```
qbt server settings auth [options] [command]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--server-username <`*`USERNAME`*`>`<br/>`-u <`*`USERNAME`*`>`<br/> | qBittorrent web interface username. |
| `--server-password <`*`PASSWORD`*`>`<br/>`-p <`*`PASSWORD`*`>`<br/> | qBittorrent web interface password. |
| `--ask-server-password`<br/>`-P`<br/> | Ask for qBittorrent web interface password. |
| `--bypass-local <`*`BOOL`*`>`<br/>`-l <`*`BOOL`*`>`<br/> | Bypass authentication on localhost |
| `--bypass-whitelist <`*`BOOL`*`>`<br/>`-w <`*`BOOL`*`>`<br/> | Bypass authentication on whitelist |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |


### Commands

| Command | Aliases | Description |
| ------- | ------  | ----------- |
| [whitelist](qbt-server-settings-authentication-whitelist) |  | Manages authentication bypass whitelist. |


Run `qbt server settings authentication [command] --help` for more information about a command.
