# Command Reference
## [qbt](qbt.md) [server](qbt-server.md) [settings](qbt-server-settings.md) web

Manages web UI and API settings.

### Usage:

```
qbt server settings web [options]
```


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--lang <`*`LANGUAGE`*`>` | `-l <`*`LANGUAGE`*`>` |  | Web UI language |
| `--address <`*`ADDRESS`*`>` | `-a <`*`ADDRESS`*`>` |  | Web interface address. Pass empty string to listen on any address. |
| `--port <`*`PORT`*`>` | `-p <`*`PORT`*`>` |  | Web interface port |
| `--domain <`*`DOMAIN`*`>` | `-d <`*`DOMAIN`*`>` |  | Web interface domain. Pass empty string to listen on any domain. |
| `--upnp <`*`BOOL`*`>` | `-u <`*`BOOL`*`>` |  | Use UPnP/NAT-PMP |
| `--https <`*`BOOL`*`>` | `-s <`*`BOOL`*`>` |  | Use HTTPS |
| `--cert <`*`PATH`*`>` | `-c <`*`PATH`*`>` |  | X509 certificate path. The certificate can be in PEM (.pem, .crt, .cer) format. |
| `--key <`*`PATH`*`>` | `-k <`*`PATH`*`>` |  | X509 certificate key path. The key must be in PEM (.key) format without encryption. |
| `--key-password <`*`PASSWORD`*`>` | `-P <`*`PASSWORD`*`>` |  | X509 certificate key password. |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |

### Details

Run this command without options too see the current settings.
