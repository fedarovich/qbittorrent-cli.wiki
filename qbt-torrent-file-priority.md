# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) [file](qbt-torrent-file) priority

Gets or sets file priority.

### Usage:

```
qbt torrent file priority [arguments] [options]
```


### Arguments

| Argument | Description |
| -------- | ----------- |
| `<HASH>` | Full or partial torrent hash |


### Options

| Option | Description |
| ------ | ----------- |
| `--file `*`<FILE_ID>`*` `<br/>`-f `*`<FILE_ID>`*` ` | File Id. Use "torrent file list <HASH>" command to get the possible values. |
| `--set `*`<PRIORITY>`*` `<br/>`-s `*`<PRIORITY>`*` ` | Sets the file priority (SKIP \| NORMAL \| HIGH \| MAXIMAL). |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

