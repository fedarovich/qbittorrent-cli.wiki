# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) [tracker](qbt-torrent-tracker) add

Adds trackers to the torrent.

### Usage:

```
qbt torrent tracker add [arguments] [options]
```


### Arguments

| Argument | Description |
| -------- | ----------- |
| `<HASH>` | Full or partial torrent hash |
| `<URL_1 URL_2 ... URL_N>` | URLs of the trackers to add. |


### Options

| Option | Description |
| ------ | ----------- |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

