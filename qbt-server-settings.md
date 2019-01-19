# Command Reference
## [qbt](qbt.md) [server](qbt-server.md) settings

Manage qBittorrent server settings.

### Usage:

```
qbt server settings [options] [command]
```


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |


### Commands

| Command | Aliases | Description |
| ------- | ------  | ----------- |
| [authentication](qbt-server-settings-authentication.md) | auth | Manages authentication settings. |
| [connection](qbt-server-settings-connection.md) |  | Manages connection settings. |
| [dns](qbt-server-settings-dns.md) |  | Manages dynamic DNS settings. |
| [downloads](qbt-server-settings-downloads.md) |  | Manages folders and options for downloads. |
| [email](qbt-server-settings-email.md) | e-mail | Manages e-mail notifications. |
| [ip-filter](qbt-server-settings-ip-filter.md) | ipfilter | Manages IP filter. |
| [monitored-folder](qbt-server-settings-monitored-folder.md) | monitoredfolder<br/>mf | Manages monitored folders. |
| [privacy](qbt-server-settings-privacy.md) |  | Manages BitTorrent privacy settings. |
| [proxy](qbt-server-settings-proxy.md) |  | Manages proxy settings. |
| [queue](qbt-server-settings-queue.md) |  | Manages BitTorrent queueing settings. |
| [seeding](qbt-server-settings-seeding.md) |  | Manages BitTorrent seeding settings. |
| [speed](qbt-server-settings-speed.md) |  | Manages speed limits. |
| [tracker](qbt-server-settings-tracker.md) |  | Manages additional trackers. |
| [web](qbt-server-settings-web.md) |  | Manages web UI and API settings. |


Run `qbt server settings [command] --help` for more information about a command.
