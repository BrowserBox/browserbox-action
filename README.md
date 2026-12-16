# browserbox-action

**Setting up this action and need a key?** [**Get your product key**](https://browserbox.io/go/gh-browserbox-action-readme-key?to=truenas). BrowserBox will not start without one. Commercial is $149/seat/year. To try it first: $29/seat for 7 days with any email (refunded when you buy), or $5 for 14 days with a company domain.

Launch [BrowserBox](https://github.com/BrowserBox/BrowserBox) on a GitHub Actions runner and get back a usable login link.

This action is a thin wrapper around the existing BrowserBox CLI flows. It installs BrowserBox from [browserbox.io](https://browserbox.io), applies your license key, starts the service, and returns the resulting URL as an action output.

**Ephemeral Remote Browser:** This action allows you to run BrowserBox on GitHub runner infrastructure and get a public login link using `cf-run`, providing you with an ephemeral remote browser.


On runners, the action defaults to a minimal runtime footprint:

- `BBX_MINIMAL_MODE=true`
- `BBX_NO_UPDATE=true`

## Status

`browserbox-action` v1 is intentionally narrow:

- Linux runners only
- `tunnel: cloudflare` (Default - Public login link)
- `tunnel: tor` (Onion address)
- `tunnel: none` (Local runner only)

**Cloudflare fault, checked 2026-12-16:** with the default `tunnel: cloudflare`, the login link may not open, showing "could not resolve host" or Cloudflare error 530. Reports began on 2026-12-15 and Cloudflare's [issue 1835](https://github.com/cloudflare/cloudflared/issues/1835) is still open. Until it is fixed, set `tunnel: tor` and open the link in Tor Browser, or set `tunnel: none` if only later steps in the same job need the browser.

## Quick start

```yaml
name: BrowserBox demo

on:
  workflow_dispatch:

jobs:
  browserbox:
    runs-on: ubuntu-latest
    steps:
      - name: Launch BrowserBox
        id: browserbox
        uses: BrowserBox/browserbox-action@v1
        with:
          license-key: ${{ secrets.BROWSERBOX_LICENSE_KEY }}
          timeout: 60 # Stay alive for 60 minutes
```

## Features

- **Interactive Login Link:** Like `tmate`, the action prints the login link in a loop to the console until the timeout is reached or the job is cancelled.
- **Configurable Timeout:** Control how long the session stays active (default 30m, up to 150m).
- **Step Summary:** Automatically adds the login link and base URL to the GitHub Actions Job Summary.
- **Automated Verification:** The action includes a built-in background smoke test to confirm the public accessibility of your tunnel.

## Example Usages

### Public Cloudflare Tunnel (Default)
Ideal for quick demos or ephemeral browsing sessions.
```yaml
- uses: BrowserBox/browserbox-action@v1
  with:
    license-key: ${{ secrets.BBX_LICENSE_KEY }}
    tunnel: cloudflare
```

### Tor Network Tunnel
Generates a `.onion` address for maximum privacy.
```yaml
- uses: BrowserBox/browserbox-action@v1
  with:
    license-key: ${{ secrets.BBX_LICENSE_KEY }}
    tunnel: tor
```

### Local Runner (No Tunnel)
Useful for automated testing where subsequent steps interact with the browser via `localhost:8080`.
```yaml
- uses: BrowserBox/browserbox-action@v1
  with:
    license-key: ${{ secrets.BBX_LICENSE_KEY }}
    tunnel: none
```

## Inputs

| Input | Required | Default | Notes |
| --- | --- | --- | --- |
| `license-key` | Yes | none | BrowserBox license key ([get one](https://browserbox.io/go/gh-browserbox-action-readme-inputs?to=truenas)) |
| `tunnel` | No | `cloudflare` | `none`, `cloudflare`, or `tor` |
| `timeout` | No | `30` | Maximum run time in minutes (max 150) |
| `port` | No | `8080` | Main BrowserBox service port |
| `service-mode` | No | `minimal` | `minimal` runs only `bb-main`; `full` runs all BrowserBox services |
| `hostname` | No | `localhost` | Used for local setup when `tunnel=none` |
| `email` | No | `actions@browserbox.io` | Email used during setup when needed |
| `install-url` | No | `https://browserbox.io/install.sh` | Installer source |
| `status-mode` | No | empty | Optional `STATUS_MODE` override |
| `install-doc-viewer` | No | `false` | Whether BrowserBox should install doc viewer dependencies |
| `create-summary` | No | `true` | Whether to write a GitHub step summary |

## Outputs

| Output | Description |
| --- | --- |
| `login-link` | BrowserBox login link |
| `base-url` | BrowserBox base URL with the token removed |
| `tunnel` | Effective tunnel mode |
| `service-mode` | Effective BrowserBox service mode |

## Documentation

- Main BrowserBox project: [github.com/BrowserBox/BrowserBox](https://github.com/BrowserBox/BrowserBox)
- BrowserBox licensing: [evaluate or buy](https://browserbox.io/go/gh-browserbox-action-readme-links?to=evaluate)
- Additional examples: [docs/usage.md](docs/usage.md)

## Limitations

- GitHub runners are ephemeral. Your BrowserBox session only lives as long as the job and runner do.
- Maximum timeout is 150 minutes.

## License

This repository does not grant any license to BrowserBox itself. BrowserBox usage requires a valid license key ([get one](https://browserbox.io/go/gh-browserbox-action-readme-notice?to=truenas)).
