# Command Reference
## [qbt](qbt.md) [server](qbt-server.md) [settings](qbt-server-settings.md) seeding

Manages BitTorrent seeding settings.

### Usage:

```
qbt server settings seeding [options]
```


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--max-ratio-enabled <`*`BOOL`*`>` | `-R <`*`BOOL`*`>` |  | Enable/disable maximal ratio limit |
| `--max-ratio <`*`VALUE`*`>` | `-r <`*`VALUE`*`>` |  | Maximal ratio |
| `--max-seeding-time-enabled <`*`BOOL`*`>` | `-S <`*`BOOL`*`>` |  | Enable/disable maximal seeding time limit |
| `--max-seeding-time <`*`MINUTES`*`>` | `-s <`*`MINUTES`*`>` |  | Maximal seeding time in minutes |
| `--action <`*`ACTION`*`>` | `-a <`*`ACTION`*`>` |  | Action to perform when maximal ratio or seeding time limit is reached (Pause|Remove) |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |

### Details

Run this command without options too see the current settings.
