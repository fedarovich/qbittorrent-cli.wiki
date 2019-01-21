# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) dns

Manages dynamic DNS settings.

### Usage:

```
qbt server settings dns [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--enabled <`*`BOOL`*`>`<br/>`-e <`*`BOOL`*`>`<br/> | Enable/disable dynamic DNS |
| `--service <`*`SERVICE`*`>`<br/>`-s <`*`SERVICE`*`>`<br/> | Dynamic DNS service (DynDNS|NoIP) |
| `--domain <`*`NAME`*`>`<br/>`-d <`*`NAME`*`>`<br/> | Domain name |
| `--dns-username <`*`USERNAME`*`>`<br/>`-u <`*`USERNAME`*`>`<br/> | Dynamic DNS username |
| `--dns-password <`*`PASSWORD`*`>`<br/>`-p <`*`PASSWORD`*`>`<br/> | Dynamic DNS password |
| `--ask-dns-password`<br/>`-P`<br/> | Ask user to enter dynamic DNS password |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.
