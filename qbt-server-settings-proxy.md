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
| `--type <`*`TYPE`*`>`<br/>`-t <`*`TYPE`*`>`<br/> | Proxy type (None|Http|HttpAuth|Socks4|Socks5|Socks5Auth) |
| `--address <`*`ADDRESS`*`>`<br/>`-a <`*`ADDRESS`*`>`<br/> | Address |
| `--port <`*`PORT`*`>`<br/><br/> | Port |
| `--proxy-peer-connections <`*`BOOL`*`>`<br/>`-c <`*`BOOL`*`>`<br/> | Use proxy for peer connections |
| `--force-proxy <`*`BOOL`*`>`<br/>`-f <`*`BOOL`*`>`<br/> | Disable connections not supported by proxies |
| `--proxy-username <`*`USERNAME`*`>`<br/>`-u <`*`USERNAME`*`>`<br/> | Proxy username |
| `--proxy-password <`*`PASSWORD`*`>`<br/>`-p <`*`PASSWORD`*`>`<br/> | Proxy password |
| `--ask-proxy-password`<br/>`-P`<br/> | Ask user to enter SMTP server password. |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.
