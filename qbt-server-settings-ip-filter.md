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
| `--enabled <`*`BOOL`*`>`<br/>`-e <`*`BOOL`*`>`<br/> | Enables/disables IP filter |
| `--filter <`*`PATH`*`>`<br/>`-f <`*`PATH`*`>`<br/> | Filter path (.dat, .p2p, .p2b) |
| `--filter-trackers <`*`BOOL`*`>`<br/>`-t <`*`BOOL`*`>`<br/> | Apply filter to trackers |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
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
