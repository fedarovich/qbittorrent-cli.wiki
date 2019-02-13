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
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |


### Commands

| Command | Aliases | Description |
| ------- | ------  | ----------- |
| [add](qbt-torrent-tracker-add) |  | Adds trackers to the torrent. |
| [delete](qbt-torrent-tracker-delete) |  | Deletes tracker from the torrent. |
| [edit](qbt-torrent-tracker-edit) | change | Changes URL of the torrent tracker. |
| [list](qbt-torrent-tracker-list) |  | Shows the torrent trackers. |


Run `qbt torrent tracker [command] --help` for more information about a command.
