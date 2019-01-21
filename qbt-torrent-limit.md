# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) limit

Gets or sets download and upload speed limits.

### Usage:

```
qbt torrent limit [options] [command]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |


### Commands

| Command | Aliases | Description |
| ------- | ------  | ----------- |
| [download](qbt-torrent-limit-download) |  | Gets or sets torrent download speed limit. |
| [upload](qbt-torrent-limit-upload) |  | Gets or sets torrent upload speed limit. |


Run `qbt torrent limit [command] --help` for more information about a command.
