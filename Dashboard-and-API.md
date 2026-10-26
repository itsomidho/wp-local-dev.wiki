## Status dashboard

```bash
wpdev status
```

Sites are checked in parallel (up to 6 at once), so it takes about as long
as the slowest site rather than the sum of all of them.

Shows container health (`docker compose ps`) plus a per-site table — the
WordPress-specific view a generic container UI can't give you:

```
DOMAIN                       PHP    WP        MYSQL     HTTP   DATABASE   CACHE
mysite.test                  8.2    6.9.1     8.0.44    200    OK         Connected
otherlab.test                8.3    6.7.2     8.0.44    200    OK         off
```

- **PHP**/**WP** — the site's PHP version (`PHP_VERSION`) and
  its real WordPress core version (read from its `wp-includes/version.php`,
  the file `wp core version` reads) — different sites can genuinely be on
  different versions of each
- **MYSQL** — the one shared server's version; the same on every row, since
  there's only one `mysql` container for the whole stack
- **HTTP** — the site's actual response code, checked directly against
  `127.0.0.1` (works even before you've added the `/etc/hosts` entry, and
  ignores any proxy your shell has set). `down` means nothing answered;
  `timeout` means the page didn't finish within 10 seconds — the site is
  up, just slow
- **DATABASE** — `OK`/`FAIL`/`down`, checked against that site's real
  `DB_NAME` from its own `wp-config.php`
- **CACHE** — `Connected`/`off`/`n/a` — `off` just means that site predates
  the Redis feature (`wpdev add` enables it automatically; older sites never
  got it retrofitted)

## Doctor

```bash
wpdev doctor
```

`status` tells you what's happening right now; `doctor` looks for things
that will bite you *later* — read-only, diagnose-only, never fixes anything
for you, just tells you the command to run:

- Docker daemon reachable, `.env` present and populated
- Every expected container actually running (not just present)
- Orphaned `wp-*` containers left over from a renamed/removed service
- Containers left behind by an interrupted recreate. Compose temporarily
  renames a container it's replacing to `<id>_wp-<service>`, and if the
  process doing that dies mid-way, the never-started replacement stays
  behind. `wpdev up` removes those itself.
- mkcert's local CA actually exists (not just that `mkcert` is installed)
- A stray `docker/` directory at the repo root, if present
- Two host-level problems that masquerade as a broken stack — a dead Docker
  credential helper, and a VPN resolver containers can't reach. `wpdev up`
  repairs both by itself; `doctor` just reports them (see "Host environment")
- Disk usage of `sites/`
- Every running php container runs PHP as you (see [File permissions](Managing-Sites#file-permissions))
- Per site: every file owned by you and writable (if not, `wpdev fix-perms
  <site>`), `/etc/hosts` entry present, SSL cert present and still good
  (not expired or expiring within 30 days, and issued by the mkcert CA
  your browser trusts; if not, run `wpdev cert <site>`), and — the one
  this was built for — **whether the database `wp-config.php` actually
  points at really exists**, distinct from existing-but-empty. This is
  exactly the check that would have caught the incident that led to this
  command existing: a site's `wp-config.php` silently pointing at a
  database that isn't there.

## API service

A thin HTTP API wrapping `wpdev` — no reimplemented logic. Every endpoint
either runs a `wpdev` subcommand and returns its output as JSON, or (for
anything slow and step-by-step: `add`, `clone`, `snapshot`, `restore`,
`update`, `backup`, `restore-all`) streams its output live as
Server-Sent Events. It exists so a GUI or other automation can drive this
stack without shelling out itself. Starts automatically with `wpdev up`,
same as every other service, at `http://127.0.0.1:39005` by default
(`API_PORT` in `.env`).

```bash
curl http://127.0.0.1:39005/api/status
curl http://127.0.0.1:39005/api/sites
curl -X POST http://127.0.0.1:39005/api/sites \
  -H 'Content-Type: application/json' \
  -d '{"domain": "mysite.test", "php": "8.2"}'
```

Endpoints cover the stack (`status`, `doctor`, `up`/`down`/`restart`,
`logs`), sites (`add`/`remove`/`clone`, `creds`, a generic WP-CLI
passthrough, `cache`), snapshots/restore, database import/export, and
`backup`/`restore-all`. A few just return a URL + login hint rather than
duplicating wpdev's own credential-lookup logic (`/api/links/adminer`,
`/api/links/mailpit`) — open it yourself, since
this container has no browser to open it for you.

**Worth knowing:**

- **Bound to `127.0.0.1` only**, regardless of `API_PORT` — this service can
  delete sites and drop databases on a bare HTTP call. Set `API_TOKEN` in
  `.env` to also require `Authorization: Bearer <token>`; without it, any
  other local user/process on this machine can reach it.
- **Docker-outside-of-Docker.** This container has no Docker daemon of its
  own — it talks to the host's daemon over a bind-mounted socket and runs real `wpdev`/`docker compose` commands against it. It
  runs as your own user (`API_UID`/`API_GID`, auto-detected by `wpdev up`
  from `id -u`/`id -g`), not root, so files it writes directly — snapshots,
  nginx configs, SSL certificates, backups — land owned by you, same as if
  you'd run `wpdev` from the CLI yourself.
- **Certificates:** site creation through the API generates a real cert via
  mkcert, from your host's own mkcert CA, so it's browser-trusted the same
  as a site created from the CLI. `wpdev up` fills `MKCERT_CAROOT` in `.env`
  with your host's `mkcert -CAROOT` when it's empty, and mounts that CA into
  the api container. It never overrides a value you've set. Without mkcert
  on the host, the api falls back to a container-local CA of its own
  (valid, but browsers show a certificate warning). A site created that way
  can be fixed later with `wpdev cert <site>` once the CA is shared.
- **`status` checks reachability the same way from here as from the host.**
  Inside the api container, `127.0.0.1` is the container itself, not
  nginx, so the check connects to nginx over the compose network instead,
  while still sending the site's real hostname. A site shows the same code
  in the dashboard as in a terminal. `doctor`'s `/etc/hosts` check is
  accurate too (the host's `/etc/hosts` is bind-mounted in read-only).
- **Sites added from the dashboard get their `/etc/hosts` entry.** The api
  runs unprivileged and can't write that file, so `add`, `clone` and the
  admin domain append `127.0.0.1    <domain>` through a throwaway root
  `nginx:alpine` container (the Docker socket is already root on the host).
  `remove` takes that exact line back out; anything you wrote yourself
  stays. Without the entry the site doesn't resolve, and behind a system
  proxy that shows up as a TLS error rather than "not found".
- **The api never stops or recreates itself mid-request.** `up`, `down`,
  `restart` and `update` sent through the API (the dashboard's
  Up/Down/Restart/Update buttons) run inside `wp-api`, and stopping or
  recreating `wp-api` from there would kill the very process doing the
  work, halfway through. So from in there they act on every service
  *except* `api`. If they can't read the service list, they refuse to run
  rather than fall back to "every service". When the api itself needs
  recreating, they hand just that step to a short-lived helper container,
  `wpdev-api-updater`: after `up` if its config changed (e.g. `.env` after
  a `git pull`), and always after `update`, which also rebuilds its image.
  The helper runs as you, survives the recreate, and removes itself. The
  dashboard shows "unreachable" for a few seconds and then reconnects on
  its own. The helper's output goes to `logs/api-updater.log`. `down` and
  `restart` still leave the api alone, so the dashboard stays usable to
  bring the stack back.
- **`PROJECT_DIR`, `API_UID`, `API_GID`, and `DOCKER_GID`** in `.env` are
  auto-managed by `wpdev up` — real facts about this machine (this
  directory's path, your uid/gid, the Docker socket's gid), re-detected on
  every run. Don't hand-edit them or copy them from another machine.

## Web dashboard

```bash
wpdev dashboard
```

A React GUI (`dashboard/`) for everything above — add/remove/clone sites,
manage snapshots, toggle caching, run WP-CLI commands, follow container
logs, and watch long-running actions stream live, all from the browser
instead of the CLI. Starts automatically with `wpdev up`, at
`http://localhost:39006` by default (`DASHBOARD_PORT` in `.env`).

The sidebar has six pages:

| Page | What it shows |
|------|---------------|
| **Overview** | Site, reachability, container and MySQL totals; your sites; every container's state; the machine's CPU, memory and disk; quick actions |
| **Sites** | A card per site (grid or list, filter by name or PHP version) with its reachability, PHP and WordPress versions, database check and Redis state, plus Visit, Admin, a folder menu (see below) and Manage |
| **Services** | A card per container: state, uptime, published ports, an Open button for Adminer/Mailpit, **Logs** — `wpdev logs <service> --tail=200`, followed live until you close it — and **Restart** (`wpdev restart <service>`, after a confirmation saying what it interrupts) |
| **Docker** | A container manager scoped to this project: live CPU/memory/network/disk per container, images (remove unused ones, clean up old builds) and volumes (delete an unused one after typing its name). Each container's **Details** (also on its Services card) shows its ports, networks, mounts and environment, secrets masked |
| **Doctor** | `wpdev doctor` as a checklist grouped by section and site, with a pass/warning/fail summary |
| **Docs** | A command cheatsheet, and this README (see below) |

The folder icon on a site card opens its project folder, `sites/<name>`:
**Open in VS Code** (a `vscode://` link the browser hands to VS Code),
**Open in Neovim** (`wpdev open --editor=nvim`), **Open in file manager**
(`wpdev open`) or **Copy path**.

Neovim and the file manager need a Linux desktop: `wpdev up` notes your
session's D-Bus socket (`DESKTOP_BUS` in `.env`), and the api reaches your
desktop over it. For the file manager it asks
`org.freedesktop.FileManager1` (Nautilus, Nemo, Dolphin and others answer)
to show the folder. For Neovim it asks your session's systemd to run
`scripts/edit-in-terminal.sh` as you: it opens a terminal window
(`$TERMINAL`, or the first of kitty, Alacritty, WezTerm, foot, Konsole,
GNOME Terminal, Xfce Terminal, xterm) in the folder and runs `nvim .`
through your login shell, so your own `PATH` and config apply. If `nvim`
isn't installed, the window says so and waits for Enter. Your desktop's
session bus refuses anything under Docker's default AppArmor profile, so
those calls are made from a throwaway container without it; the api
itself stays confined. Elsewhere (macOS, a headless machine) VS Code and
Copy path still work.

**Manage** on a site opens a side panel with its tabs: Overview
(credentials, masked until you reveal or copy them, plus certificate and
permission fixes), Cache, Media, Admin domain, Snapshots, Clone, WP-CLI
and Remove. **⌘K / Ctrl+K** opens a command palette that can jump to any
page, open, manage or wp-admin any site, start/restart/stop the stack,
open the tools and switch theme, all from the keyboard. Escape closes
whatever is on top.

It's a thin client, same principle as the API: it's static files (no server
logic of its own) that talk directly to the `api` service from your
browser. Every value comes from `wpdev`'s own output: the Services and
Doctor pages lay out what `status`/`doctor` printed instead of re-deriving
it, and each keeps the untouched terminal output one click away under
**Raw output**. Every provisioning/removal action shows the real, live
`wpdev` output as it happens.

The per-site details (WordPress version, HTTP reachability, database and
cache checks) and the container states come from `status`, not `list`.
Getting them means a real `wp core version` per site, so unlike the sites
list itself (which polls every 15s) they're only refreshed on load, after
an action, or when you click refresh.

The "Machine" card on the Overview shows the host's CPU, memory, and disk usage —
the one part of the dashboard not backed by `wpdev` at all, since there's no
WordPress-domain judgment call in reading `/proc/meminfo`/`/proc/stat`/`df`
for a second implementation to drift from. On Docker Desktop (Mac/Windows)
this reports the Linux VM's resources, not the raw host hardware — the more
useful number anyway, since that VM is the real ceiling on what this stack
can use.

Disk shows two different numbers on purpose: the ring is the whole
partition holding this project (`df` — "is this drive about to fill up"),
while the smaller line under it is just wp-local-dev's own footprint
(`sites/` + `snapshots/` + `backups/`, the same thing Doctor's own disk
line already reports) — "how much has this project itself used." They're
easy to conflate but answer different questions, especially if this
project shares a partition with anything else.

The **Docs** page is this README itself, rendered in the dashboard — a searchable sidebar table of contents next to the full text,
so there's one explanation of this project instead of a second, shorter one
duplicated into the UI. It's the real `README.md`, imported directly at
build time (not copied), so it can't drift out of sync with this file; the
search box filters the table of contents to headings whose title or body
text matches, and each entry jumps to its section like any in-page anchor
link.

It opens on a **Cheatsheet**: every command from [Command reference](Command-Reference#command-reference),
grouped, with a filter and a copy button on each. Pick a site and it's filled
in wherever a command takes one (`wpdev cache <site> on|off` becomes
`wpdev cache mysite on|off`). It's read from that table, so a command added
there shows up here too; **Full README** switches to the whole text.

**Worth knowing:**

- **Every action that stops a container, overwrites data, or runs an
  arbitrary command asks for confirmation first** — Restart (the stack
  or one service), Down, cache
  purge, clone, restore, and running a WP-CLI command all show a yes/no
  dialog describing exactly what's about to happen; removing a site asks
  you to type its domain, the same higher bar the CLI itself uses. Up,
  viewing status/doctor/creds, and toggling cache on/off don't ask, since
  none of them stop anything or lose data.
- **Bound to `127.0.0.1` only**, same reasoning as the API it talks to —
  it's just the UI, but there's no reason to expose it further than the
  service doing the actual work.
- **No build-time coupling to `API_PORT`.** Changing `API_PORT` in `.env`
  and restarting (not rebuilding) the `dashboard` container picks it up —
  a small `config.js` is regenerated from the current `.env` on every
  container start.
- **The small version label at the bottom of the sidebar** is `git describe` for
  whatever commit is actually checked out (tag, commits-since, short
  hash — `-dirty` appended over uncommitted changes), re-detected on
  every `wpdev up` the same way `API_UID`/`PROJECT_DIR` are. Not a
  hand-maintained version number that can fall out of sync with reality.
- **An "Update available" card** shows up above it (and in the command
  palette) when `git
  fetch` finds commits on `origin` this checkout doesn't have yet (`wpdev
  update-check`, which the api runs when it starts and every 6 hours and
  keeps the answer of — not on the 15s poll, since that would mean a `git
  fetch` every 15 seconds). It opens the update dialog (so does clicking the
  version): release notes, the incoming changes, and **Update now**, which
  streams `wpdev update` live the same way
  adding a site does: pulls, rebuilds, and recreates every container. The
  api is rebuilt and recreated last, a few seconds after the stream
  finishes, so the dashboard briefly shows "unreachable" before it
  reconnects. Reload the page afterwards to pick up a new dashboard build
  and version badge.
- **A "Reissue HTTPS certificate" button** in each site's Overview tab runs
  `wpdev cert` for that site (after a confirmation). Use it when Doctor
  flags the cert, or your browser shows a certificate warning.
- **The API token**, if you've set `API_TOKEN`, goes in the dashboard's own
  settings panel (⚙ at the bottom of the sidebar) — it's stored in your browser's
  `localStorage`, sent as `Authorization: Bearer <token>` on every request,
  and never touches the image or the container.

> Generated from the repository's [README](https://github.com/itsomidho/wp-local-dev#readme) by `scripts/wiki-sync.mjs`. Edit the README, not this page.
