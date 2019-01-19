# Command Reference
## [qbt](qbt.md) torrent

Manage torrents.

### Usage:

```
qbt torrent [options] [command]
```


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |


### Commands

| Command | Aliases | Description |
| ------- | ------  | ----------- |
| [add](qbt-torrent-add.md) |  | Adds new torrents. |
| [category](qbt-torrent-category.md) |  | Sets the torrent category. |
| [check](qbt-torrent-check.md) |  | Rechecks the torrent. |
| [content](qbt-torrent-content.md) |  | Shows the torrent content. Alias for "torrent file list" |
| [delete](qbt-torrent-delete.md) |  | Deletes the torrent. |
| [file](qbt-torrent-file.md) |  | Gets and manipulates torrent contents. |
| [limit](qbt-torrent-limit.md) |  | Gets or sets download and upload speed limits. |
| [list](qbt-torrent-list.md) |  | Shows the torrent list. |
| [move](qbt-torrent-move.md) |  | Moves the downloaded files to the other folder. |
| [options](qbt-torrent-options.md) |  | Sets torrent options. |
| [pause](qbt-torrent-pause.md) |  | Pauses the specified torrent or all torrents. |
| [peers](qbt-torrent-peers.md) |  | Show the list of torrent peers. |
| [pieces](qbt-torrent-pieces.md) |  | Shows the torrent pieces' hashes and states. |
| [priority](qbt-torrent-priority.md) |  | Changes torrent priority. |
| [properties](qbt-torrent-properties.md) |  | Shows the torrent properties. |
| [rename](qbt-torrent-rename.md) |  | Renames the torrent. |
| [resume](qbt-torrent-resume.md) |  | Resumes the specified torrent or all torrents. |
| [tracker](qbt-torrent-tracker.md) |  | Gets or adds torrent trackers. |
| [web-seeds](qbt-torrent-web-seeds.md) | webseeds<br/>ws | Shows the torrent web seeds. |


Run `qbt torrent [command] --help` for more information about a command.
