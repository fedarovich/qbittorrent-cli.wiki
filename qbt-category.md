# Command Reference
## [qbt](qbt) category

Manage categories.

### Usage:

```
qbt category [options] [command]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--url <`*`SERVER_URL`*`>`<br/><br/> | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>`<br/><br/> | User name |
| `--password <`*`PASSWORD`*`>`<br/><br/> | User password |
| `--ask-for-password`<br/><br/> | Ask the user to enter a password in a secure way. |
| `--help`<br/>`-h`<br/>`-?` | Show help information |


### Commands

| Command | Aliases | Description |
| ------- | ------  | ----------- |
| [add](qbt-category-add) |  | Adds a new category. |
| [delete](qbt-category-delete) |  | Deletes one or several categories. |
| [list](qbt-category-list) |  | Shows the category list. |
| [set](qbt-category-set) |  | Changes category properties. Requires qBittorrent 4.1.3 or later. |


Run `qbt category [command] --help` for more information about a command.
