# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) web

Manages web UI and API settings.

### Usage:

```
qbt server settings web [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--lang `*`<LANGUAGE>`*` `<br/>`-l `*`<LANGUAGE>`*` ` | Web UI language |
| `--address `*`<ADDRESS>`*` `<br/>`-a `*`<ADDRESS>`*` ` | Web interface address. Pass empty string to listen on any address. |
| `--port `*`<PORT>`*` `<br/>`-p `*`<PORT>`*` ` | Web interface port |
| `--domain `*`<DOMAIN>`*` `<br/>`-d `*`<DOMAIN>`*` ` | Web interface domain. Pass empty string to listen on any domain. |
| `--upnp `*`<BOOL>`*` `<br/>`-u `*`<BOOL>`*` ` | Use UPnP/NAT-PMP |
| `--https `*`<BOOL>`*` `<br/>`-s `*`<BOOL>`*` ` | Use HTTPS |
| `--cert `*`<PATH>`*` `<br/>`-c `*`<PATH>`*` ` | X509 certificate path. The certificate can be in PEM (.pem, .crt, .cer) format. |
| `--key `*`<PATH>`*` `<br/>`-k `*`<PATH>`*` ` | X509 certificate key path. The key must be in PEM (.key) format without encryption. |
| `--key-password `*`<PASSWORD>`*` `<br/>`-P `*`<PASSWORD>`*` ` | X509 certificate key password. |
| `--alt-ui `*`<BOOL>`*` `<br/>`-A `*`<BOOL>`*` ` | Enables/Disables alternative web UI. Requires qBittorrent 4.1.5 or later. |
| `--alt-ui-path `*`<PATH>`*` `<br/>`-U `*`<PATH>`*` ` | Alternative web UI path. Requires qBittorrent 4.1.5 or later. |
| `--format `*`<OBJECT_FORMAT>`*` `<br/>`-F `*`<OBJECT_FORMAT>`*` ` | Output format: list \| csv \| json \| property |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.

See https://github.com/fedarovich/qbittorrent-cli/wiki/Output-Formats for more information about output formats.

