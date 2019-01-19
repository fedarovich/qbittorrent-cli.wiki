# Command Reference
## [qbt](qbt.md) [server](qbt-server.md) [settings](qbt-server-settings.md) downloads

Manages folders and options for downloads.

### Usage:

```
qbt server settings downloads [options]
```


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--save-folder <`*`PATH`*`>` | `-s <`*`PATH`*`>` |  | Default folder for downloaded files. |
| `--temp-folder <`*`PATH`*`>` | `-t <`*`PATH`*`>` |  | Folder for incomplete files. |
| `--temp-folder-enabled <`*`BOOL`*`>` | `-T <`*`BOOL`*`>` |  | Enable/disable folder for incomplete files. |
| `--preallocate <`*`BOOL`*`>` | `-p <`*`BOOL`*`>` |  | Preallocate disk space for files. |
| `--append-extension <`*`BOOL`*`>` | `-x <`*`BOOL`*`>` |  | Append .!bq extension to incomplete files. |
| `--export-folder <`*`PATH`*`>` | `-e <`*`PATH`*`>` |  | Folder to copy .torrent files to. |
| `--finished-folder <`*`PATH`*`>` | `-f <`*`PATH`*`>` |  | Folder to copy finished .torrent files to. |
| `--autorun-program <`*`CMD`*`>` | `-a <`*`CMD`*`>` |  | Path to the program to run for the complete torrent and its parameters. |
| `--autorun-enabled <`*`BOOL`*`>` | `-A <`*`BOOL`*`>` |  | Enable/disables running external program for the complete torrent. |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |

### Details

Run this command without options too see the current settings.
