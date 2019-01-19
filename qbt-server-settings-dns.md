# Command Reference
## [qbt](qbt.md) [server](qbt-server.md) [settings](qbt-server-settings.md) dns

Manages dynamic DNS settings.

### Usage:

```
qbt server settings dns [options]
```


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--enabled <`*`BOOL`*`>` | `-e <`*`BOOL`*`>` |  | Enable/disable dynamic DNS |
| `--service <`*`SERVICE`*`>` | `-s <`*`SERVICE`*`>` |  | Dynamic DNS service (DynDNS|NoIP) |
| `--domain <`*`NAME`*`>` | `-d <`*`NAME`*`>` |  | Domain name |
| `--dns-username <`*`USERNAME`*`>` | `-u <`*`USERNAME`*`>` |  | Dynamic DNS username |
| `--dns-password <`*`PASSWORD`*`>` | `-p <`*`PASSWORD`*`>` |  | Dynamic DNS password |
| `--ask-dns-password` | `-P` |  | Ask user to enter dynamic DNS password |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |

### Details

Run this command without options too see the current settings.
