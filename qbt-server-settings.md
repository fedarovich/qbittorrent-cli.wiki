# Command Reference
## [qbt](qbt) [server](qbt-server) settings

Manage qBittorrent server settings.

### Usage:

```
qbt server settings [options] [command]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |


### Commands

| Command | Aliases | Description |
| ------- | ------  | ----------- |
| [authentication](qbt-server-settings-authentication) | auth | Manages authentication settings. |
| [auto-tmm](qbt-server-settings-auto-tmm) | autotmm | Manages automatic torrent management mode (Auto TMM). |
| [connection](qbt-server-settings-connection) |  | Manages connection settings. |
| [dns](qbt-server-settings-dns) |  | Manages dynamic DNS settings. |
| [downloads](qbt-server-settings-downloads) |  | Manages folders and options for downloads. |
| [email](qbt-server-settings-email) | e-mail<br/>mail | Manages e-mail notifications. |
| [ip-filter](qbt-server-settings-ip-filter) | ipfilter | Manages IP filter. |
| [monitored-folder](qbt-server-settings-monitored-folder) | monitoredfolder<br/>mf | Manages monitored folders. |
| [privacy](qbt-server-settings-privacy) |  | Manages BitTorrent privacy settings. |
| [proxy](qbt-server-settings-proxy) |  | Manages proxy settings. |
| [queue](qbt-server-settings-queue) |  | Manages BitTorrent queueing settings. |
| [seeding](qbt-server-settings-seeding) |  | Manages BitTorrent seeding settings. |
| [speed](qbt-server-settings-speed) |  | Manages speed limits. |
| [tracker](qbt-server-settings-tracker) |  | Manages additional trackers. |
| [web](qbt-server-settings-web) |  | Manages web UI and API settings. |


Run `qbt server settings [command] --help` for more information about a command.
