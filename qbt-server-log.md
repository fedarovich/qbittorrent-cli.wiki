# Command Reference
## [qbt](qbt) [server](qbt-server) log

Gets the qBittorrent log.

### Usage:

```
qbt server log [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--after-id <`*`ID`*`>`<br/><br/> | Display only log entries with ID more than the specified one. |
| `--severity <`*`S1,S2,...,SN`*`>`<br/>`-s <`*`S1,S2,...,SN`*`>`<br/> | Comma separated list of severities to display (NORMAL,INFO,WARNING,CRITICAL) or ALL |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

