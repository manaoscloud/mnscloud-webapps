# mnscloud-webapps

Runtime that serves the final static builds of small MNSCloud web clients such as PhoneWeb, Pulse,
the public website, and future lightweight modules.

This module is not the public edge. Public HTTP/S, TLS, rate limiting, and external routing are
owned by `mnscloud-nginx`. WebApps listens on a private host/port and serves static bundles that the
edge proxies under paths such as `/phoneweb/` and `/pulse/`, plus at most one root app (the
website) that answers any domain the edge forwards to it.

## Contract

- Product/runtime: `mnscloud-webapps`
- Project directory: `/opt/mnscloud/mnscloud-webapps`
- Runtime root: `/opt/mnscloud/webapps`
- Runtime env: `/etc/mnscloud/webapps/webapps.env`
- Per-app env directory: `/etc/mnscloud/webapps/apps.d`
- Internal service: `mnscloud-webapps.service`
- Optional artifact sync: `mnscloud-webapps-sync.timer` (`WEBAPPS_AUTO_SYNC=true`)
- Internal health endpoint: `/healthz`
- Default listen address: `127.0.0.1:8080`
- Shared runtime kit: `/opt/mnscloud/runtime-kit`

## Security Boundary

Every web bundle served here is public browser code. Do not place secrets, production internal
addresses, customer data, PABX credentials, tenant policy, payroll rules, or provider credentials in
app env files or builds.

App env files may contain only public-safe values:

- app name, public base path or public host names;
- release repository and release tag (or source repository and ref);
- public API path such as `/api/v1`;
- public feature flags.

Authorization, employee scope, PABX queue ownership, and secret resolution stay in the MNSCloud API.

## App Sources

Each `apps.d/<app>.env` selects how the bundle is obtained:

| `APP_SOURCE` | What happens | Host requirements |
| --- | --- | --- |
| `release` (recommended) | Downloads `<repo>-web-v<version>.tar.gz` and its `.sha256` from the GitHub Release `APP_REF` (`latest` or a tag such as `v0.1.57`) of `APP_RELEASE_REPOSITORY`, verifies the checksum, rejects unsafe archive paths, rewrites `<base href="/">` to `APP_BASE_PATH`, and activates it. | `curl`, `tar`, `sha256sum` only. No Flutter or Node.js. |
| `build` (default for older env files) | Clones `APP_REPO_URL` at `APP_REF` and runs `APP_BUILD_COMMAND` (Flutter) on the host. | Flutter SDK, several GB of disk, enough RAM for `flutter build web`. |

Release artifacts are produced by each client repository's release workflow through
`mnscloud-runtime-kit` `scripts/package-static-artifact.sh`. Releases are stored as
`releases/<app>/<tag>` (or a timestamp for source builds) with a `<tag>.json` record of the
repository, asset, and SHA-256. `current/<app>` points at the active release. Besides the active
release, the newest `WEBAPPS_KEEP_RELEASES` previous releases are kept for rollback.

### Path-based, root, and host-based apps

- Path-based (default): served under `APP_BASE_PATH` (for example `/phoneweb/`) on the default
  server.
- Root app: `APP_BASE_PATH=/` serves the app at `/` of the default server for **any** `Host`, next to
  the path-based apps (`/phoneweb/`, `/pulse/` and `/healthz` stay more specific and keep working).
  Use this for the website, which is white-label and has no fixed domain
  (`config/apps.d/website.env.example`). Only one enabled app may be the root app.
- Host-based (optional): `APP_SERVER_NAME` (space-separated host names) gives the app its own
  `server` block at `/` that only answers those names.
- `APP_ROUTING=spa` (default for path/root apps) falls back to the app's `index.html` for unknown
  paths (Flutter/SPA). `APP_ROUTING=static` (default for host-based apps; set it for the website)
  serves real files and `$uri.html`, with `404.html` for missing pages.
- `APP_IMMUTABLE_PATHS` (for example `/_astro/`) marks fingerprinted asset prefixes for
  long-lived immutable caching. Everything else is served with `Cache-Control: no-cache`, so
  browsers revalidate and pick up new releases.

## Install

Supported bare-metal operating systems:

- Debian 12/13
- RHEL 9/10
- Rocky Linux 9/10
- AlmaLinux 9/10

```bash
sudo install -d -m 0755 /opt/mnscloud
cd /opt/mnscloud
git clone https://github.com/manaoscloud/mnscloud-webapps.git
cd /opt/mnscloud/mnscloud-webapps
git checkout "$(git tag -l 'v*' --sort=-v:refname | head -n1)"
sudo ./scripts/install-webapps.sh --env /etc/mnscloud/webapps/webapps.env
```

The installer uses `mnscloud-runtime-kit` to configure the official stable `nginx.org` package
repository when Nginx is missing and installs `nginx` from it, disables the default
`nginx.service`, and starts the isolated `mnscloud-webapps.service` using its own runtime config.
It then refreshes the local `mnscloud-agent` capabilities so the control plane can update this
runtime (`mnscloud.webapps.update`).

