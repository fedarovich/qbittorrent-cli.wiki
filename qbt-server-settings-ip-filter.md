# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) ip-filter

Manages IP filter.

### Usage:

```
qbt server settings ip-filter [options] [command]
```

```
qbt server settings ipfilter [options] [command]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--enabled `*`<BOOL>`*` `<br/>`-e `*`<BOOL>`*` ` | Enables/disables IP filter |
| `--filter `*`<PATH>`*` `<br/>`-f `*`<PATH>`*` ` | Filter path (.dat, .p2p, .p2b) |
| `--filter-trackers `*`<BOOL>`*` `<br/>`-t `*`<BOOL>`*` ` | Apply filter to trackers |
| `--format `*`<OBJECT_FORMAT>`*` `<br/>`-F `*`<OBJECT_FORMAT>`*` ` | Output format: list \| csv \| json \| property |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |


### Commands

| Command | Aliases | Description |
| ------- | ------  | ----------- |
| [add](qbt-server-settings-ip-filter-add) |  | Adds IP addresses to the ban-list. |
| [clear](qbt-server-settings-ip-filter-clear) |  | Deletes all IP addresses from the ban-list. |
| [delete](qbt-server-settings-ip-filter-delete) |  | Deletes IP addresses from the ban-list. |
| [list](qbt-server-settings-ip-filter-list) |  | Lists all manually banned IP addresses. |


Run `qbt server settings ip-filter [command] --help` for more information about a command.
### Details

Run this command without options too see the current settings.

See https://github.com/fedarovich/qbittorrent-cli/wiki/Output-Formats for more information about output formats.

