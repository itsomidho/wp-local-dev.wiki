## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) (20.10+) and [Docker Compose](https://docs.docker.com/compose/install/) (2.0+)
- [mkcert](https://github.com/FiloSottile/mkcert) for trusted local SSL — install with `wpdev install-mkcert` (see below)

## Installation

```bash
curl -fsSL https://raw.githubusercontent.com/itsomidho/wp-local-dev/main/install.sh | bash
# or: wget -qO- https://raw.githubusercontent.com/itsomidho/wp-local-dev/main/install.sh | bash
```

[`install.sh`](https://github.com/itsomidho/wp-local-dev/blob/main/install.sh) is worth a skim before piping it into a shell —
it's short. It downloads the latest [release](https://github.com/itsomidho/wp-local-dev/releases)
into `~/wp-local-dev` as plain files, with no git: it's a tool you run, not
a repository you work in. Then it copies `.env.example` to `.env` and
symlinks `wpdev` onto `~/.local/bin`. No `sudo`, no package installs, and
no git needed — just `curl` (or `wget`) and `tar`. It doesn't touch
anything outside that folder and the one symlink. Re-running it is safe:
it sees an existing install and leaves it, and `.env`, alone.

| Variable | Effect |
|---|---|
| `WP_LOCAL_DEV_DIR=/some/path` | Install there instead of `~/wp-local-dev` |
| `WP_LOCAL_DEV_VERSION=v2.5.0` | That release instead of the latest |
| `WP_LOCAL_DEV_GIT=1` | A git clone instead, to work on wp-local-dev itself (see [Manual install](#manual-install)) |

The folder holds a `VERSION` file (the release you're on) and
`.wpdev-manifest` (a checksum of each of its files, so `wpdev update` can
tell if you've changed one).

Check it worked:

```bash
wpdev help
```

### Manual install

To work on wp-local-dev itself, clone it instead. A git checkout updates
with `git pull` rather than by release (see [Updating](#updating)):

```bash
git clone https://github.com/itsomidho/wp-local-dev.git
cd wp-local-dev
cp .env.example .env
ln -sf "$(pwd)/wpdev" ~/.local/bin/wpdev   # so `wpdev` works from any directory
```

The symlink is just a symlink, not tracked by git, so a fresh clone on
another machine needs that last line again. If you'd rather not touch
`~/.local/bin`, every command below also works as `./wpdev <command>` from
inside this folder — no difference in behavior, just typing.

### Tab completion

All three complete subcommands (with descriptions), PHP versions for
`shell php <TAB>`, service names for `logs <TAB>`, and site names for
anything that takes one (`remove`, `clone`, `snapshot`, `restore`,
`db-export`, `db-import`, `creds`, `wp`, `db`, `adminer`) — resolved from
`nginx/sites/*.conf`, the same source `wpdev` itself treats as the
authoritative site list, not `sites/*/` (which can contain stray leftover
directories).

**fish** — autoloads from this path by filename, no reload needed:

```bash
ln -sf "$(pwd)/completions/fish/wpdev.fish" ~/.config/fish/completions/wpdev.fish
```

**bash** — source it from `~/.bashrc`, or symlink it (no `.bash` extension)
into bash-completion's user directory if you have that package:

```bash
echo 'source '"$(pwd)"'/completions/bash/wpdev.bash' >> ~/.bashrc
```

**zsh (plain)** — add its directory to `$fpath` before `compinit` runs in
`~/.zshrc`, then start a new shell:

```bash
echo 'fpath=("'"$(pwd)"'/completions/zsh" $fpath)' >> ~/.zshrc
```

**zsh (oh-my-zsh)** — symlink the directory in as a plugin (the name at
the destination is what oh-my-zsh reads, not the source directory's own
name), then add `wpdev` to your `plugins=(...)` line:

```bash
ln -sf "$(pwd)/completions/zsh" ~/.oh-my-zsh/custom/plugins/wpdev
```
```zsh
plugins=(... wpdev)
```

## Uninstalling

```bash
wpdev uninstall
```

Three separately-confirmed stages, each safe to stop after:

1. Stops and removes containers, volumes, and the `wp-local-dev-phpXX`
   images built from this repo (`docker compose down -v --rmi local`) —
   asks `yes`/`no` first, since this deletes every site's database.
2. Removes the `wpdev` symlink from `~/.local/bin` or `/usr/local/bin` —
   only if it actually points at this checkout, so it never touches a
   symlink belonging to some other project.
3. Optionally deletes this entire directory — every site's files, logs,
   snapshots, and backups. Requires typing `DELETE`, not just `yes`, since
   unlike the first two steps there's no undo. Decline and the directory
   is just left in place for you to remove manually later.

## Updating

```bash
wpdev update-check    # is there anything new? lists the incoming changes
wpdev update          # install it
```

**Knowing there's an update.** `wpdev update-check` lists what's new since
your version: for an install from `install.sh`, each newer release (its
title); for a git checkout, one line per merged pull request since your
commit. `wpdev up` and `wpdev status` end with a one-line
notice when there's something to install; they look at most once a day
(the answer is kept in `.wpdev/update-check`) and give up after 15 seconds
offline, so they never get slow. `WPDEV_UPDATE_CHECK=off` in `.env` turns
the notice off. The dashboard's api checks when it starts and every 6
hours; the sidebar then shows a "v2.2.0 available" card, and the dialog
it opens (also from the version number under the sidebar, or "Check for
updates" in the command palette) has the release notes from GitHub, the
list of changes, whether local changes would stop the update, a **Check
now** button and **Update now**. `wpdev update-check --porcelain` prints
the same as `KEY=value` lines, for scripts.

**What `update` does** depends on how wp-local-dev got there:

- **Installed with `install.sh`** (a `VERSION` file, no `.git`): downloads
  the newest release and puts its files in place of the old ones. Files a
  release dropped are removed. Your own files are never part of a release,
  so they're never touched: `.env`, `sites/`, `config/sites/`, `backups/`,
  `logs/`, `data/`, snapshots. If you've edited one of wp-local-dev's own
  files (say `docker-compose.yml`), it stops and lists them instead of
  overwriting; keep a copy of your change, then `wpdev update --force`.
- **A git checkout**: `git pull --ff-only`. It refuses to run if you have
  uncommitted local changes (commit or stash first), and never
  auto-merges: if your branch has local commits origin doesn't have, it
  fails loudly and tells you to rebase rather than guessing what you want.

Either way it then runs `docker compose build && docker compose up -d
--force-recreate`. A few deliberate choices:

- Always rebuilds and force-recreates every container, even for a change
  that looks docs-only. A plain `docker compose up -d` only restarts a
  container whose *compose service config* changed — it has no way to
  notice a bind-mounted file's *content* changed (`nginx.conf`,
  `php/xdebug.ini`, etc.), so a pulled fix could otherwise sit on disk
  unapplied until something else happened to restart that container.
  Site data isn't touched either way — only the stack's own containers.
- Works the same from the dashboard's "Update available" card, including
  for the api service itself, which can't rebuild and recreate its own
  container mid-request. See [API service](Dashboard-and-API#api-service).

**Portainer was removed** in favour of the dashboard's Docker page (live
stats, images, volumes, container details — scoped to this project, no
separate account). The first `wpdev up` after updating removes the old
`wp-portainer` container and, if nothing else uses it, its image (the
update itself still runs the previous `wpdev`, which doesn't know to). Its settings volume (`wp_portainer_data`) is left in place; delete
it from the Docker page's Volumes tab once you don't need it.

**Ports were renumbered** to close the gap Portainer left: Mailpit's
inbox is now `39003` and its SMTP `39004`, the API `39005` and the
dashboard `39006` (MySQL, Redis and Adminer are unchanged). `wpdev` moves
these in your `.env` by itself, once, but only the ones still on their old
default; any port you set yourself stays put. Run `wpdev up` afterwards,
and update bookmarks (the dashboard is at `http://localhost:39006` now).

> Generated from the repository's [README](https://github.com/itsomidho/wp-local-dev#readme) by `scripts/wiki-sync.mjs`. Edit the README, not this page.
