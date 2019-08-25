# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) speed

Manages speed limits.

### Usage:

```
qbt server settings speed [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--download `*`<SPEED>`*` `<br/>`-d `*`<SPEED>`*` ` | Download speed limit (bytes/s). Pass 0 to disable the limit. |
| `--upload `*`<SPEED>`*` `<br/>`-u `*`<SPEED>`*` ` | Upload speed limit (bytes/s). Pass 0 to disable the limit. |
| `--alt-download `*`<SPEED>`*` `<br/>`-D `*`<SPEED>`*` ` | Alternative download speed limit (bytes/s). Pass 0 to disable the limit. |
| `--alt-upload `*`<SPEED>`*` `<br/>`-U `*`<SPEED>`*` ` | Alternative upload speed limit (bytes/s). Pass 0 to disable the limit. |
| `--enable-scheduler `*`<BOOL>`*` `<br/>`-s `*`<BOOL>`*` ` | Apply alternative limits with scheduler |
| `--from `*`<TIME>`*` `<br/>`-f `*`<TIME>`*` ` | Apply alternative limits from time. Use either your local format or HH:mm |
| `--to `*`<TIME>`*` `<br/>`-t `*`<TIME>`*` ` | Apply alternative limits to time. Use either your local format or HH:mm |
| `--day `*`<DAY>`*` `<br/>`-S `*`<DAY>`*` ` | Apply alternative limits on day (Every \| Weekday \| Weekend \| Monday \| Tuesday \| Wednesday \| Thursday \| Friday \| Saturday \| Sunday) |
| `--limit-utp `*`<BOOL>`*` `<br/>`-m `*`<BOOL>`*` ` | Apply rate limit to uTP protocol |
| `--limit-tcp `*`<BOOL>`*` `<br/>`-o `*`<BOOL>`*` ` | Apply rate limit to TCP overhead |
| `--limit-lan `*`<BOOL>`*` `<br/>`-l `*`<BOOL>`*` ` | Apply rate limit to peers on LAN |
| `--format `*`<OBJECT_FORMAT>`*` `<br/>`-F `*`<OBJECT_FORMAT>`*` ` | Output format: list \| csv \| json \| property |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.

See https://github.com/fedarovich/qbittorrent-cli/wiki/Output-Formats for more information about output formats.

