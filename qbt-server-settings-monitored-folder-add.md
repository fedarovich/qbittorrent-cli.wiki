# Command Reference
## [qbt](qbt.md) [server](qbt-server.md) [settings](qbt-server-settings.md) [monitored-folder](qbt-server-settings-monitored-folder.md) add

Adds or updates a monitored folder.

### Usage:

```
qbt server settings monitored-folder add [arguments] [options]
```


### Arguments

| Option | Description |
| ------ | ----------- |
| `folder` | The path to the folder to monitor. |


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--save-to-monitored` | `-m` |  | Save to monitored folder. |
| `--save-to-default` | `-d` |  | Save to default folder. |
| `--save-to <`*`PATH`*`>` | `-s <`*`PATH`*`>` |  | Save to the specified path. |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |

