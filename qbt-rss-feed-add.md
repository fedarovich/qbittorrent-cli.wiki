# Command Reference
## [qbt](qbt) [rss](qbt-rss) [feed](qbt-rss-feed) add

Adds the RSS feed or folder.

### Usage:

```
qbt rss feed add [options] [command]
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
| [feed](qbt-rss-feed-add-feed) | url | Adds the RSS feed. |
| [folder](qbt-rss-feed-add-folder) |  | Adds the RSS folder. |


Run `qbt rss feed add [command] --help` for more information about a command.
### Details

This command is experimental. It may have errors and its behavior may change in future.
