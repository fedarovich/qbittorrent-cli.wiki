# Command Reference
## [qbt](qbt.md) [torrent](qbt-torrent.md) list

Shows the torrent list.

### Usage:

```
qbt torrent list [options]
```


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--verbose` |  |  | Displays verbose information. |
| `--filter <`*`STATUS`*`>` | `-f <`*`STATUS`*`>` |  | Filter by status: all|downloading|completed|paused|active|inactive |
| `--category <`*`CATEGORY`*`>` | `-c <`*`CATEGORY`*`>` |  | Filter by category. |
| `--sort <`*`PROPERTY`*`>` | `-s <`*`PROPERTY`*`>` |  | Sort by property. |
| `--reverse` | `-r` |  | Reverse the sort order. |
| `--limit <`*`LIMIT`*`>` | `-l <`*`LIMIT`*`>` |  | Number of torrents to display. |
| `--offset <`*`OFFSET`*`>` | `-o <`*`OFFSET`*`>` |  | Offset from the beginning of the list. |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |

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
