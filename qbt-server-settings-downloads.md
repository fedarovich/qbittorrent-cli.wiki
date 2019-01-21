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
| `--save-folder <`*`PATH`*`>`<br/>`-s <`*`PATH`*`>`<br/> | Default folder for downloaded files. |
| `--temp-folder <`*`PATH`*`>`<br/>`-t <`*`PATH`*`>`<br/> | Folder for incomplete files. |
| `--temp-folder-enabled <`*`BOOL`*`>`<br/>`-T <`*`BOOL`*`>`<br/> | Enable/disable folder for incomplete files. |
| `--preallocate <`*`BOOL`*`>`<br/>`-p <`*`BOOL`*`>`<br/> | Preallocate disk space for files. |
| `--append-extension <`*`BOOL`*`>`<br/>`-x <`*`BOOL`*`>`<br/> | Append .!bq extension to incomplete files. |
| `--export-folder <`*`PATH`*`>`<br/>`-e <`*`PATH`*`>`<br/> | Folder to copy .torrent files to. |
| `--finished-folder <`*`PATH`*`>`<br/>`-f <`*`PATH`*`>`<br/> | Folder to copy finished .torrent files to. |
| `--autorun-program <`*`CMD`*`>`<br/>`-a <`*`CMD`*`>`<br/> | Path to the program to run for the complete torrent and its parameters. |
| `--autorun-enabled <`*`BOOL`*`>`<br/>`-A <`*`BOOL`*`>`<br/> | Enable/disables running external program for the complete torrent. |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.
