# Command Reference
## [qbt](qbt) torrent

Manage torrents.

### Usage:

```
qbt torrent [options] [command]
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
| [add](qbt-torrent-add) |  | Adds new torrents. |
| [category](qbt-torrent-category) |  | Sets the torrent category. |
| [check](qbt-torrent-check) |  | Rechecks the torrent. |
| [content](qbt-torrent-content) |  | Shows the torrent content. Alias for "torrent file list" |
| [delete](qbt-torrent-delete) |  | Deletes the torrent. |
| [file](qbt-torrent-file) |  | Gets and manipulates torrent contents. |
| [limit](qbt-torrent-limit) |  | Gets or sets download and upload speed limits. |
| [list](qbt-torrent-list) |  | Shows the torrent list. |
| [move](qbt-torrent-move) |  | Moves the downloaded files to the other folder. |
| [options](qbt-torrent-options) |  | Sets torrent options. |
| [pause](qbt-torrent-pause) |  | Pauses the specified torrent or all torrents. |
| [peer](qbt-torrent-peer) |  | Manages torrent peers. |
| [peers](qbt-torrent-peers) |  | Show the list of torrent peers. |
| [pieces](qbt-torrent-pieces) |  | Shows the torrent pieces' hashes and states. |
| [priority](qbt-torrent-priority) |  | Changes torrent priority. |
| [properties](qbt-torrent-properties) |  | Shows the torrent properties. |
| [reannounce](qbt-torrent-reannounce) |  | Reannounces the torrent. |
| [rename](qbt-torrent-rename) |  | Renames the torrent. |
| [resume](qbt-torrent-resume) |  | Resumes the specified torrent or all torrents. |
| [share](qbt-torrent-share) | sharing<br/>seeding | Manages torrent sharing limits. |
| [tags](qbt-torrent-tags) | tag | Manages the torrent tags. |
| [tracker](qbt-torrent-tracker) |  | Gets or adds torrent trackers. |
| [web-seeds](qbt-torrent-web-seeds) | webseeds<br/>ws | Shows the torrent web seeds. |


Run `qbt torrent [command] --help` for more information about a command.
