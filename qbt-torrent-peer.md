# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) peer

Manages torrent peers.

### Usage:

```
qbt torrent peer [options] [command]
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
| [add](qbt-torrent-peer-add) |  | Adds peers to the torrent. |
| [list](qbt-torrent-peer-list) |  | Shows the list of torrent peers. |


Run `qbt torrent peer [command] --help` for more information about a command.
