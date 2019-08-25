# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) [tracker](qbt-torrent-tracker) list

Shows the torrent trackers.

### Usage:

```
qbt torrent tracker list [arguments] [options]
```


### Arguments

| Argument | Description |
| -------- | ----------- |
| `<HASH>` | Full or partial torrent hash |


### Options

| Option | Description |
| ------ | ----------- |
| `--sticky`<br/>`-s` | Include "sticky tracker": DHT, PeX, LSD. |
| `--format `*`<LIST_FORMAT>`*` `<br/>`-F `*`<LIST_FORMAT>`*` ` | Output format: table \| list \| csv \| json |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

See https://github.com/fedarovich/qbittorrent-cli/wiki/Output-Formats for more information about output formats.

