# Command Reference
## [qbt](qbt) [network](qbt-network) [proxy](qbt-network-proxy) set

Configures proxy to use.

### Usage:

```
qbt network proxy set [options]
```


### Options

| Option | Description |
| ------ | ----------- |
| `--address `*` <URL>`*` `<br/>`-a `*` <URL>`*` ` | Proxy server address (URL) |
| `--username `*` <USERNAME>`*` `<br/>`-u `*` <USERNAME>`*` ` | Proxy server user name. Pass empty string to use default credentials. |
| `--password `*` <PASSWORD>`*` `<br/>`-p `*` <PASSWORD>`*` ` | Proxy server password. |
| `--bypass-local`<br/>`-l` | Bypass proxy for local addresses. |
| `--bypass `*` <expressions>`*` `<br/>`-b `*` <expressions>`*` ` | List of regular expressions that describe URIs that do not use the proxy server when accessed |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

