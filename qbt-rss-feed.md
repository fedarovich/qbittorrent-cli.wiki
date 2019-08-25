# Command Reference
## [qbt](qbt) [rss](qbt-rss) feed

Manages RSS feeds.

### Usage:

```
qbt rss feed [options] [command]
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
| [add](qbt-rss-feed-add) |  | Adds the RSS feed or folder. |
| [delete](qbt-rss-feed-delete) |  | Deletes the RSS feed or folder. |
| [info](qbt-rss-feed-info) |  | Shows RSS feed information. |
| [list](qbt-rss-feed-list) |  | Shows the RSS feed list. |
| [move](qbt-rss-feed-move) | mv<br/>rename | Moves or renames the RSS feed of folder. |


Run `qbt rss feed [command] --help` for more information about a command.
### Details

This command is experimental. It may have errors and its behavior may change in future.
