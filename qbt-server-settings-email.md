# Command Reference
## [qbt](qbt.md) [server](qbt-server.md) [settings](qbt-server-settings.md) email

Manages e-mail notifications.

### Usage:

```
qbt server settings email [options]
```

```
qbt server settings e-mail [options]
```


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--enabled <`*`BOOL`*`>` | `-e <`*`BOOL`*`>` |  | Enables/disables e-mail notifications. |
| `--address <`*`ADDRESS`*`>` | `-a <`*`ADDRESS`*`>` |  | E-mail address. |
| `--smtp <`*`SERVER`*`>` | `-s <`*`SERVER`*`>` |  | SMTP server URL. |
| `--ssl <`*`BOOL`*`>` | `-S <`*`BOOL`*`>` |  | Enables/disable SSL for sending e-mails. |
| `--smtp-auth <`*`BOOL`*`>` | `-A <`*`BOOL`*`>` |  | Enables/disables sending credentials to SMTP server. |
| `--smtp-username` | `-u` |  | SMTP server username. |
| `--smtp-password` | `-p` |  | SMTP server password. |
| `--ask-smtp-password` | `-P` |  | Ask user to enter SMTP server password. |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |

### Details

Run this command without options too see the current settings.
