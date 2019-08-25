# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) queue

Manages BitTorrent queueing settings.

### Usage:

```
qbt server settings queue [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--queueing `*`<BOOL>`*` `<br/>`-q `*`<BOOL>`*` ` | Enable/disable torrent queueing |
| `--max-downloads `*`<COUNT>`*` `<br/>`-d `*`<COUNT>`*` ` | Maximum active downloads |
| `--max-torrents `*`<COUNT>`*` `<br/>`-t `*`<COUNT>`*` ` | Maximum active torrents |
| `--max-uploads `*`<COUNT>`*` `<br/>`-u `*`<COUNT>`*` ` | Maximum active uploads |
| `--no-slow `*`<BOOL>`*` `<br/>`-n `*`<BOOL>`*` ` | Do not count slow torrents in these limits |
| `--slow-download-rate `*`<VALUE>`*` `<br/>`-D `*`<VALUE>`*` ` | Slow download rate threshold (KiB/S) |
| `--slow-upload-rate `*`<VALUE>`*` `<br/>`-U `*`<VALUE>`*` ` | Slow upload rate threshold (KiB/S) |
| `--slow-inactivity-time `*`<VALUE>`*` `<br/>`-I `*`<VALUE>`*` ` | Torrent inactivity timeout (seconds) |
| `--format `*`<OBJECT_FORMAT>`*` `<br/>`-F `*`<OBJECT_FORMAT>`*` ` | Output format: list \| csv \| json \| property |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.

See https://github.com/fedarovich/qbittorrent-cli/wiki/Output-Formats for more information about output formats.

