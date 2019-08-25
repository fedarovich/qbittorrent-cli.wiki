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

```
qbt server settings mail [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--enabled `*`<BOOL>`*` `<br/>`-e `*`<BOOL>`*` ` | Enables/disables e-mail notifications. |
| `--address `*`<ADDRESS>`*` `<br/>`-a `*`<ADDRESS>`*` ` | E-mail address. |
| `--from `*`<ADDRESS>`*` `<br/>`-f `*`<ADDRESS>`*` ` | From e-mail address. Requires qBittorrent 4.1.5 or later. |
| `--smtp `*`<SERVER>`*` `<br/>`-s `*`<SERVER>`*` ` | SMTP server URL. |
| `--ssl `*`<BOOL>`*` `<br/>`-S `*`<BOOL>`*` ` | Enables/disable SSL for sending e-mails. |
| `--smtp-auth `*`<BOOL>`*` `<br/>`-A `*`<BOOL>`*` ` | Enables/disables sending credentials to SMTP server. |
| `--smtp-username`<br/>`-u` | SMTP server username. |
| `--smtp-password`<br/>`-p` | SMTP server password. |
| `--ask-smtp-password`<br/>`-P` | Ask user to enter SMTP server password. |
| `--format `*`<OBJECT_FORMAT>`*` `<br/>`-F `*`<OBJECT_FORMAT>`*` ` | Output format: list \| csv \| json \| property |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.

See https://github.com/fedarovich/qbittorrent-cli/wiki/Output-Formats for more information about output formats.

