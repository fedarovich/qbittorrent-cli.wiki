# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) [tracker](qbt-torrent-tracker) edit

Changes URL of the torrent tracker.

### Usage:

```
qbt torrent tracker edit [arguments] [options]
```

```
qbt torrent tracker change [arguments] [options]
```


### Arguments

| Argument | Description |
| -------- | ----------- |
| `<HASH>` | Full or partial torrent hash |
| `<CURRENT_URL>` | Current URL of the tracker. |
| `<NEW_URL>` | New URL of the tracker. |


### Options

| Option | Description |
| ------ | ----------- |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details
qBittorrent 4.1.5 or later is required for this command.
