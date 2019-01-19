# Command Reference
## [qbt](qbt.md) [server](qbt-server.md) [settings](qbt-server-settings.md) [authentication](qbt-server-settings-authentication.md) [whitelist](qbt-server-settings-authentication-whitelist.md) whitelist

Adds IP subnets to authentication bypass whitelist.

### Usage:

```
qbt server settings authentication whitelist whitelist [arguments] [options]
```

```
qbt server settings authentication whitelist white-list [arguments] [options]
```

```
qbt server settings authentication whitelist wl [arguments] [options]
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

