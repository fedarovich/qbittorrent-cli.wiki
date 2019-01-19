# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) [tracker](qbt-torrent-tracker) add

Adds trackers to the torrent.

### Usage:

```
qbt torrent tracker add [arguments] [options]
```


### Arguments

| Option | Description |
| ------ | ----------- |
| `<HASH>` | Full or partial torrent hash |
| `<URL_1 URL_2 ... URL_N>` | URLs of the trackers to add. |


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |

