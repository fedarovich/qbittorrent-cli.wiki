# Command Reference
## [qbt](qbt.md) [torrent](qbt-torrent.md) [file](qbt-torrent-file.md) priority

Gets or sets file priority.

### Usage:

```
qbt torrent file priority [arguments] [options]
```


### Arguments

| Option | Description |
| ------ | ----------- |
| `<HASH>` | Full or partial torrent hash |


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--file <`*`FILE_ID`*`>` | `-f <`*`FILE_ID`*`>` |  | File Id. Use "torrent file list <HASH>" command to get the possible values. |
| `--set <`*`PRIORITY`*`>` | `-s <`*`PRIORITY`*`>` |  | Sets the file priority (SKIP|NORMAL|HIGH|MAXIMAL). |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |

