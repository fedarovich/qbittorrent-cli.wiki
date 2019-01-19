# Command Reference
## [qbt](qbt) category

Manage categories.

### Usage:

```
qbt category [options] [command]
```


### Options

| Long form | Short form | Symbol form | Description |
| --------- | ---------- | ----------- | ----------- |
| `--url <`*`SERVER_URL`*`>` |  |  | QBittorrent Server URL |
| `--username <`*`USERNAME`*`>` |  |  | User name |
| `--password <`*`PASSWORD`*`>` |  |  | User password |
| `--ask-for-password` |  |  | Ask the user to enter a password in a secure way. |
| `--help` | `-h` | `-?` | Show help information |


### Commands

| Command | Aliases | Description |
| ------- | ------  | ----------- |
| [add](qbt-category-add) |  | Adds a new category. |
| [delete](qbt-category-delete) |  | Deletes one or several categories. |
| [list](qbt-category-list) |  | Shows the category list. |
| [set](qbt-category-set) |  | Changes category properties. Requires qBittorrent 4.1.3 or later. |


Run `qbt category [command] --help` for more information about a command.
