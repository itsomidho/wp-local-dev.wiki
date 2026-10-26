## Getting started

```bash
wpdev install-mkcert     # 1. one-time: sets up a local trusted SSL CA
wpdev up                 # 2. start mysql, redis, mailpit, nginx, adminer, api, dashboard (+ PHP for your sites)
wpdev add                 # 3. provision your first site
```

`wpdev add` is interactive — it walks you through it:

```
$ wpdev add
Enter domain name (e.g., mysite.test): mysite.test

PHP version [8.2] (choices: 7.4 8.0 8.1 8.2 8.3 8.4 8.5): 8.3
WordPress version [latest]: 6.4.3

Domain:          mysite.test
Site directory:  sites/mysite
Database:        wp_mysite
PHP version:     8.3 (php83)
WordPress:       6.4.3

Continue? (y/n): y
[STEP] 1/9 Starting MySQL + php83 + Redis...
...
✓ mysite.test is ready

  Site:        https://mysite.test
  PHP version: 8.3 (php83)
  Admin login: https://mysite.test/wp-admin  (admin / <generated password>)
  Database:    wp_mysite (user wp_mysite / <generated password>)
  Adminer:     wpdev adminer mysite  (server mysql, user wp_mysite -- not root, not admin)

Add '127.0.0.1 mysite.test' to /etc/hosts now? (y/n): y
```

Press enter at either prompt to take the default (8.2, latest WordPress). That
one command:

