# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) [peer](qbt-torrent-peer) add

Adds peers to the torrent.

### Usage:

```
qbt torrent peer add [arguments] [options]
```


### Arguments

| Argument | Description |
| -------- | ----------- |
| `<HASH>` | Full or partial torrent hash |
| `PEER_1 PEER_2 ... PEER_N` | The peers to add. Each peer must be in format IP:PORT. |


### Options

| Option | Description |
| ------ | ----------- |
| `--verbose`<br/>`-V` | Show verbose results. |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

