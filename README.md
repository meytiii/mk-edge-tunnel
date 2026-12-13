<p align="center">
  <a href="./README.md"><img src="./.github/assets/lang-en-active.svg" alt="English" height="42"></a>
  &nbsp;&nbsp;
  <a href="./README.fa.md"><img src="./.github/assets/lang-fa.svg" alt="به فارسی" height="42"></a>
</p>

# MK-Edge-Tunnel

MK-Edge-Tunnel is a Cloudflare Workers and Cloudflare Pages proxy panel based on EdgeTunnel (`2.1.20261124194656`). A single `_worker.js` file handles proxy traffic, subscription generation, the Telegram proxy bridge, and the admin panel, with the HTML pages bundled inside the Worker for standalone deployments.

## What is included

The Worker supports VLESS, Trojan, and Shadowsocks over WebSocket (with optional 0-RTT early data), gRPC (`gun` and `multi`), and XHTTP (with `xPaddingObfsMode` and optional `xmux` connection reuse). For TLS and traffic shaping, the admin dashboard exposes ECH settings (`ECHConfig` DNS and SNI), TLS fragmentation presets (`Shadowrocket` and `Happ`), UTLS fingerprints, ALPN, and per-operator FinalMask and Cipher Suites profiles (`irancell`, `rightel`, `other`, and `custom`).

For outbound routing, connections can dial direct, fall back to `PROXYIP`, or route matched domains through an upstream `socks5`, `http`, `https`, `turn`, or `sstp` proxy (with `GO2SOCKS5` rules and per-node chained proxy parameters). Subscriptions are served locally from KV or converted via a configured `SUBAPI` backend for Base64/mixed, Clash/Mihomo, Sing-box, Surge, Quantumult X, and Loon clients.

