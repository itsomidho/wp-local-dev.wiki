## Command reference

Everything is `wpdev <command> [argument]`:

| Command | What it does |
|---|---|
| `wpdev up` | Start all containers |
| `wpdev down` | Stop all containers |
| `wpdev restart [service...]` | Restart all containers, or just the named services (e.g. `wpdev restart nginx php83`) |
| `wpdev update [--force]` | Get the newest release (or `git pull --ff-only` in a git checkout), then rebuild + recreate every container; `--force` replaces wp-local-dev files you've changed |
| `wpdev update-check [--porcelain]` | Fetch and report whether an update is available, and what's in it — no changes made |
| `wpdev status` | Container status, plus a per-site table: PHP/WordPress/MySQL versions, reachable? DB connected? Redis cache connected? |
| `wpdev doctor` | Proactive health check — CA trust, orphan containers, per-site DB sanity (see below) |
| `wpdev fix-dns` | Repair container DNS when the host's resolver lives behind a VPN tunnel (needs sudo). `wpdev up` already does this for you — this is for running it on its own |
| `wpdev fix-vpn-network` | Move Docker's networks out of the ranges a VPN (e.g. Cisco Secure Client) routes into its tunnel, so containers can reach the internet with the VPN connected (needs sudo). `wpdev up` already does this for you |
| `wpdev stats` | Live CPU, memory, network and disk I/O per container (`docker stats`, this project only) |
| `wpdev images [rm <id> \| prune]` | This project's images with size, age and what uses them; remove an unused one, or `prune` its unused untagged leftovers (old builds, superseded pulls) |
| `wpdev volumes [rm <name>]` | This project's volumes with size and what uses them; remove an unused one (asks you to type its name) |
| `wpdev inspect <service>` | `docker inspect` for a service's container, with secret-looking environment variables (`*PASSWORD*`, `*TOKEN*`, `*KEY*`, ...) masked |
| `wpdev logs [service] [--tail=N]` | Tail logs — all services, or one (`php`, `nginx`, `mysql`, `redis`); `--tail` starts from the last N lines instead of the whole history |
| `wpdev shell php [ver]\|db\|nginx\|redis` | Shell into a container — `php` defaults to 8.2, or specify e.g. `php 8.4` (as you, not root) |
| `wpdev db [name]` | Open a MySQL prompt (CLI) — root by default, or scoped straight into one site's own DB |
| `wpdev adminer [name]` | Open Adminer in the browser — root by default, or deep-linked to one site's DB |
| `wpdev mailpit` | Open Mailpit in the browser — every site's outgoing mail, caught |
| `wpdev dashboard` | Open the web dashboard in the browser (GUI for everything above) |
| `wpdev reload-nginx` | Test + reload Nginx (after editing a vhost by hand) |
| `wpdev cache <site> on\|off` | Toggle nginx full-page cache for a site |
| `wpdev cache-purge` | Clear the full-page cache (shared across every site that has it enabled) |
| `wpdev backup` | `mysqldump --all-databases` to `backups/` |
| `wpdev restore-all [file] [--yes]` | Replace every database from a backup (defaults to the latest in `backups/`) |
| `wpdev install-mkcert` | One-time local CA setup for trusted SSL |
| `wpdev clean` | Remove containers (keeps data) |
| `wpdev clean-all [--yes]` | Remove containers **and volumes** (⚠ deletes all data, asks to confirm) |
| `wpdev uninstall` | Remove containers/volumes/images + the `wpdev` symlink, then optionally this whole directory (see below) |
| `wpdev add` | Provision a new site (interactive — prompts for domain + PHP + WordPress version). Non-interactive: `wpdev add --domain=<domain> [--php=<version>] [--wp-version=<version>] [--repair]` |
| `wpdev remove <name> [--yes]` | Delete a site: WP files, DB, Nginx config, SSL cert, logs (asks you to confirm) |
| `wpdev clone <src> <new> [--yes]` | Duplicate a site (files + DB) under a new domain, with URLs re-pointed and its own DB/cache |
| `wpdev snapshot <site> [label]` | Save a files+DB snapshot of a site |
| `wpdev snapshots <site>` | List saved snapshots for a site |
| `wpdev restore <site> [snap-id] [--yes]` | Restore a site from a snapshot (asks you to confirm; defaults to the latest) |
| `wpdev db-export <site> [file] [--tables=a,b]` | Dump just that site's database (default: `backups/<site>_<time>.sql.gz`); `--tables`: only those tables |
| `wpdev db-import <site> <file> [--tables=a,b] [--rewrite-urls] [--yes]` | Replace that site's database from a `.sql` or `.sql.gz` dump (asks you to confirm); `--tables` replaces only those, keeping the rest; `--rewrite-urls` re-points the dump's URLs to this site |
| `wpdev db-tables <site>` | List that site's tables: name, rows, bytes |
| `wpdev share [<site> [on [--for=1h] [--public] [--password=X] [--admin] \| off]]` | Share a site with other devices for a while: on your network, and with `--public` at a temporary https:// address |
| `wpdev debug <site> [on\|off\|set <KEY> true\|false]` | Show or change `WP_DEBUG`, `WP_DEBUG_LOG`, `WP_DEBUG_DISPLAY`, `SCRIPT_DEBUG`, `SAVEQUERIES` |
| `wpdev debug-log <site> [--lines=N] [--follow] \| <site> clear` | Show, follow or empty its `debug.log` (rotated to `.1` past 50 MB) |
| `wpdev db-backup <site>... \| --all \| --due [--suffix=<name>]` | Back up those databases now into `backups/<site>/`; `--due`: whichever sites' schedules say it's time; `--suffix`: ends the file name instead of `manual` (e.g. `before-import`), still kept until you delete it |
| `wpdev db-backups <site> [schedule <interval\|off> [--keep=N] \| rm <file>]` | List a site's backups, set its automatic schedule (`6h`, `1d`...), or remove one |
| `wpdev off <site>... \| --all` | Switch a site off to save resources: an "it's off" page, no WP-Cron, and its PHP container stops when no site that's on needs it (see [Switching a site off](Managing-Sites#switching-a-site-off)) |
| `wpdev on <site>... \| --all` | Switch it back on |
| `wpdev auto-off [<site> [3d\|never\|default] \| --due]` | Switch a site off by itself after that long without a visit |
| `wpdev list` | List configured site domains |
| `wpdev hosts` | Print the `/etc/hosts` lines needed for all sites |
| `wpdev check-domain <domain>` | Whether a domain is free for a new site, and why not (see [Which domains `add` accepts](Getting-Started#which-domains-add-accepts)) |
| `wpdev update-tlds` | Refresh `data/iana-tlds.txt`, the real top-level domains `add` refuses |
| `wpdev creds <name>` | Show a site's admin/DB credentials |
| `wpdev open <name> [--editor=nvim]` | Open a site's folder (`sites/<name>`) in your file manager, or in Neovim in a new terminal window |
| `wpdev cert <name>` | Reissue a site's HTTPS certificate from the current mkcert CA, then reload nginx |
| `wpdev media-proxy <name> [url\|on\|off]` | Load uploads missing locally from production, through the local site, with no plugin (see [Production media proxy](Managing-Sites#production-media-proxy)) |
| `wpdev admin-domain <name> [domain\|on\|off]` | Move the site's wp-admin to a separate domain, like a production admin reverse proxy (see [Admin domain](Managing-Sites#admin-domain)) |
| `wpdev fix-perms <name>\|--all` | Give a site's files back to you (owner + write), e.g. after copying a site in from elsewhere |
| `wpdev wp <name> <args...>` | Run any WP-CLI command against a site, e.g. `wpdev wp mysite plugin list` |

Answering "no" to any confirmation prompt prints `Cancelled.` and exits
with status 1, not 0, so a script can tell a declined command from one
that actually ran.

`wpdev help` prints this same list from the terminal. There's nothing else to
learn — it's a thin wrapper around `docker compose` (stack lifecycle) and
WP-CLI (site provisioning), nothing hidden behind it.

> Generated from the repository's [README](https://github.com/itsomidho/wp-local-dev#readme) by `scripts/wiki-sync.mjs`. Edit the README, not this page.
