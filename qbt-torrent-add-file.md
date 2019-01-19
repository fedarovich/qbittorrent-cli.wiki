# Command Reference
## [qbt](qbt.md) [torrent](qbt-torrent.md) [add](qbt-torrent-add.md) file

Adds new torrents from torrent files.

### Usage:

```
qbt torrent add file [arguments] [options]
```


### Arguments

| Option | Description |
| ------ | ----------- |
| `<file1 file2 ... fileN>` | The list of files. |


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--folder <`*`PATH`*`>` | `-f <`*`PATH`*`>` |  | Download folder. |
| `--cookie <`*`COOKIE`*`>` |  |  | Cookie sent to download the .torrent file. |
| `--category <`*`CATEGORY`*`>` | `-c <`*`CATEGORY`*`>` |  | Category for the torrent. |
| `--paused` | `-p` |  | Add torrents in the paused state. |
| `--no-check` |  |  | Skip hash checking. |
| `--create-root-folder <`*`BOOL`*`>` |  |  | Create root folder (true/false). |
| `--rename <`*`NEW_NAME`*`>` | `-r <`*`NEW_NAME`*`>` |  | Rename torrent |
| `--upload-limit <`*`LIMIT`*`>` | `-u <`*`LIMIT`*`>` |  | Set torrent upload speed limit (bytes/second). |
| `--download-limit <`*`LIMIT`*`>` | `-d <`*`LIMIT`*`>` |  | Set torrent upload speed limit (bytes/second). |
| `--sequential` | `-s` |  | Enable sequential download. |
| `--first-last-prio` |  |  | Prioritize download of the first and the last pieces. |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |

