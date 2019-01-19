# Command Reference
## [qbt](qbt.md) [server](qbt-server.md) [settings](qbt-server-settings.md) proxy

Manages proxy settings.

### Usage:

```
qbt server settings proxy [options]
```


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--type <`*`TYPE`*`>` | `-t <`*`TYPE`*`>` |  | Proxy type (None|Http|HttpAuth|Socks4|Socks5|Socks5Auth) |
| `--address <`*`ADDRESS`*`>` | `-a <`*`ADDRESS`*`>` |  | Address |
| `--port <`*`PORT`*`>` |  |  | Port |
| `--proxy-peer-connections <`*`BOOL`*`>` | `-c <`*`BOOL`*`>` |  | Use proxy for peer connections |
| `--force-proxy <`*`BOOL`*`>` | `-f <`*`BOOL`*`>` |  | Disable connections not supported by proxies |
| `--proxy-username <`*`USERNAME`*`>` | `-u <`*`USERNAME`*`>` |  | Proxy username |
| `--proxy-password <`*`PASSWORD`*`>` | `-p <`*`PASSWORD`*`>` |  | Proxy password |
| `--ask-proxy-password` | `-P` |  | Ask user to enter SMTP server password. |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |

### Details

Run this command without options too see the current settings.