On the admin side, `/login` (Persian UI) authenticates with the `ADMIN` password and redirects to `/admin` (English dashboard), where you can inspect Cloudflare Workers/Pages request usage, test upstream proxies, edit `ADD.txt` preferred IPs, configure Telegram bot notifications, and check `_worker.js`, `CHANGELOG`, and `MK-Pages/MK-Pages.zip` against [this repository](https://github.com/meytiii/mk-edge-tunnel).

## Repository layout

| Path | Purpose |
| :--- | :--- |
| `_worker.js` | Main Cloudflare Worker script with embedded HTML pages, `locations`, and default `ADD.txt`. |
| `index.html`, `login/`, `admin/`, `noADMIN/`, `noKV/` | Standalone frontend pages served when using Cloudflare Pages `ASSETS`. |
| `wrangler.toml` | Worker deployment config (`name = "mk-edge-tunnel"`, `compatibility_date = "2025-11-04"`). |
| `Pages-Deploy/` | Ready-to-upload directory for Cloudflare Pages (excludes the Worker `wrangler.toml`). |
| `MK-Pages/MK-Pages.zip` | Downloadable Pages deployment archive referenced by the admin dashboard update modal. |
| `deploy-worker.ps1`, `deploy-pages.ps1` | PowerShell scripts for deploying with Wrangler. |
| `DEPLOY-BOTH-FA.md` | Persian deployment notes for running Workers and Pages side by side. |

## Prerequisites

You need a Cloudflare account with a KV namespace created for storing panel state (`config.json`, `ADD.txt`, `cf.json`, `tg.json`, and `log.json`). For CLI deployments, install Node.js and sign in once with Wrangler:

```powershell
npx wrangler login
```

## Deploying to Cloudflare Workers

1. Open `wrangler.toml`, uncomment the `[[kv_namespaces]]` block, and set your 32-character KV namespace ID:

```toml
name = "mk-edge-tunnel"
main = "_worker.js"
compatibility_date = "2025-11-04"
keep_vars = true

[[kv_namespaces]]
binding = "KV"
id = "YOUR_32_CHAR_KV_NAMESPACE_ID"
```

2. Deploy with PowerShell from the repository root:

```powershell
.\deploy-worker.ps1
```

Or run Wrangler directly:

```powershell
npx wrangler deploy --config .\wrangler.toml
```

3. In the Cloudflare Workers dashboard, set at least the `ADMIN` environment variable (your panel login password) under Settings > Variables and Secrets, and confirm the `KV` binding is attached.

Note that `deploy-worker.ps1` refuses to run unless `[[kv_namespaces]]`, `binding = "KV"`, and a 32-character hex `id` are present in `wrangler.toml`. If you use Cloudflare Pages as well and want Worker and Pages to share settings, bind both to the same KV namespace ID and use the same `ADMIN` password.

## Deploying to Cloudflare Pages

Cloudflare Pages serves the static files and runs `_worker.js` through Functions. Do not deploy from the repository root, because `wrangler.toml` is configured for Workers. Use `Pages-Deploy/` instead.

From the repository root in PowerShell:

```powershell
.\deploy-pages.ps1
```

Or deploy manually from `Pages-Deploy`:

```powershell
cd Pages-Deploy
npx wrangler pages deploy . --project-name mk-edge-tunnel
```

You can also upload `MK-Pages/MK-Pages.zip` directly in the Cloudflare Pages dashboard (Create application > Pages > Upload assets). After creating the Pages project, open Settings > Functions > KV namespace bindings to add a binding named `KV`, set `ADMIN` under Settings > Variables and Secrets, and set the compatibility date to `2025-11-04`.

If your Pages project uses a name other than `mk-edge-tunnel`, set `PAGES_URL` on your standalone Worker (for example `https://your-project.pages.dev`) if you want custom non-panel static assets to resolve from that deployment.

## Bindings and environment variables

### Required for the panel

| Name | Type | Description |
| :--- | :--- | :--- |
| `KV` | KV binding | Stores `config.json`, `ADD.txt`, `cf.json`, `tg.json`, and `log.json`. Missing `KV` serves `/noKV`. |
| `ADMIN` | Env var / Secret | Admin password for `/login` and `/admin`. Missing `ADMIN` serves `/noADMIN`. The Worker also checks `admin`, `PASSWORD`, `password`, `pswd`, `TOKEN`, `KEY`, `UUID`, and `uuid` as fallbacks. |

### Optional configuration

| Name | Default | Description |
| :--- | :--- | :--- |
| `UUID` | Derived from `ADMIN` and `KEY` | Custom UUIDv4 (`uuid` is also accepted). |
| `KEY` | Internal default | Secret used in auth cookie derivation, Telegram bridge boot key, and the `/{KEY}` quick-subscription shortcut (active only when `KEY` is customized). |
| `HOST` | Request hostname | Comma- or newline-separated hostnames for generated node links and subscriptions. |
| `PATH` | `/` | Base path for WebSocket, XHTTP, and gRPC connections. |
| `PROXYIP` | Auto fallback | Comma- or newline-separated upstream proxy IP(s) used when direct dialing fails. |
| `GO2SOCKS5` | Built-in list | Extra domains routed through the configured outbound proxy whitelist. |
| `URL` | `nginx` | Camouflage response for unmatched non-root HTTP requests (`nginx`, `1101`, or an external `https://` origin to reverse-proxy). |
| `PAGES_URL` | `https://mk-edge-tunnel.pages.dev` | Fallback Pages origin for static assets in standalone Worker mode (ignores stale `edt-pages.github.io` values). |
| `PRELOAD_RACE_DIAL` | `false` | Set `1` or `true` to enable preloaded DoH A/AAAA race dialing on initial TCP connections. |
| `TCP_CONCURRENT_DIAL` | `2` (`1` on China Mobile) | Maximum concurrent direct TCP dials (minimum `1`). |
| `PROXY_CONCURRENT_DIAL` | `1` | Maximum concurrent upstream proxy dials (minimum `1`). |
| `BEST_SUB` | `false` | Set `1` or `true` to allow the Worker to act as a preferred-subscription generator endpoint. |
| `DEBUG` | `false` | Set `1` or `true` to enable debug logging. |
| `OFF_LOG` | `false` | Set `1` or `true` to stop writing request logs to `log.json` in KV. |

## Routes and endpoints

| Path | Behavior |
| :--- | :--- |
| `/` | Serves the landing page on plain HTTP GET/HEAD requests, handles WebSocket/POST proxy traffic, or serves the Telegram bridge when `?bridge=` is present. |
| `/login` | Persian login page and authentication endpoint. |
| `/admin` | English admin dashboard (requires authenticated `auth` cookie). |
| `/sub` | Subscription endpoint (`/sub?token=...` with client auto-detection or `b64`, `clash`, `sb`/`singbox`, `surge`, `quanx`, `loon`, or `target=...`). |
| `/{KEY}` | Redirects to `/sub` with the active subscription token when a custom `KEY` variable is configured. |
| `/api/v1/session`, `/api/v1/ws` | Telegram proxy bridge endpoints. |
| `/cdn-cgi/trace` | Returns trace metadata for the current edge request. |
| `/version` | Returns the numeric Worker version when queried with a matching `uuid`. |
| `/noADMIN`, `/noKV` | Diagnostic error pages shown when `ADMIN` or `KV` is missing. |

## Updating an existing deployment

From `/admin`, open the version badge in the top bar to compare the running `_worker.js` version against `main` on GitHub, view `CHANGELOG`, copy the latest `_worker.js`, or download `MK-Pages/MK-Pages.zip`. Keep your KV namespace ID and `ADMIN` secret unchanged during updates so existing panel settings stay intact.

## License

This project is distributed under the GNU General Public License v2.0. See [LICENSE](./LICENSE) for the full text.
