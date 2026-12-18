# config

Set up the connection to one or more Proxmox VE clusters ("environments") and change global settings.

## Usage

```bash
pvecli config                      # interactive wizard: add or update an environment
pvecli config list                 # list environments
pvecli config get [key]            # show settings (output_format, default_env, debug)
pvecli config set <key> <value>    # change one of them
```

## Configuration file

`~/.devxo/pve.yaml`. pvecli writes it with mode `600` (directory `700`) through a temporary file and
rename, and warns on stderr when the file is readable by other users. It contains API secrets: never
commit it.

```yaml
environments:
  prod:
    api_url: "https://pve-prod.example.com:8006/api2/json"
    token_id: "automation@pve!cli"
    token_secret: "<secret>"
    insecure_skip_verify: false        # true disables TLS certificate checks (prints a warning)
    ca_cert: ~/.devxo/pve-root-ca.pem  # optional: trust this CA (copy of /etc/pve/pve-root-ca.pem)
    ssh_user: root                     # optional, default root
    ssh_key_path: ~/.ssh/id_ed25519    # optional; default: first of ~/.ssh/id_rsa, id_ed25519, id_ecdsa
    ssh_port: 22                       # optional
    ssh_host_key_policy: strict        # optional: strict (default) or accept-new
  dev:
    api_url: "https://pve-dev.example.com:8006/api2/json"
    token_id: "automation@pve!dev"
    token_secret: "<secret>"
    ca_cert: ~/.devxo/pve-dev-ca.pem
default_env: prod
output_format: text                    # text, json or yaml
debug: false
```

### Global options

| Option | Description | Default |
|--------|-------------|---------|
| `environments` | Map of environment name → settings | required |
| `default_env` | Environment used without `--env` | see below |
| `output_format` | `text`, `json` or `yaml` | `text` |
| `debug` | Print API requests to stderr (form values are redacted) | `false` |

With a single environment, it is the default. With several environments and no `default_env`,
the CLI does not pick one: every command fails with
`2 environments are configured (lab, prod) and default_env is not set: pass --env <name> or run 'pvecli config set default_env <name>'`.
`pvecli config list` then shows `Default environment: (not set; ...)`.

### Per-environment options

| Option | Description |
|--------|-------------|
| `api_url` | API URL, `https://<host>:8006/api2/json` (required) |
| `token_id` | API token, `user@realm!tokenname` (required) |
| `token_secret` | Token secret (required) |
| `ca_cert` | PEM file with the CA that signed the API certificate; trusted in addition to the system CAs |
| `insecure_skip_verify` | Skip TLS verification. Only for trusted test networks; prefer `ca_cert` |
| `ssh_user`, `ssh_key_path`, `ssh_port` | SSH settings for `cluster update` and `console` |
| `ssh_host_key_policy` | `strict` (default): hosts not in `~/.ssh/known_hosts` are refused. `accept-new`: record an unknown host key on first use. A **changed** key is refused with both. Any other value is an error |
| `ssh_strict_host_key` | Old 1.x setting. Still read so old files load, but it has no effect: strict checking is the default now |

Paths (`ssh_key_path`, `ca_cert`) may start with `~` or `~user` and may contain environment
variables (`$HOME`, `${XDG_CONFIG_HOME}`).

There is no configuration through environment variables, except that `HTTPS_PROXY`/`NO_PROXY` are
honoured for API requests. pvecli warns on stderr when `api_url` uses plain `http://` (except for the
local host), and when certificate checks are off while a proxy is in use.

See [Home](Home#ssh-host-keys) for adding SSH host keys safely.

### Legacy single-cluster format

A file without `environments` but with top-level `api_url`, `token_id` and `token_secret` (pvecli 1.x)
still loads. It is read as one environment named `default`; the file itself is not rewritten. To
use SSH settings, `ca_cert` or several clusters, convert it to the format above.

## Interactive wizard

```bash
pvecli config
```

It asks for:

1. Environment name (an existing name asks `Overwrite? (yes/no)`)
2. API URL. A bare IP or host name becomes `https://<host>:8006/api2/json`
3. Token ID and Token secret (the secret is not echoed)
4. CA certificate file (optional)
5. `Skip TLS certificate verification? Only for trusted networks (yes/no, default: no)`
6. SSH user, key path and port (optional)
7. Whether the new environment becomes the default (the first one always does)
8. Output format, for the first environment

`ssh_host_key_policy` is not asked; add it to the file if you need `accept-new`.

## config list

```
=== Configured Environments ===

• prod (default)
  API URL: https://pve-prod.example.com:8006/api2/json
  Token ID: automation@pve!cli

• dev
  API URL: https://pve-dev.example.com:8006/api2/json
  Token ID: automation@pve!dev

Default environment: prod
Output format: text
```

Secrets are never printed.

## config get / set

```bash
pvecli config get                    # all three settings
pvecli config get default_env
pvecli config set default_env dev
pvecli config set output_format json
pvecli config set debug false
```

Keys: `output_format`, `default_env`, `debug`. `default_env` must name an existing environment.

## Choosing an environment

```bash
pvecli list                       # default_env
pvecli --env dev list
pvecli -e staging vm migrate 100 --target node02
pvecli -o json -e prod cluster
```

`--output`/`-o` overrides `output_format` for one command. Every confirmation question names the
environment and the API host, e.g. `[env prod @ pve-prod.example.com] Hard-stop ...? [y/N]`, so
you can see which cluster a destructive command is about to change.

## Security

- Use a separate API token per environment, with privilege separation and only the permissions
  that you need.
- Keep `insecure_skip_verify: false`; use `ca_cert` for the self-signed Proxmox VE CA.
- Rotate tokens regularly.

## Troubleshooting

| Error | Fix |
|-------|-----|
| `read /root/.devxo/pve.yaml: no such file or directory` | Run `pvecli config` |
| `environment 'prod' not found in config` | Check `pvecli config list` |
| `no environments configured in ...` | The file has no `environments` and no legacy fields |
| `parse yaml: ...` | Fix the YAML syntax |
| `ssh_host_key_policy "..." is not valid; use "strict" (default) or "accept-new"` | Fix the value |
| `invalid output format "..." (must be text, json, or yaml)` | Fix `output_format` or `-o` |

## Required Permissions

None in Proxmox VE: configuration is local. Creating an API token needs access to
Datacenter → Permissions → API Tokens.

## See Also

- [Home](Home) - installation, SSH host keys, confirmations
- [cluster-update](cluster-update), [console](console) - use the SSH settings
