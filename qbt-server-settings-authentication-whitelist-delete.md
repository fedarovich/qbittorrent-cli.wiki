# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) [authentication](qbt-server-settings-authentication) [whitelist](qbt-server-settings-authentication-whitelist) delete

Deletes IP subnets from authentication bypass whitelist.

### Usage:

```
qbt server settings authentication whitelist delete [arguments] [options]
```


### Arguments

| Option | Description |
| ------ | ----------- |
| `NET_1 NET2 ... NET_N` | IP subnets to add. |


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |

