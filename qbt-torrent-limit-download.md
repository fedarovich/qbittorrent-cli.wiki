# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) [limit](qbt-torrent-limit) download

Gets or sets torrent download speed limit.

### Usage:

```
qbt torrent limit download [arguments] [options]
```


### Arguments

| Argument | Description |
| -------- | ----------- |
| `<HASH>` | Full or partial torrent hash |


### Options

| Option | Description |
| ------ | ----------- |
| `--set <`*`VALUE`*`>`<br/>`-s <`*`VALUE`*`>`<br/> | The download speed limit in bytes/s to set. Pass 0 to remove the limit. |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

