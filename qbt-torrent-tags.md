# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) tags

Manages the torrent tags.

### Usage:

```
qbt torrent tags [options] [command]
```

```
qbt torrent tag [options] [command]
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
| [add](qbt-torrent-tags-add) |  | Adds the tags to the torrent. |
| [clear](qbt-torrent-tags-clear) |  | Clears the tags from the torrent. |
| [delete](qbt-torrent-tags-delete) | remove | Removes the tags from the torrent. |
| [list](qbt-torrent-tags-list) |  | Shows the list of torrent tags. |


Run `qbt torrent tags [command] --help` for more information about a command.
