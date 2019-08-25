# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) auto-tmm

Manages automatic torrent management mode (Auto TMM).

### Usage:

```
qbt server settings auto-tmm [options]
```

```
qbt server settings autotmm [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--enabled `*`<BOOL>`*` `<br/>`-e `*`<BOOL>`*` ` | Enable/disable automatic torrent management by default |
| `--retain-on-category-change `*`<BOOL>`*` `<br/>`-c `*`<BOOL>`*` ` | Retain auto TMM when category changes |
| `--retain-on-default-save-path-change `*`<BOOL>`*` `<br/>`-d `*`<BOOL>`*` ` | Retain auto TMM when default save path changes |
| `--retain-on-category-save-path-change `*`<BOOL>`*` `<br/>`-s `*`<BOOL>`*` ` | Retain auto TMM when category save path changes |
| `--format `*`<OBJECT_FORMAT>`*` `<br/>`-F `*`<OBJECT_FORMAT>`*` ` | Output format: list \| csv \| json \| property |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

