# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) share

Manages torrent sharing limits.

### Usage:

```
qbt torrent share [arguments] [options]
```

```
qbt torrent sharing [arguments] [options]
```

```
qbt torrent seeding [arguments] [options]
```


### Arguments

| Argument | Description |
| -------- | ----------- |
| `<HASH>` | Full or partial torrent hash |


### Options

| Option | Description |
| ------ | ----------- |
| `--ratio-limit `*`<VALUE>`*` `<br/>`-r `*`<VALUE>`*` ` | Set the ratio limit (number \| GLOBAL \| NONE) |
| `--time-limit `*`<VALUE>`*` `<br/>`-t `*`<VALUE>`*` ` | Set the seeding time limit ([d.]HH:mm[:ss] \| GLOBAL \| NONE) |
| `--format `*`<OBJECT_FORMAT>`*` `<br/>`-F `*`<OBJECT_FORMAT>`*` ` | Output format: list \| csv \| json \| property |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

See https://github.com/fedarovich/qbittorrent-cli/wiki/Output-Formats for more information about output formats.

