# Command Reference
## [qbt](qbt) [search](qbt-search) start

Starts the search.

### Usage:

```
qbt search start [arguments] [options]
```

```
qbt search find [arguments] [options]
```

```
qbt search torrent [arguments] [options]
```


### Arguments

| Argument | Description |
| -------- | ----------- |
| `PATTERN` | The search pattern. |


### Options

| Option | Description |
| ------ | ----------- |
| `--category `*`<NAME>`*` `<br/>`-c `*`<NAME>`*` ` | The category to search in. If omitted all categories will be searched. |
| `--plugin `*`<NAME>`*` `<br/>`-p `*`<NAME>`*` ` | The name of plugins to use for search. You can use this option multiple times to specify several plugins. Pass "all" to search using all installed plugins. If omitted, all enabled plugins will be used. |
| `--offset `*`<INT>`*` `<br/>`-o `*`<INT>`*` ` | The offset from the beginning. |
| `--limit `*`<INT>`*` `<br/>`-l `*`<INT>`*` ` | The number of results to show. |
| `--pager`<br/>`-P` | Use pager to display the results. |
| `--verbose`<br/>`-V` | Show verbose results. |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

