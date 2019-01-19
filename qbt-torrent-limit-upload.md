# Command Reference
## [qbt](qbt.md) [torrent](qbt-torrent.md) [limit](qbt-torrent-limit.md) upload

Gets or sets torrent upload speed limit.

### Usage:

```
qbt torrent limit upload [arguments] [options]
```


### Arguments

| Option | Description |
| ------ | ----------- |
| `<HASH>` | Full or partial torrent hash |


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--set <`*`VALUE`*`>` | `-s <`*`VALUE`*`>` |  | The upload speed limit in bytes/s to set. Pass 0 to remove the limit. |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |

