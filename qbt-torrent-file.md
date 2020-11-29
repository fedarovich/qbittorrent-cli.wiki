# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) file

Gets and manipulates torrent contents.

### Usage:

```
qbt torrent file [options] [command]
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
| [list](qbt-torrent-file-list) |  | Gets the torrent contents. |
| [priority](qbt-torrent-file-priority) |  | Gets or sets file priority. |
| [rename](qbt-torrent-file-rename) |  | Renames the file. |


Run `qbt torrent file [command] --help` for more information about a command.