Flutter is installed only when needed: with the default `WEBAPPS_INSTALL_FLUTTER=auto` it is
installed when an enabled app uses `APP_SOURCE=build`. Use `true` to always install it or `false`
to never install it. Flutter tooling and source builds run as the `WEBAPPS_FLUTTER_RUN_USER` service
user.

For production, pin the runtime kit by ref in `/etc/mnscloud/webapps/webapps.env`:

```env
WEBAPPS_RUNTIME_KIT_CHANNEL=stable
WEBAPPS_RUNTIME_KIT_REF=
```

Use `main` only for development environments.

When the edge runs on another host, listen on the private address and allow only the edge:

```env
WEBAPPS_LISTEN_HOST=<private-ip-of-this-host>
WEBAPPS_LISTEN_PORT=8080
WEBAPPS_ALLOWED_CLIENTS=<private-ip-of-the-edge>
```

`WEBAPPS_ALLOWED_CLIENTS` renders nginx `allow`/`deny` rules (loopback and the listen address are
always allowed). Keep the host firewall closed to everything else as well.

Review app env files before installing apps:

```bash
sudo editor /etc/mnscloud/webapps/apps.d/phoneweb.env
sudo editor /etc/mnscloud/webapps/apps.d/pulse.env
```

## Agent reconcile (enable or disable apps)

The control plane changes which apps a host serves without SSH, through `runtime.reconcile`
(`mnscloud-webapps`, resource `webapps.apps`, field `WEBAPPS_ENABLED_APPS`):

1. `inspect` reports the enabled apps, the apps this release can enable (an `apps.d` env file on
   the host or a `config/apps.d/<app>.env.example` in the release) and the installed releases.
2. `plan` with `{"WEBAPPS_ENABLED_APPS":"phoneweb,pulse,customer-portal"}` returns a digest and the
   operations (`enable_app`, `disable_app`, `seed_app_env`). Without a recorded baseline, or when
   the file changed locally, the plan is `blocked` unless the job resolution is `adopt-desired`.
3. `apply` with that digest writes the env, adds the missing app env files from the release
   examples, installs new apps (`update-webapps.sh --app`), deactivates removed ones
   (`deactivate-webapp.sh`), checks every app over HTTP and rolls everything back on failure.

Resource `webapps.listener` sets where the runtime listens and who may connect
(`WEBAPPS_LISTEN_HOST`, an address of this host; `WEBAPPS_ALLOWED_CLIENTS`, IPv4/CIDR list, empty
removes the allowlist). Apply re-renders through `update-webapps.sh`, reloads, checks every enabled
app on the new address and rolls back on failure. Use it so the edge can reach the runtime.

The adapter is `scripts/reconcile-runtime-config.py`; it requires the installed runtime at the same
release tag (run the `mnscloud-webapps` runtime update first) and runtime-kit v0.1.53 or newer.
Publishing the path on the edge is the `mnscloud-nginx` resource `nginx.webapps`.

## Update

The control plane updates this runtime through `mnscloud-agent` (`runtime.update` for product
`mnscloud-webapps`): the Agent checks out the release tag and runs `scripts/update-webapps.sh`,
which re-renders the service units and runtime config and then installs every enabled app.

Every update also moves the shared runtime kit to its configured channel and adds `apps.d` env
files for apps the release ships (existing files are never overwritten).

Manual equivalents:

```bash
sudo ./scripts/update-latest-webapps.sh --env /etc/mnscloud/webapps/webapps.env
sudo ./scripts/update-webapps.sh --env /etc/mnscloud/webapps/webapps.env --app phoneweb
sudo ./scripts/update-webapps.sh --env /etc/mnscloud/webapps/webapps.env --app pulse --app-ref v1.0.2
```

Single-app jobs for web clients versioned in the control-plane catalog (`mnscloud-phoneweb`,
`mnscloud-pulse`, `mnscloud-pos`, `mnscloud-infragis-mobile` (app `infragis-mobile` at `/infragis-mobile/`), `mnscloud-conversations-app` (app `conversations-app` at `/conversations-app/`), `mnscloud-customer-portal`, `mnscloud-website`) also carry the catalog
`artifactSha256`; the Agent passes it as `--app-sha256` and the install is refused unless the
downloaded artifact matches it, in addition to the release `.sha256` sidecar. A pinned digest
requires `--app` and an explicit `--app-ref` tag, and an already active release whose recorded
digest differs is never re-activated.

`update-latest-webapps.sh` resolves the approved runtime release from the control-plane registry
when `WEBAPPS_RELEASE_API_BASE_URL` (or `--api-base`) is set and otherwise uses the latest Git tag.

### Automatic app sync

With `WEBAPPS_AUTO_SYNC=true`, `mnscloud-webapps-sync.timer` runs `scripts/sync-webapps.sh` every
`WEBAPPS_AUTO_SYNC_INTERVAL` (default `15min`). It converges each enabled `APP_SOURCE=release` app to
its `APP_REF` and leaves apps already at the resolved release untouched. Use it with
`APP_REF=latest` in development so new client releases go live without a runtime release. Keep it
disabled, or pin `APP_REF` to tags, where promotions must stay manual.

