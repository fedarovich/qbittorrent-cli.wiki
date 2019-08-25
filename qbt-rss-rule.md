# Command Reference
## [qbt](qbt) [rss](qbt-rss) rule

Manages RSS automatic download rules.

### Usage:

```
qbt rss rule [options] [command]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |


### Commands

| Command | Aliases | Description |
| ------- | ------  | ----------- |
| [add](qbt-rss-rule-add) |  | Adds the RSS automatic download rule. |
| [delete](qbt-rss-rule-delete) |  | Deletes RSS automatic downloading rule. |
| [list](qbt-rss-rule-list) |  | Shows RSS automatic downloading rule. |
| [rename](qbt-rss-rule-rename) |  | Renames RSS automatic downloading rule. |
| [set](qbt-rss-rule-set) | update | Changes the RSS automatic download rule. |


Run `qbt rss rule [command] --help` for more information about a command.
### Details

This command is experimental. It may have errors and its behavior may change in future.
