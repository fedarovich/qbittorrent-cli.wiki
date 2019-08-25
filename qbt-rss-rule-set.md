# Command Reference
## [qbt](qbt) [rss](qbt-rss) [rule](qbt-rss-rule) set

Changes the RSS automatic download rule.

### Usage:

```
qbt rss rule set [arguments] [options]
```

```
qbt rss rule update [arguments] [options]
```


### Arguments

| Argument | Description |
| -------- | ----------- |
| `<NAME>` | Rule name |


### Options

| Option | Description |
| ------ | ----------- |
| `--disabled `*`<BOOL>`*` `<br/>`-D `*`<BOOL>`*` ` | Disable/enable the rule. |
| `--regex `*`<BOOL>`*` `<br/>`-r `*`<BOOL>`*` ` | Enable/disable regex mode in "--contains" and "--not-contains" options. |
| `--smart-filter`<br/>`-F` | Enable/disable smart episode filter. |
| `--ignore-days `*`<DAYS>`*` `<br/>`-d `*`<DAYS>`*` ` | Ignore subsequent rule matches. |
| `--last-match `*`<DATE_TIME>`*` `<br/>`-l `*`<DATE_TIME>`*` ` | The rule last match time. |
| `--paused `*`<VALUE>`*` `<br/>`-p `*`<VALUE>`*` ` | Add matched torrent in pause mode: (Auto \| True \| False). |
| `--contains `*`<STRING>`*` `<br/>`-i `*`<STRING>`*` ` | The substring that the torrent name must contain. |
| `--not-contains `*`<STRING>`*` `<br/>`-x `*`<STRING>`*` ` | The substring that the torrent name must not contain |
| `--episode-filter`<br/>`-f` | Episode filter definition, e.g. "1x01-;". |
| `--prev-matched-episode `*`<ID>`*` `<br/>`-E `*`<ID>`*` ` | The episode ID already matched by smart filter. Can be specified multiple times. |
| `--feed-url `*`<URL>`*` `<br/>`-u `*`<URL>`*` ` | The feed URL the rule applied to. Can be specified multiple times. |
| `--category `*`<CATEGORY>`*` `<br/>`-c `*`<CATEGORY>`*` ` | Assign category to the torrent. |
| `--save-path `*`<PATH>`*` `<br/>`-s `*`<PATH>`*` ` | SavePath |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

This command is experimental. It may have errors and its behavior may change in future.
