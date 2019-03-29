# Command Reference
## [qbt](qbt) [search](qbt-search) plugin

Manages search plugins.

### Usage:

```
qbt search plugin [options] [command]
```

```
qbt search plug-in [options] [command]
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
| [disable](qbt-search-plugin-disable) |  | Disables the search plugins. |
| [enable](qbt-search-plugin-enable) |  | Enables the search plugins. |
| [install](qbt-search-plugin-install) | add | Installs the search plugins. |
| [list](qbt-search-plugin-list) | show | Shows the installed search plugins. |
| [uninstall](qbt-search-plugin-uninstall) | delete | Uninstalls the search plugins. |
| [update](qbt-search-plugin-update) |  | Updates the search plugins. |


Run `qbt search plugin [command] --help` for more information about a command.
