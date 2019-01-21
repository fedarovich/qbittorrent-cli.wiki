# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) [authentication](qbt-server-settings-authentication) [whitelist](qbt-server-settings-authentication-whitelist) whitelist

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

| Argument | Description |
| -------- | ----------- |
| `NET_1 NET2 ... NET_N` | IP subnets to add. |


### Options

| Option | Description |
| ------ | ----------- |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

