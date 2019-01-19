# Command Reference
## [qbt](qbt.md) [server](qbt-server.md) [settings](qbt-server-settings.md) ip-filter

Manages IP filter.

### Usage:

```
qbt server settings ip-filter [options] [command]
```

```
qbt server settings ipfilter [options] [command]
```


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--enabled <`*`BOOL`*`>` | `-e <`*`BOOL`*`>` |  | Enables/disables IP filter |
| `--filter <`*`PATH`*`>` | `-f <`*`PATH`*`>` |  | Filter path (.dat, .p2p, .p2b) |
| `--filter-trackers <`*`BOOL`*`>` | `-t <`*`BOOL`*`>` |  | Apply filter to trackers |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |


### Commands

| Command | Aliases | Description |
| ------- | ------  | ----------- |
| [add](qbt-server-settings-ip-filter-add.md) |  | Adds IP addresses to the ban-list. |
| [clear](qbt-server-settings-ip-filter-clear.md) |  | Deletes all IP addresses from the ban-list. |
| [delete](qbt-server-settings-ip-filter-delete.md) |  | Deletes IP addresses from the ban-list. |
| [list](qbt-server-settings-ip-filter-list.md) |  | Lists all manually banned IP addresses. |


Run `qbt server settings ip-filter [command] --help` for more information about a command.
### Details

Run this command without options too see the current settings.
