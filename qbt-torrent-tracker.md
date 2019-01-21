# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) tracker

Gets or adds torrent trackers.

### Usage:

```
qbt torrent tracker [options] [command]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |


### Commands

| Command | Aliases | Description |
| ------- | ------  | ----------- |
| [add](qbt-torrent-tracker-add) |  | Adds trackers to the torrent. |
| [list](qbt-torrent-tracker-list) |  | Shows the torrent trackers. |


Run `qbt torrent tracker [command] --help` for more information about a command.
