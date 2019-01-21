# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) email

Manages e-mail notifications.

### Usage:

```
qbt server settings email [options]
```

```
qbt server settings e-mail [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--enabled <`*`BOOL`*`>`<br/>`-e <`*`BOOL`*`>`<br/> | Enables/disables e-mail notifications. |
| `--address <`*`ADDRESS`*`>`<br/>`-a <`*`ADDRESS`*`>`<br/> | E-mail address. |
| `--smtp <`*`SERVER`*`>`<br/>`-s <`*`SERVER`*`>`<br/> | SMTP server URL. |
| `--ssl <`*`BOOL`*`>`<br/>`-S <`*`BOOL`*`>`<br/> | Enables/disable SSL for sending e-mails. |
| `--smtp-auth <`*`BOOL`*`>`<br/>`-A <`*`BOOL`*`>`<br/> | Enables/disables sending credentials to SMTP server. |
| `--smtp-username`<br/>`-u`<br/> | SMTP server username. |
| `--smtp-password`<br/>`-p`<br/> | SMTP server password. |
| `--ask-smtp-password`<br/>`-P`<br/> | Ask user to enter SMTP server password. |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.
