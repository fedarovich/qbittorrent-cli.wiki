# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) seeding

Manages BitTorrent seeding settings.

### Usage:

```
qbt server settings seeding [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--max-ratio-enabled `*`<BOOL>`*` `<br/>`-R `*`<BOOL>`*` ` | Enable/disable maximal ratio limit |
| `--max-ratio `*`<VALUE>`*` `<br/>`-r `*`<VALUE>`*` ` | Maximal ratio |
| `--max-seeding-time-enabled `*`<BOOL>`*` `<br/>`-S `*`<BOOL>`*` ` | Enable/disable maximal seeding time limit |
| `--max-seeding-time `*`<MINUTES>`*` `<br/>`-s `*`<MINUTES>`*` ` | Maximal seeding time in minutes |
| `--action `*`<ACTION>`*` `<br/>`-a `*`<ACTION>`*` ` | Action to perform when maximal ratio or seeding time limit is reached (Pause \| Remove) |
| `--format `*`<OBJECT_FORMAT>`*` `<br/>`-F `*`<OBJECT_FORMAT>`*` ` | Output format: list \| csv \| json \| property |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.

See https://github.com/fedarovich/qbittorrent-cli/wiki/Output-Formats for more information about output formats.

