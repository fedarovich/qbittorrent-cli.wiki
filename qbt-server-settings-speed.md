# Command Reference
## [qbt](qbt) [server](qbt-server) [settings](qbt-server-settings) speed

Manages speed limits.

### Usage:

```
qbt server settings speed [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--download <`*`SPEED`*`>`<br/>`-d <`*`SPEED`*`>`<br/> | Download speed limit (bytes/s). Pass 0 to disable the limit. |
| `--upload <`*`SPEED`*`>`<br/>`-u <`*`SPEED`*`>`<br/> | Upload speed limit (bytes/s). Pass 0 to disable the limit. |
| `--alt-download <`*`SPEED`*`>`<br/>`-D <`*`SPEED`*`>`<br/> | Alternative download speed limit (bytes/s). Pass 0 to disable the limit. |
| `--alt-upload <`*`SPEED`*`>`<br/>`-U <`*`SPEED`*`>`<br/> | Alternative upload speed limit (bytes/s). Pass 0 to disable the limit. |
| `--enable-scheduler <`*`BOOL`*`>`<br/>`-s <`*`BOOL`*`>`<br/> | Apply alternative limits with scheduler |
| `--from <`*`TIME`*`>`<br/>`-f <`*`TIME`*`>`<br/> | Apply alternative limits from time. Use either your local format or HH:mm |
| `--to <`*`TIME`*`>`<br/>`-t <`*`TIME`*`>`<br/> | Apply alternative limits to time. Use either your local format or HH:mm |
| `--day <`*`DAY`*`>`<br/>`-S <`*`DAY`*`>`<br/> | Apply alternative limits on day (Every|Weekday|Weekend|Monday|Tuesday|Wednesday|Thursday|Friday|Saturday|Sunday) |
| `--limit-utp <`*`BOOL`*`>`<br/>`-m <`*`BOOL`*`>`<br/> | Apply rate limit to uTP protocol |
| `--limit-tcp <`*`BOOL`*`>`<br/>`-o <`*`BOOL`*`>`<br/> | Apply rate limit to TCP overhead |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

### Details

Run this command without options too see the current settings.
