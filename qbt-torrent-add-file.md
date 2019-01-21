# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) [add](qbt-torrent-add) file

Adds new torrents from torrent files.

### Usage:

```
qbt torrent add file [arguments] [options]
```


### Arguments

| Argument | Description |
| -------- | ----------- |
| `<file1 file2 ... fileN>` | The list of files. |


### Options

| Option | Description |
| ------ | ----------- |
| `--folder <`*`PATH`*`>`<br/>`-f <`*`PATH`*`>`<br/> | Download folder. |
| `--cookie <`*`COOKIE`*`>`<br/><br/> | Cookie sent to download the .torrent file. |
| `--category <`*`CATEGORY`*`>`<br/>`-c <`*`CATEGORY`*`>`<br/> | Category for the torrent. |
| `--paused`<br/>`-p`<br/> | Add torrents in the paused state. |
| `--no-check`<br/><br/> | Skip hash checking. |
| `--create-root-folder <`*`BOOL`*`>`<br/><br/> | Create root folder (true/false). |
| `--rename <`*`NEW_NAME`*`>`<br/>`-r <`*`NEW_NAME`*`>`<br/> | Rename torrent |
| `--upload-limit <`*`LIMIT`*`>`<br/>`-u <`*`LIMIT`*`>`<br/> | Set torrent upload speed limit (bytes/second). |
| `--download-limit <`*`LIMIT`*`>`<br/>`-d <`*`LIMIT`*`>`<br/> | Set torrent upload speed limit (bytes/second). |
| `--sequential`<br/>`-s`<br/> | Enable sequential download. |
| `--first-last-prio`<br/><br/> | Prioritize download of the first and the last pieces. |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

