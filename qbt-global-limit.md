# Command Reference
## [qbt](qbt) [global](qbt-global) limit

Gets or sets global download and upload speed limits.

### Usage:

```
qbt global limit [options] [command]
```


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |


### Commands

| Command | Aliases | Description |
| ------- | ------  | ----------- |
| [alternative](qbt-global-limit-alternative) |  | Enables/disables alternative speed mode. |
| [download](qbt-global-limit-download) |  | Gets or sets global download speed limit. |
| [upload](qbt-global-limit-upload) |  | Gets or sets global upload speed limit. |


Run `qbt global limit [command] --help` for more information about a command.
