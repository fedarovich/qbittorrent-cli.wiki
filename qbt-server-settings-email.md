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
| `--enabled `*` <BOOL>`*` `<br/>`-e `*` <BOOL>`*` ` | Enables/disables e-mail notifications. |
| `--address `*` <ADDRESS>`*` `<br/>`-a `*` <ADDRESS>`*` ` | E-mail address. |
| `--smtp `*` <SERVER>`*` `<br/>`-s `*` <SERVER>`*` ` | SMTP server URL. |
| `--ssl `*` <BOOL>`*` `<br/>`-S `*` <BOOL>`*` ` | Enables/disable SSL for sending e-mails. |
| `--smtp-auth `*` <BOOL>`*` `<br/>`-A `*` <BOOL>`*` ` | Enables/disables sending credentials to SMTP server. |
| `--smtp-username`<br/>`-u` | SMTP server username. |
| `--smtp-password`<br/>`-p` | SMTP server password. |
| `--ask-smtp-password`<br/>`-P` | Ask user to enter SMTP server password. |
| `--url `*` <SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*` <USERNAME>`*` ` | User name |
| `--password `*` <PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.
