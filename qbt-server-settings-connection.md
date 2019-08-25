# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) connection

Manages connection settings.

### Usage:

```
qbt server settings connection [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--protocol `*`<PROTOCOL>`*` `<br/>`-b `*`<PROTOCOL>`*` ` | Bittorrent protocol: TCP, uTP, Both |
| `--listen-port `*`<PORT>`*` `<br/>`-p `*`<PORT>`*` ` | Incoming connections port. |
| `--random-port `*`<BOOL>`*` `<br/>`-r `*`<BOOL>`*` ` | Use different port on each startup. |
| `--upnp `*`<BOOL>`*` ` | Use UPnP / NAT-PMP port forwarding. |
| `--max-connections `*`<INT>`*` `<br/>`-C `*`<INT>`*` ` | Maximal number of connections. Use -1 to disable the limit. |
| `--max-connections-per-torrent `*`<INT>`*` `<br/>`-c `*`<INT>`*` ` | Maximal number of connections per torrent. Use -1 to disable the limit. |
| `--max-uploads `*`<INT>`*` `<br/>`-U `*`<INT>`*` ` | Maximal number of upload slots. Use -1 to disable the limit. |
| `--max-uploads-per-torrent `*`<INT>`*` `<br/>`-u `*`<INT>`*` ` | Maximal number of upload slots per torrent. Use -1 to disable the limit. |
| `--format `*`<OBJECT_FORMAT>`*` `<br/>`-F `*`<OBJECT_FORMAT>`*` ` | Output format: list \| csv \| json \| property |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.

See https://github.com/fedarovich/qbittorrent-cli/wiki/Output-Formats for more information about output formats.