1. Creates the Nginx vhost in `nginx/sites/<domain>.conf`, pointed at the chosen PHP version
2. Downloads the requested WordPress version (`wp core download`, latest if
   left blank) into `sites/<name>/`, and saves the PHP version choice as
   `PHP_VERSION` in `config/sites/<name>.env` (see [Per-site settings](#per-site-settings))
3. Creates a dedicated MySQL database + user for the site
4. Generates `wp-config.php` via WP-CLI (Redis + `DISABLE_WP_CRON` included — see below)
5. Generates an mkcert SSL certificate
6. Runs `wp core install` — **no browser installer, no Adminer step**
7. Installs + activates the `redis-cache` plugin and enables the object cache
8. Removes Hello Dolly + Akismet, installs + activates Query Monitor and WP Crontrol
9. Normalizes file permissions so wp-admin can install plugins/themes and uploads (see below)
10. Reloads Nginx and offers to add the `/etc/hosts` entry for you (from the
    dashboard it's added without asking)

Visit `https://mysite.test` — it's a working, logged-in-capable WordPress
site with Redis object caching already on. The admin and database passwords
are saved in `config/sites/mysite.env` if you need them again later (or
just run `wpdev creds mysite`).

### Domain suffix

A site can use any local suffix: give the full domain (`shop.local`,
`shop.localhost`, `shop.lan`) and that's what it gets. A bare name gets the default,
`DOMAIN_SUFFIX` in `.env` (`test` if unset): `wpdev add --domain=shop`
makes `shop.test`. The dashboard's New site dialog has a suffix field,
filled with that default.

The site's name, its directory under `sites/`, is the domain minus the
suffix, dots as dashes (`shop.local` → `sites/shop`). Every command takes
either (`wpdev cert shop` or `wpdev cert shop.local`), and wpdev finds the
domain from the site's vhost, so changing `DOMAIN_SUFFIX` later leaves
existing sites alone.

- **`.test`** is reserved for exactly this and needs nothing else.
- **`.localhost`** resolves to this machine in browsers even without the
  `/etc/hosts` entry.
- **`.local`** also belongs to mDNS (Bonjour/Avahi). It works, but on
  macOS, and Linux with Avahi, a lookup can stall a few seconds before
  `/etc/hosts` answers.
- **A real top-level domain** (`.com`, `.dev`, `.app`, ...) is refused:
  the hosts entry would hide the real site of that name from this
  machine. "Real" means in IANA's list of top-level domains, kept in
  `data/iana-tlds.txt`; `wpdev update-tlds` refreshes it. `home.arpa` is
  the exception, being reserved for private networks.

### Which domains `add` accepts

Before creating anything, `add` (and `clone`, for the new domain) refuses
a domain that:

- isn't a plain hostname: letters, digits, hyphens and dots only, so no
  underscores (WordPress rejects `admin@my_site.test` mid-install)
- is too long: the site name (the domain minus its suffix) takes 28
  characters at most, since it becomes the database and MySQL user name,
  `wp_<name>`, which MySQL caps at 32. DNS's own limits apply too: 63
  characters between dots, 253 in all. The dashboard counts as you type.
- is already a site, or would share one's name (with `shop.test` in
  place, `shop.local` would also be `sites/shop`)
- is on a real top-level domain (above)
- is already a site's admin domain
- is already pointed somewhere other than this machine in `/etc/hosts`,
  i.e. used for something else

`wpdev check-domain <domain>` runs the same check on its own, and the
dashboard's New site dialog asks it as you type, keeping **Create site**
disabled with the reason shown.

Re-running `add` on an existing site redoes only the steps that are
missing (a deleted certificate, say). From the terminal it asks first;
non-interactively it takes `--repair`:
`wpdev add --domain=shop.test --repair`.

### Per-site settings

Everything wpdev remembers about a site lives in one file per site,
`config/sites/<name>.env`, in wpdev's own folder and not in the site's:

```
# wpdev settings for mysite -- see "Per-site settings" in the README.
PHP_VERSION=8.2
DB_PASSWORD=…
ADMIN_PASSWORD=…
PRODUCTION_URL=https://example.com/blog
ADMIN_DOMAIN=admin-mysite.test
CACHE=on
CACHE_TTL=5m
CACHE_BYPASS_COOKIES=woocommerce_items_in_cart wp_woocommerce_session_*
CACHE_BYPASS_PATHS=/cart/ /checkout/*
```

| Key | Set by | Meaning |
|---|---|---|
| `PHP_VERSION` | `add` | Which PHP container serves the site (none = 8.2) |
| `DB_PASSWORD` | `add`, `clone` | The site's MySQL user's password |
| `ADMIN_PASSWORD` | `add` | wp-admin's `admin` password, as installed |
| `PRODUCTION_URL` | `media-proxy` | Where missing uploads come from |
| `ADMIN_DOMAIN` | `admin-domain` | The admin domain (kept after `off`) |
| `CACHE` | `cache` | `on` while the full-page cache is on |
| `CACHE_TTL`, `CACHE_BYPASS_COOKIES`, `CACHE_BYPASS_PATHS` | you | Full-page cache tuning (see below) |
| `SITE_STATE`, `OFF_SINCE`, `OFF_BY` | `off`, `auto-off` | `off` while the site is switched off, since when, and by whom (`you` or `auto-off`) |
| `LAST_ON` | `on` | When the site was last switched on (auto-off's clock starts there) |
| `AUTO_OFF` | `auto-off` | Idle time before it switches itself off (`3d`, `never`; none = `AUTO_OFF_AFTER` in `.env`) |

- **The site's folder stays the project's own.** `sites/<name>/` is often
  a git repo, with its own `.env`. wpdev writes nothing there except
  WordPress itself (`wp-config.php`, the Redis drop-in), and the admin
  domain's mu-plugin when you ask for it.
- **It holds passwords,** so it's git-ignored and readable only by you
  (mode 600).
- **It's plain `KEY=value`, read literally.** It's never `source`d, so
  don't quote values. Edit it by hand for the cache keys; the rest is
  managed by the commands above.
- **Older sites migrate automatically.** wpdev used to keep these as
  dotfiles in the site folder (`.php-version`, `.db-password`,
  `.admin-password`, `.production-url`, `.admin-domain`, `.cache`,
  `.cache-ttl`, `.cache-bypass-cookies`, `.cache-bypass-paths`). Any
  `wpdev` command moves them over and deletes them. A value that's already
  in the settings file wins, so restoring an old snapshot can't bring back
  stale ones.
- `clone` copies the PHP version, admin password, production URL and cache
  tuning (the clone gets its own DB password, and no admin domain).
  `remove` deletes the file, and `clean-all` deletes them all.

Run `wpdev add` again for each additional site — the containers don't
restart, and every site gets its own vhost, cert, and database.

Unlike PHP, there's no fixed list of WordPress versions to pick from — any
real release string (`6.4.3`, `6.0`, ...) is passed straight through to
`wp core download --version=`, which is also what resolves a blank answer
to the actual latest release. A typo or nonexistent version fails loudly
with wp-cli's own error rather than silently falling back to latest.

## Access points

| Service | URL | Credentials |
|---|---|---|
| Your sites | `https://<domain>` (or `https://<domain>:<NGINX_HTTPS_PORT>`) | `wpdev creds <name>` |
| Adminer | `http://localhost:39002` (`ADMINER_PORT`) | `root` / `DB_ROOT_PASSWORD` in `.env` |
| MySQL (host) | `localhost:39000` (`MYSQL_PORT`) | `root` / `DB_ROOT_PASSWORD` in `.env` |
| Redis (host) | `localhost:39001` (`REDIS_PORT`) | none (no auth configured — local dev only) |
| Mailpit | `http://localhost:39003` (`MAILPIT_UI_PORT`) | none — local only, nothing ever really sends |
| API | `http://localhost:39005` (`API_PORT`) | none by default — set `API_TOKEN` in `.env` (see [API service](Dashboard-and-API#api-service)) |
| Dashboard | `http://localhost:39006` (`DASHBOARD_PORT`) | none — API token (if set) entered in its own settings panel |

Every port above except nginx's 80/443 lives in one deliberately-uncommon
block (39000–39006, see `.env.example`) specifically to avoid colliding with
another locally-installed MySQL/Redis or some other tool's web UI on 8080/
9000 — the single most common reason a `docker compose up` fails on a dev
machine that already has other things running. Change any one of them in
`.env` if it ever does collide with something else.

nginx's own ports can move too (`NGINX_HTTP_PORT`/`NGINX_HTTPS_PORT`), if
something else on this machine already owns 80/443. Sites then live at
`https://<domain>:<port>`, and everything follows that: the URL `add`
writes into `WP_HOME`/`WP_SITEURL` and installs WordPress with, `clone`'s
URL rewrite, `status`'s reachability check, `list`, and the dashboard's
links. That URL is fixed when a site is created, though. Change the port
afterwards and existing sites keep redirecting to the old one until you
update their `WP_HOME`/`WP_SITEURL` in `wp-config.php` (plus a `wpdev wp
<site> search-replace` of the old URL for content). Switching back to
80/443 is simplest when nothing else needs those ports.

> Generated from the repository's [README](https://github.com/itsomidho/wp-local-dev#readme) by `scripts/wiki-sync.mjs`. Edit the README, not this page.
