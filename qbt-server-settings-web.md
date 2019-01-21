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
| `--lang <`*`LANGUAGE`*`>`<br/>`-l <`*`LANGUAGE`*`>`<br/> | Web UI language |
| `--address <`*`ADDRESS`*`>`<br/>`-a <`*`ADDRESS`*`>`<br/> | Web interface address. Pass empty string to listen on any address. |
| `--port <`*`PORT`*`>`<br/>`-p <`*`PORT`*`>`<br/> | Web interface port |
| `--domain <`*`DOMAIN`*`>`<br/>`-d <`*`DOMAIN`*`>`<br/> | Web interface domain. Pass empty string to listen on any domain. |
| `--upnp <`*`BOOL`*`>`<br/>`-u <`*`BOOL`*`>`<br/> | Use UPnP/NAT-PMP |
| `--https <`*`BOOL`*`>`<br/>`-s <`*`BOOL`*`>`<br/> | Use HTTPS |
| `--cert <`*`PATH`*`>`<br/>`-c <`*`PATH`*`>`<br/> | X509 certificate path. The certificate can be in PEM (.pem, .crt, .cer) format. |
| `--key <`*`PATH`*`>`<br/>`-k <`*`PATH`*`>`<br/> | X509 certificate key path. The key must be in PEM (.key) format without encryption. |
| `--key-password <`*`PASSWORD`*`>`<br/>`-P <`*`PASSWORD`*`>`<br/> | X509 certificate key password. |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.
