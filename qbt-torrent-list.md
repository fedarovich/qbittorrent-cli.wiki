# Command Reference
## [qbt](qbt) [torrent](qbt-torrent) list

Shows the torrent list.

### Usage:

```
qbt torrent list [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--verbose` | Displays verbose information. |
| `--filter `*`<STATUS>`*` `<br/>`-f `*`<STATUS>`*` ` | Filter by status:
all \| downloading \| seeding \| completed \| paused \| resumed \| 
active \| inactive \| errored \| stalled \| stalledDownloading \| stalledUploading |
| `--category `*`<CATEGORY>`*` `<br/>`-c `*`<CATEGORY>`*` ` | Filter by category. |
| `--sort `*`<PROPERTY>`*` `<br/>`-s `*`<PROPERTY>`*` ` | Sort by property. |
| `--reverse`<br/>`-r` | Reverse the sort order. |
| `--limit `*`<LIMIT>`*` `<br/>`-l `*`<LIMIT>`*` ` | Number of torrents to display. |
| `--offset `*`<OFFSET>`*` `<br/>`-o `*`<OFFSET>`*` ` | Offset from the beginning of the list. |
| `--format `*`<LIST_FORMAT>`*` `<br/>`-F `*`<LIST_FORMAT>`*` ` | Output format: table \| list \| csv \| json |
| `--url `*`<SERVER_URL>`*` ` | QBittorrent Server URL |
| `--username `*`<USERNAME>`*` ` | User name |
| `--password `*`<PASSWORD>`*` ` | User password |
| `--ask-for-password` | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

See https://github.com/fedarovich/qbittorrent-cli/wiki/Output-Formats for more information about output formats.

Torrent Statuses in ST column:
   A - Allocating space on disk
   D - Downloading
  CD - Checking Download
  FD - Forced Download
  MD - Downloading Metadata
  PD - Paused Download
  QD - Queued Download
  SD - Stalled Download
   E - Error
  MF - Missing File
   U - Uploading
  CU - Checking Upload
  FU - Forced Upload
  PU - Paused Upload
  QU - Queued Upload
  SU - Stalled Upload
  QC - Queued for Checking
  CR - Checking Resume Data
  MV - Moving
   ? - Unknown
