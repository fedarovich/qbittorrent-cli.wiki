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
| `--folder `*`<PATH>`*` `<br/>`-f `*`<PATH>`*` ` | Download folder. |
| `--cookie `*`<COOKIE>`*` `<br/>`-C `*`<COOKIE>`*` ` | Cookie sent to download the .torrent file. |
| `--category `*`<CATEGORY>`*` `<br/>`-c `*`<CATEGORY>`*` ` | Category for the torrent. |
| `--paused`<br/>`-p` | Add torrents in the paused state. |
| `--no-check`<br/>`-n` | Skip hash checking. |
| `--create-root-folder `*`<BOOL>`*` `<br/>`-R `*`<BOOL>`*` ` | Create root folder (true/false). |
| `--rename `*`<NEW_NAME>`*` `<br/>`-r `*`<NEW_NAME>`*` ` | Rename torrent |
| `--upload-limit `*`<LIMIT>`*` `<br/>`-u `*`<LIMIT>`*` ` | Set torrent upload speed limit (bytes/second). |
| `--download-limit `*`<LIMIT>`*` `<br/>`-d `*`<LIMIT>`*` ` | Set torrent upload speed limit (bytes/second). |
| `--sequential`<br/>`-s` | Enable sequential download. |
| `--first-last-prio`<br/>`-F` | Prioritize download of the first and the last pieces. |
| `--automatic-torrent-management `*`<BOOL>`*` `<br/>`-a `*`<BOOL>`*` ` | Enable/disables automatic torrent management. Requires qBittorrent 4.1.5 or later. |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

