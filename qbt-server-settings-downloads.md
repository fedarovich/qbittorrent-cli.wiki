# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) downloads

Manages folders and options for downloads.

### Usage:

```
qbt server settings downloads [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--save-folder `*`<PATH>`*` `<br/>`-s `*`<PATH>`*` ` | Default folder for downloaded files. |
| `--temp-folder `*`<PATH>`*` `<br/>`-t `*`<PATH>`*` ` | Folder for incomplete files. |
| `--temp-folder-enabled `*`<BOOL>`*` `<br/>`-T `*`<BOOL>`*` ` | Enable/disable folder for incomplete files. |
| `--preallocate `*`<BOOL>`*` `<br/>`-p `*`<BOOL>`*` ` | Preallocate disk space for files. |
| `--append-extension `*`<BOOL>`*` `<br/>`-x `*`<BOOL>`*` ` | Append .!bq extension to incomplete files. |
| `--export-folder `*`<PATH>`*` `<br/>`-e `*`<PATH>`*` ` | Folder to copy .torrent files to. |
| `--finished-folder `*`<PATH>`*` `<br/>`-f `*`<PATH>`*` ` | Folder to copy finished .torrent files to. |
| `--autorun-program `*`<CMD>`*` `<br/>`-a `*`<CMD>`*` ` | Path to the program to run for the complete torrent and its parameters. |
| `--autorun-enabled `*`<BOOL>`*` `<br/>`-A `*`<BOOL>`*` ` | Enable/disables running external program for the complete torrent. |
| `--create-subfolder `*`<BOOL>`*` `<br/>`-S `*`<BOOL>`*` ` | Create subfolder for multi-file torrents |
| `--add-paused `*`<BOOL>`*` `<br/>`-P `*`<BOOL>`*` ` | Add new torrents in paused state |
| `--delete-torrent-file `*`<VALUE>`*` `<br/>`-d `*`<VALUE>`*` ` | Delete .torrent files after added (Never \| IfAdded \| Always) |
| `--format `*`<OBJECT_FORMAT>`*` `<br/>`-F `*`<OBJECT_FORMAT>`*` ` | Output format: list \| csv \| json \| property |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.

See https://github.com/fedarovich/qbittorrent-cli/wiki/Output-Formats for more information about output formats.