All mutating scripts share a lock, so the timer never overlaps an Agent update or a rollback.

## App status inventory

Every install/sync of an app (`build-app.sh`, called by `update-webapps.sh` and the sync timer)
records its outcome in `${WEBAPPS_ROOT}/state/<app>.json`: configured `ref`, the release it
resolved (`resolvedRef`), the installed release, `lastSyncStatus` (`ok`/`failed`), `lastSyncAt`
and a one-line `lastError`. `scripts/status-webapps.sh --json` reads them for the enabled apps
without taking the lock or changing anything; `mnscloud-agent` reports that array to the control
plane so each app's version and sync health are visible per host.

```bash
sudo ./scripts/status-webapps.sh --env /etc/mnscloud/webapps/webapps.env
```

## Validate

```bash
sudo ./scripts/validate-webapps.sh --env /etc/mnscloud/webapps/webapps.env
curl -fsS http://127.0.0.1:8080/healthz
```

Validation renders and tests the nginx config, checks the service, and requests every enabled app
(path-based apps by path, host-based apps with their `Host` header), printing the active release of
each.

Validate through the edge after enabling the `mnscloud-nginx` webapps proxy:

```bash
curl -I https://app.example.com/pulse/
curl -I https://app.example.com/phoneweb/
curl -I https://app.example.com/api/v1/health
```

## Rollback

Rollback to the previous release (newest installed release other than the active one):

```bash
sudo ./scripts/rollback-webapps.sh --app pulse
```

Rollback to a specific release id (a tag for release artifacts, a timestamp for source builds):

```bash
sudo ./scripts/rollback-webapps.sh --app phoneweb --release v0.1.56
```

With `WEBAPPS_AUTO_SYNC=true` and `APP_REF=latest`, pin `APP_REF` to the rolled-back tag, or the
next sync moves the app forward again.

Rollback of the runtime itself is a runtime update to an older tag (`scripts/update-webapps.sh --ref
vX.Y.Z`).

## Hosted websites

Tenant websites of the Website module are static snapshots, one per site, installed by the Agent job
`website.site` (capability `mnscloud.webapps.site.v1`) and never built here:

- `scripts/site-install.sh --site <32-hex> --version <v> --archive <file.tar.gz> --sha256 <hex> --host <fqdn>...`
  verifies the SHA-256, rejects absolute, `..`, link and special entries and archives without
  `index.html`, extracts to `sites/<site>/releases/<v>/`, swaps `sites/<site>/current` atomically and
  renders one nginx `server` for the hosts (`/404.html`, `/en/404.html`, `/es/404.html`, immutable
  `/_astro/`, no dotfiles). A configuration nginx rejects restores the previous release. The site
  `server` also includes the path-based apps (`nginx/apps/*.conf`), so `/customer-portal/`, `/pos/`
  and the other edge paths keep working on a custom domain that serves a site; the root app lives in
  `nginx/apps-root/` (moved there automatically from older layouts) and only the default server uses it.
- Site Content-Security-Policy: the API renders `.mnscloud-site-csp` at the snapshot root (never
  served: dot paths answer 404). When it is one line of CSP characters (no quote, `$`, backslash or
  brace), every site location sends it as `X-Mnscloud-Site-Csp`; the platform edge turns that header
  into the page `Content-Security-Policy` and keeps its strict site policy when it is absent. A
  snapshot without the file (older renders) or with an invalid one sends no header.
- `scripts/site-remove.sh --site <32-hex>` stops serving the hosts and deletes the releases.
- `WEBAPPS_SITE_FALLBACK_SERVER_NAMES` (default `*.mnscloud.website`) answers a neutral 404 for site
  hosts without a snapshot, so they never fall back to the root app. Exact site hosts win over it.
- `WEBAPPS_SITE_KEEP_RELEASES` (default `2`) releases kept per site, including the active one.

## Nginx Edge

Expose path-based apps through `mnscloud-nginx`:

```env
MNSCLOUD_ENABLE_WEBAPPS_PROXY=true
MNSCLOUD_WEBAPPS_UPSTREAM=http://<webapps-private-ip>:8080
MNSCLOUD_PHONEWEB_PATH=/phoneweb/
MNSCLOUD_PULSE_PATH=/pulse/
MNSCLOUD_CONVERSATIONS_APP_PATH=/conversations-app/
```

Expose the website by pointing the edge website upstream at the same listener. The webapps side
needs no domain: the root app answers whatever `Host` the edge forwards. The domain is chosen only
by whoever operates the edge:

```env
MNSCLOUD_WEBSITE_DOMAIN=<the-domain-you-serve-the-website-on>
MNSCLOUD_WEBSITE_UPSTREAM=http://<webapps-private-ip>:8080
```

The public API used by these clients should normally be `/api/v1`, letting the edge proxy API calls
to `mnscloud-api`.
