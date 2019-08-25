# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) dns

Manages dynamic DNS settings.

### Usage:

```
qbt server settings dns [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--enabled `*`<BOOL>`*` `<br/>`-e `*`<BOOL>`*` ` | Enable/disable dynamic DNS |
| `--service `*`<SERVICE>`*` `<br/>`-s `*`<SERVICE>`*` ` | Dynamic DNS service (DynDNS \| NoIP) |
| `--domain `*`<NAME>`*` `<br/>`-d `*`<NAME>`*` ` | Domain name |
| `--dns-username `*`<USERNAME>`*` `<br/>`-u `*`<USERNAME>`*` ` | Dynamic DNS username |
| `--dns-password `*`<PASSWORD>`*` `<br/>`-p `*`<PASSWORD>`*` ` | Dynamic DNS password |
| `--ask-dns-password`<br/>`-P` | Ask user to enter dynamic DNS password |
| `--format `*`<OBJECT_FORMAT>`*` `<br/>`-F `*`<OBJECT_FORMAT>`*` ` | Output format: list \| csv \| json \| property |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.

See https://github.com/fedarovich/qbittorrent-cli/wiki/Output-Formats for more information about output formats.

