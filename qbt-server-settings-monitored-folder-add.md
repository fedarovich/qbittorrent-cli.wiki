# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) [monitored-folder](qbt-server-settings-monitored-folder) add

Adds or updates a monitored folder.

### Usage:

```
qbt server settings monitored-folder add [arguments] [options]
```


### Arguments

| Argument | Description |
| -------- | ----------- |
| `folder` | The path to the folder to monitor. |


### Options

| Option | Description |
| ------ | ----------- |
| `--save-to-monitored`<br/>`-m` | Save to monitored folder. |
| `--save-to-default`<br/>`-d` | Save to default folder. |
| `--save-to `*` <PATH>`*` `<br/>`-s `*` <PATH>`*` ` | Save to the specified path. |
| `--url `*` <SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*` <USERNAME>`*` ` | User name |
| `--password `*` <PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

