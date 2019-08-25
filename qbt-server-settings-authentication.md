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
| `--server-username `*`<USERNAME>`*` `<br/>`-u `*`<USERNAME>`*` ` | qBittorrent web interface username. |
| `--server-password `*`<PASSWORD>`*` `<br/>`-p `*`<PASSWORD>`*` ` | qBittorrent web interface password. |
| `--ask-server-password`<br/>`-P` | Ask for qBittorrent web interface password. |
| `--bypass-local `*`<BOOL>`*` `<br/>`-l `*`<BOOL>`*` ` | Bypass authentication on localhost |
| `--bypass-whitelist `*`<BOOL>`*` `<br/>`-w `*`<BOOL>`*` ` | Bypass authentication on whitelist |
| `--format `*`<OBJECT_FORMAT>`*` `<br/>`-F `*`<OBJECT_FORMAT>`*` ` | Output format: list \| csv \| json \| property |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |


### Commands

| Command | Aliases | Description |
| ------- | ------  | ----------- |
| [whitelist](qbt-server-settings-authentication-whitelist) |  | Manages authentication bypass whitelist. |


Run `qbt server settings authentication [command] --help` for more information about a command.
### Details

Run this command without options too see the current settings.

See https://github.com/fedarovich/qbittorrent-cli/wiki/Output-Formats for more information about output formats.

