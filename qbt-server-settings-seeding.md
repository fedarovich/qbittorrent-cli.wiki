# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) seeding

Manages BitTorrent seeding settings.

### Usage:

```
qbt server settings seeding [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--max-ratio-enabled <`*`BOOL`*`>`<br/>`-R <`*`BOOL`*`>`<br/> | Enable/disable maximal ratio limit |
| `--max-ratio <`*`VALUE`*`>`<br/>`-r <`*`VALUE`*`>`<br/> | Maximal ratio |
| `--max-seeding-time-enabled <`*`BOOL`*`>`<br/>`-S <`*`BOOL`*`>`<br/> | Enable/disable maximal seeding time limit |
| `--max-seeding-time <`*`MINUTES`*`>`<br/>`-s <`*`MINUTES`*`>`<br/> | Maximal seeding time in minutes |
| `--action <`*`ACTION`*`>`<br/>`-a <`*`ACTION`*`>`<br/> | Action to perform when maximal ratio or seeding time limit is reached (Pause|Remove) |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.
