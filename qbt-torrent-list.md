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
| `--verbose`<br/><br/> | Displays verbose information. |
| `--filter <`*`STATUS`*`>`<br/>`-f <`*`STATUS`*`>`<br/> | Filter by status: all|downloading|completed|paused|active|inactive |
| `--category <`*`CATEGORY`*`>`<br/>`-c <`*`CATEGORY`*`>`<br/> | Filter by category. |
| `--sort <`*`PROPERTY`*`>`<br/>`-s <`*`PROPERTY`*`>`<br/> | Sort by property. |
| `--reverse`<br/>`-r`<br/> | Reverse the sort order. |
| `--limit <`*`LIMIT`*`>`<br/>`-l <`*`LIMIT`*`>`<br/> | Number of torrents to display. |
| `--offset <`*`OFFSET`*`>`<br/>`-o <`*`OFFSET`*`>`<br/> | Offset from the beginning of the list. |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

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
   ? - Unknown
