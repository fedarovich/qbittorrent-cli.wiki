# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) proxy

Manages proxy settings.

### Usage:

```
qbt server settings proxy [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--type `*`<TYPE>`*` `<br/>`-t `*`<TYPE>`*` ` | Proxy type (None \| Http \| HttpAuth \| Socks4 \| Socks5 \| Socks5Auth) |
| `--address `*`<ADDRESS>`*` `<br/>`-a `*`<ADDRESS>`*` ` | Address |
| `--port `*`<PORT>`*` ` | Port |
| `--proxy-peer-connections `*`<BOOL>`*` `<br/>`-c `*`<BOOL>`*` ` | Use proxy for peer connections |
| `--force-proxy `*`<BOOL>`*` `<br/>`-f `*`<BOOL>`*` ` | Disable connections not supported by proxies |
| `--proxy-username `*`<USERNAME>`*` `<br/>`-u `*`<USERNAME>`*` ` | Proxy username |
| `--proxy-password `*`<PASSWORD>`*` `<br/>`-p `*`<PASSWORD>`*` ` | Proxy password |
| `--ask-proxy-password`<br/>`-P` | Ask user to enter SMTP server password. |
| `--format `*`<OBJECT_FORMAT>`*` `<br/>`-F `*`<OBJECT_FORMAT>`*` ` | Output format: list \| csv \| json \| property |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.

See https://github.com/fedarovich/qbittorrent-cli/wiki/Output-Formats for more information about output formats.

