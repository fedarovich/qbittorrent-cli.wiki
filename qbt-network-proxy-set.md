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
| `--address <`*`URL`*`>`<br/>`-a <`*`URL`*`>`<br/> | Proxy server address (URL) |
| `--username <`*`USERNAME`*`>`<br/>`-u <`*`USERNAME`*`>`<br/> | Proxy server user name. Pass empty string to use default credentials. |
| `--password <`*`PASSWORD`*`>`<br/>`-p <`*`PASSWORD`*`>`<br/> | Proxy server password. |
| `--bypass-local`<br/>`-l`<br/> | Bypass proxy for local addresses. |
| `--bypass <`*`expressions`*`>`<br/>`-b <`*`expressions`*`>`<br/> | List of regular expressions that describe URIs that do not use the proxy server when accessed |
| `--help`<br/>`-h`<br/>`-?` | Show help information |

