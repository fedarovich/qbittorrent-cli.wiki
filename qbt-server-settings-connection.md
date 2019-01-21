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
| `--protocol <`*`PROTOCOL`*`>`<br/>`-b <`*`PROTOCOL`*`>`<br/> | Bittorrent protocol: TCP, uTP, Both |
| `--listen-port <`*`PORT`*`>`<br/>`-p <`*`PORT`*`>`<br/> | Incoming connections port. |
| `--random-port <`*`BOOL`*`>`<br/>`-r <`*`BOOL`*`>`<br/> | Use different port on each startup. |
| `--upnp <`*`BOOL`*`>`<br/><br/> | Use UPnP / NAT-PMP port forwarding. |
| `--max-connections <`*`INT`*`>`<br/>`-C <`*`INT`*`>`<br/> | Maximal number of connections. Use -1 to disable the limit. |
| `--max-connections-per-torrent <`*`INT`*`>`<br/>`-c <`*`INT`*`>`<br/> | Maximal number of connections per torrent. Use -1 to disable the limit. |
| `--max-uploads <`*`INT`*`>`<br/>`-U <`*`INT`*`>`<br/> | Maximal number of upload slots. Use -1 to disable the limit. |
| `--max-uploads-per-torrent <`*`INT`*`>`<br/>`-u <`*`INT`*`>`<br/> | Maximal number of upload slots per torrent. Use -1 to disable the limit. |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.
