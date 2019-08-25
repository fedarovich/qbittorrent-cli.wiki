# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) privacy

Manages BitTorrent privacy settings.

### Usage:

```
qbt server settings privacy [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--dht `*`<BOOL>`*` `<br/>`-d `*`<BOOL>`*` ` | Enable/disable DHT |
| `--pex `*`<BOOL>`*` `<br/>`-p `*`<BOOL>`*` ` | Enable/disable Peer Exchange |
| `--lpd `*`<BOOL>`*` `<br/>`-l `*`<BOOL>`*` ` | Enable/disable Local Peer Discovery |
| `--encryption `*`<MODE>`*` `<br/>`-e `*`<MODE>`*` ` | Encryption mode (ForceOff \| Prefer \| ForceOn) |
| `--anonymous `*`<BOOL>`*` `<br/>`-a `*`<BOOL>`*` ` | Enable/disable anonymous mode |
| `--format `*`<OBJECT_FORMAT>`*` `<br/>`-F `*`<OBJECT_FORMAT>`*` ` | Output format: list \| csv \| json \| property |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.

See https://github.com/fedarovich/qbittorrent-cli/wiki/Output-Formats for more information about output formats.

