# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) [tags](qbt-torrent-tags) add

Adds the tags to the torrent.

### Usage:

```
qbt torrent tags add [arguments] [options]
```


### Arguments

| Argument | Description |
| -------- | ----------- |
| `<HASH|ALL>` | Full or partial torrent hash, or keyword ALL to add tags to all torrents. |
| `<TAG_1 TAG_2 ... TAG_N>` | The tags to add. |


### Options

| Option | Description |
| ------ | ----------- |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

