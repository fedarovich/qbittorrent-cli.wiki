# Command Reference
## [qbt](qbt) rss

Manages RSS feeds and rules.

### Usage:

```
qbt rss [options] [command]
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
| [feed](qbt-rss-feed) |  | Manages RSS feeds. |
| [rule](qbt-rss-rule) |  | Manages RSS automatic download rules. |


Run `qbt rss [command] --help` for more information about a command.
### Details

This command is experimental. It may have errors and its behavior may change in future.
