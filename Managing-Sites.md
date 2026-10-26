## Multiple PHP versions

Each site genuinely runs its own PHP — not a label, an actual separate
PHP-FPM container per version. `wpdev add` prompts for one:

```
PHP version [8.2] (choices: 7.4 8.0 8.1 8.2 8.3 8.4 8.5): 8.4
```

Press enter for the default (8.2). The choice is saved as `PHP_VERSION` in
`config/sites/<name>.env` and baked into that site's Nginx vhost
(`fastcgi_pass php84:9000`, etc.) — `docker-compose.yml` has one service
per version (`php74` through `php85`), all sharing the same `sites/`
directory; which container actually handles a given site is entirely down
to which one its vhost points at.

**Only the versions your sites use run.** Seven idle PHP containers would
cost memory and seven image builds for nothing, so:

- `wpdev up` starts the core services plus exactly the PHP versions some
  site uses, and stops any other PHP container that's still running.
- `wpdev add` / `clone` start the version they need. The first site on a
  version builds its image first, which takes a few minutes; after that
  it starts in seconds.
- Removing the last site on a version stops its container (the image is
  kept, so it comes back quickly).
- `wpdev shell php 7.4` starts that version for the shell if no site uses
  it; the next `wpdev up` stops it again.
- Doctor lists the versions in use, and warns about a PHP container that's
  running with no site on it.

A plain `docker compose up -d` would start every version — use `wpdev up`.

**7.4, 8.0 and 8.1 are end of life** (no security fixes from php.net any
more). They're here to match an old production server locally; the
dashboard marks them EOL when you pick a version. Check that the
WordPress version you install still supports the PHP you choose — recent
WordPress releases keep raising their minimum.

```bash
wpdev shell php 8.4          # shell into a specific version's container
wpdev list                   # shows each site's PHP version
wpdev status                 # ditto, in the per-site table
```

`wpdev clone` carries the source site's PHP version over to the clone
automatically — it's not re-prompted.

**Cron runs per-version too, correctly.** Each PHP container runs its own
cron daemon (see "Real WP-Cron" below), and each one only processes sites
assigned to *its own* version — not every site on the shared filesystem.
This isn't just tidiness: running a site's scheduled events under the wrong
PHP interpreter can outright fatal-error on version-specific syntax, which
is exactly what happened to a real site here while this was being built,
before the partitioning logic was fixed. Each container reads its own
version from `/etc/php-version` (written once at container start) — not an
environment variable, because cron jobs run with a stripped environment
that never sees Docker's `ENV`, and php-fpm's own master process clears its
internal environment too, so there's genuinely no env var left to read by
the time a cron job runs.

**Nginx re-resolves PHP upstreams dynamically — no manual reload needed.**
Site configs use `resolver 127.0.0.11 valid=10s ipv6=off;` (Docker's
embedded DNS) plus `set $upstream_php ...; fastcgi_pass $upstream_php:9000;`
instead of a bare `fastcgi_pass phpXX:9000;`. A bare hostname is resolved
once, at worker startup, and cached for the worker's whole life — so
restarting any `phpXX` container (which gets a new IP) caused real,
intermittent 500s until nginx was reloaded, found the hard way after a
routine container restart broke a live site mid-session. The `set`
+ `resolver` combo forces a fresh lookup on every request instead.

## Cloning a site

```bash
wpdev clone mysite mysite-test
```

Duplicates `mysite`'s files and database under a new domain with the
source's suffix (`mysite-test.test`; a `.local` site's clone is `.local`
too), then:

- Creates a fresh, dedicated database + user for the clone (never reuses or
  shares the source's database)
- Rewrites `wp-config.php` for the new DB and domain
- Runs `wp search-replace` against the copied database so `siteurl`/`home`
  and any URLs embedded in post content actually point at the new domain,
  not the old one
- Sets its own `WP_REDIS_PREFIX` so the clone's cache never collides with
  the source's, and enables the object cache
- Re-points any symlink that pointed into the source site so it points into
  the clone instead. Query Monitor's `wp-content/db.php` drop-in is an
  absolute symlink, and a clone that kept it ran the source's copy of the
  plugin and failed with a 500 on every page.

The admin login is whatever the source site's was — it's a copy of that
same database, not a new account. `wpdev creds mysite` still works to look
it up. The source site is never touched; only files are read from it.

Refuses to run if the destination name already exists — remove it first
(`wpdev remove`) or pick a different name, rather than silently overwriting
something that might matter.

Asks "Continue? (y/n)" before doing anything — skip with `--yes` for
scripted use. With `--yes` it also skips the trailing "add to /etc/hosts?"
question and just prints the line to add, the same as `add --domain=…`
does, so nothing waits on input that may never come.

## Switching a site off

A site you aren't using can be switched off to save resources, and back on
in a few seconds:

```bash
wpdev off mysite          # several sites, or --all
wpdev on mysite
wpdev auto-off mysite 3d  # switch itself off after 3 days without a visit
wpdev auto-off mysite never | default
wpdev auto-off            # every site: on/off, its setting, idle since when
```

Sites share their containers (one PHP-FPM per PHP version, one MySQL,
nginx), so switching one off doesn't stop a container of its own. It stops
what the site makes the stack do:

- **No requests reach PHP.** nginx answers every request, wp-admin and the
  admin domain included, with a short "this site is switched off" page
  (HTTP 503) from `nginx/sites/off/<domain>.conf`.
- **WP-Cron stops** for it (`php/wp-cron-runner.sh` skips it), so it no
  longer boots WordPress once a minute.
- **Its PHP container stops** when no site that's on uses the same PHP
  version, and `wpdev up` leaves it stopped.
- **A share ends**, since there's nothing to show.

Files, database, settings and backups are untouched, and MySQL and Redis
keep running for the other sites. `wpdev status` shows `off` in its HTTP
column and `wpdev list` ends the line with `, off`. Commands that need the
site's PHP (`wp`, `debug`, `cache`, `snapshot`, `clone`, ...) still work: they
start its PHP container for the one command and stop it again afterwards.

**Auto-off.** Set `AUTO_OFF_AFTER=3d` in `.env` to give every site an idle
limit, or set one per site with `wpdev auto-off <site> <time>` (`30m`,
`12h`, `3d`, `1w`, or `never`). Idle time counts from the newest of: the
last request in the site's nginx access log that came from a browser
(wpdev's own checks and WordPress calling itself don't count), when the
site was last switched on, when nginx last started, and when the limit
was set or changed. So a stack that was down all weekend doesn't switch
every site off the minute it comes back, and turning auto-off on never
switches off a site that was already idle: its clock starts then. A site that's being shared is left on. The api container
checks once a minute (`wpdev auto-off --due`); run that from cron to have
it without the api.

In the dashboard, each site card has a power button (an off card fades and
offers **Switch on**), and **Manage → Power** has the switch, when it went
off and why, and the auto-off choice.

## Sharing a site with other devices

To show a site on a phone, a tablet or someone else's computer, say for a
presentation:

```bash
wpdev share mysite on                     # for an hour, on your network: http://<LAN IP>:39100
wpdev share mysite on --for=2h --public   # and at a temporary https://….lhr.life address, from anywhere
wpdev share mysite on --password=demo123  # visitors sign in as "preview" first
wpdev share mysite on --admin             # include wp-admin and the login page (left out by default)
wpdev share mysite                        # its addresses and when it ends
wpdev share                               # every shared site
wpdev share mysite off
```

Each shared site gets a small proxy of its own (`wpdev-share-<site>`, an
`nginx:alpine` container on the stack's network) that publishes the first
free port from 39100 for as long as the share lasts, on every interface
(`SHARE_BIND` in `.env` narrows that). The stack itself publishes no extra
ports, so a port something else holds is just skipped. The proxy forwards
to the site's own vhost with the site's own Host, so WordPress runs
exactly as it always does, and rewrites the site's address in what comes
back -- HTML, CSS, JS, JSON (escaped and URL-encoded forms too), redirects
and cookies -- to whichever address the visitor used. Nothing is installed
in WordPress and nothing in its database changes.

`--public` adds a tunnel from [localhost.run](https://localhost.run) (free,
no account) over SSH to that proxy, in a container of its own
(`wpdev-share-tunnel-<site>`, the api image), with localhost.run's host key
pinned. The free address
can change if the tunnel reconnects; the dashboard shows the current one.
Cloudflare's quick tunnels were the first choice, but their client can't
reach Cloudflare through an HTTP proxy, which many networks need.

A share always ends: after `--for` (1 minute to 1 day, an hour unless
given), checked each minute by the api, or on `wpdev down`. wp-admin,
the login page and xmlrpc.php aren't reachable through it unless `--admin`
(admin-ajax.php is, for front-end features), every response carries
`X-Robots-Tag: noindex`, and only that one site is exposed -- not the
dashboard, Adminer or any other site. If a phone on your network can't
connect, this machine's firewall is the usual reason: allow the port shown.

In the dashboard: the share button on a site's card, or **Manage →
Share**, with copy buttons, QR codes, the countdown, **+1 hour** and **Stop
sharing**. Shared sites carry a *Shared* chip.

## Default plugins

Every site provisioned by `wpdev add` has its plugin list adjusted once,
at creation time — this doesn't run again on an existing site:

- **Removed**: Hello Dolly and Akismet, WordPress's own stock defaults.
  Nobody uses either on a local dev box, so they're just clutter in the
  plugins list.
- **Installed + activated**: [Query Monitor](https://wordpress.org/plugins/query-monitor/)
  (queries, hooks, template parts, HTTP API calls, PHP errors — the
  standard WP debugging plugin) and
  [WP Crontrol](https://wordpress.org/plugins/wp-crontrol/) (view, run, and
  debug scheduled cron events from wp-admin — the natural companion to
  this project's real WP-Cron setup, see below).

Neither depends on Redis or the full-page cache — they're just a better
default for every site regardless of what else is turned on.

**None of `wpdev`'s core functionality depends on any of these plugins
actually installing** — including Redis's own `redis-cache` plugin.
Every plugin install in `wpdev add` is best-effort: if one fails (no
network reaching wordpress.org, wordpress.org itself being down, a
transient error), it prints a warning and the site still finishes
provisioning and becomes reachable, just without that one plugin. Found
and fixed live by forcing a real network failure during provisioning —
every plugin install here used to be able to take the *entire site*
down with it if it failed, which defeats the point of a plugin being
optional.

## File permissions

Every file in `sites/` is owned by **you**, whoever writes it. That includes
WordPress updating a plugin from wp-admin, a media upload, `wpdev wp …`,
WP-Cron, a `wpdev clone`, or a snapshot restore. So your editor can change
anything WordPress wrote, and WordPress can change anything you wrote, with
no sudo, no shared group, and no `chmod` dance.

How: every process that writes site files runs as your own uid/gid.

- **PHP-FPM, wp-cli and cron** all run as `www-data` inside the php
  containers. At startup, `php/entrypoint.sh` renumbers `www-data` to your
  uid/gid (`API_UID`/`API_GID` in `.env`, which `wpdev up` detects from
  `id -u`/`id -g`). `wpdev` runs wp-cli as `www-data` rather than as root,
  and the crontab runs its job as `www-data` too.
- **nginx's worker processes** are renumbered the same way
  (`nginx/host-user.sh`). They share the full-page cache with PHP, and
  nginx-helper purges a page on save by deleting nginx's cache file for it.
  That only works when both run as the same user.
- **`wpdev shell php`** opens a shell as `www-data` too, so a `composer
  install` run in there produces files you own. For root, use `docker exec
  -it wp-phpXX sh`.

Before this, wp-cli wrote as **root** and PHP-FPM as **uid 33**. Each
side's files were read-only to the other and to you, which produced
`Could not create directory` and `Could not create the upgrade-temp-backup
directory` errors in wp-admin, and permission errors in your editor.

### Sites created before this, or copied in from elsewhere

Files from an older version of this project, or from another machine or
local tool, can be owned by root, by uid 33, or by another user, or can lack
the owner write bit. `wpdev doctor` checks every site and tells you when:

```
⚠   1000+ path(s) under sites/mysite aren't owned by you or aren't writable — … Run: wpdev fix-perms mysite
```

```bash
wpdev fix-perms mysite    # one site
wpdev fix-perms --all     # every site
```

This `chown`s the site to you and makes everything owner-writable. It
doesn't follow symlinks, and it doesn't touch the mode bits of files you
already own. The dashboard has the same thing as a **Fix file permissions**
button in each site's Overview tab. `add`, `clone` and `restore` all finish
by doing this for the site they just wrote, so a site that came out of any
of them never needs it.

`wpdev doctor` also warns if a php container is still running PHP as a
different user than you (one started from an older checkout). `wpdev up`
recreates it.

## Production media proxy

A local copy of a real site usually has the database but not the uploads
folder (often many gigabytes). Plugins like `wp-local-development-tools`
deal with that by rewriting media URLs to production, so the *browser*
fetches every image from production itself. That needs a plugin in the
site, and breaks when this machine resolves production's hostname
differently. A common example is an `/etc/hosts` line pinning
`example.com` to an internal address so you can reach production's
wp-admin: the local site's media then times out (`NS_ERROR_NET_TIMEOUT`).

The media proxy does it in nginx instead, with no plugin and no change to
WordPress:

```bash
wpdev media-proxy mysite https://example.com/blog   # turn on, with production's URL
wpdev media-proxy mysite on                         # turn on again (URL remembered)
wpdev media-proxy mysite off                        # missing uploads are 404s again
wpdev media-proxy mysite                            # show the current state
```

With it on, `/wp-content/uploads/` is served from the local folder as
usual. Only a file that's **missing locally** is streamed from the same path
on production (`https://example.com/blog/wp-content/uploads/…`). Media URLs
stay the site's own, so the browser only talks to the local site, and your
`/etc/hosts` stays free for production's wp-admin.

- **No plugin, no `wp-config.php` change.** Deactivate plugins that rewrite
  media URLs to production (they'd send the browser to production again);
  `on` warns when `WP_PRODUCTION_DOMAIN` is defined.
- **Nothing is downloaded or stored.** It's a pass-through with no cache on
  disk. Files you add locally (new uploads, a partial copy) are served
  first.
- **Your hosts file doesn't affect it.** The containers' normal DNS
  (`systemd-resolved` on the Docker bridge, see "Host environment") answers
  from `/etc/hosts`. So the proxy has its own `resolver`: your machine's
  real upstream DNS servers, read from `systemd-resolved`, falling back to
  `1.1.1.1`.
- **Nothing local reaches production.** Cookies and `Authorization` aren't
  forwarded. Production's `Set-Cookie`, HSTS and `Alt-Svc` headers are
  dropped, and its redirects are rewritten to stay on the local site.
- **It survives everything else.** The location blocks live in
  `nginx/sites/media-proxy/<domain>.conf`, which the site's vhost includes,
  so `wpdev cache on/off` regenerating the vhost keeps it. `clone` carries
  it over to the new domain, and `remove` deletes it.

The dashboard has the same controls in each site's **Media** tab: the
current state, the production URL, and Turn on / Update / Turn off. They're
backed by `GET`/`POST /api/sites/<site>/media-proxy`, which takes
`{"url": "…"}` or `{"mode": "on"|"off"}`.

The production URL is saved as `PRODUCTION_URL` in
`config/sites/<site>.env`. If your
network's DNS servers change, re-run `wpdev media-proxy <site> on` to pick
up the new ones.

## Admin domain

Many production sites serve wp-admin on a separate domain: a reverse
proxy answers `admin.example.com` and forwards to the public site with the
site's own `Host`, plus `X-Forwarded-Host: admin.example.com`, and the
public domain sends wp-admin there. `wpdev admin-domain` sets the same up
locally:

```bash
wpdev admin-domain mysite admin-mysite.test   # wp-admin moves to admin-mysite.test
wpdev admin-domain mysite on                  # turn on again (domain remembered)
wpdev admin-domain mysite off                 # wp-admin back on mysite.test
wpdev admin-domain mysite                     # show the current state
```

It has three parts:

1. **The admin domain is a real reverse proxy.** A server block for it
   forwards to the site's own vhost in the same nginx, with
   `Host: mysite.test`, `X-Forwarded-Host: admin-mysite.test`,
   `X-Forwarded-Proto: https`, `X-Forwarded-Port` and `X-Forwarded-For`.
   WordPress's redirects (`Location`) are rewritten to stay on the admin
   domain. Only `/wp-admin/`, `/wp-login.php`, `/wp-includes/`,
   `/wp-content/` and `/wp-json/` pass. `/` redirects to `/wp-admin/`.
   Post previews (`?preview=true`), the Customizer's preview
   (`?customize_changeset_uuid=`) and `?rest_route=` REST calls pass, and
   everything else is a 404.
2. **The site domain sends wp-admin over.** `https://mysite.test/wp-admin/…`
   and `/wp-login.php` redirect (302, so browsers don't remember it after
   `off`) to the same path on the admin domain.
   `/wp-admin/admin-ajax.php` and `/wp-admin/admin-post.php` stay, because
   public pages use them. `/wp-json/` stays too: the site's public REST
   API (used by themes, forms and plugins) keeps working on the site
   domain, as on production.
3. **wp-admin's URLs point at the admin domain.** WordPress builds its URLs
   from `siteurl`/`home`, so without help every link, form and script in
   wp-admin would point back at the site domain.
   - **If the project has its own admin-domain code** (it defines
     `WP_ADMIN_DOMAIN`, e.g. a mu-plugin reading it from `.env`), that's
     used as is, the same code as on production. `on` checks
     `WP_ADMIN_DOMAIN` matches, and warns when it doesn't.
   - **Otherwise `on` installs wpdev's mu-plugin**,
     `wp-content/mu-plugins/wpdev-admin-domain.php`, and `off` removes it.
     For requests through the admin domain only (the header plus a
     connection from nginx itself, so a browser can't fake it), it
     rewrites URLs on the site's own host (admin, login/logout, includes,
     content, plugins, REST, previews, scripts and styles) and the `Host`
     WordPress sees (list-table links, wp-admin's canonical URL,
     `redirect_to`). It allows redirects to the admin domain, and keeps the
     Customizer's preview on it. Media URLs stay on the site domain, so
     images you insert into posts point at the public site. Its source is
     `wordpress/mu-plugins/wpdev-admin-domain.php`.

**Logins and the REST API.** You log in on the admin domain, so the login
cookie only goes to the admin domain. You aren't logged in on the site
domain (no admin bar there), and REST calls wp-admin makes to the site
domain (the block editor, Site Health, many plugin screens) would be
anonymous and fail with 401/403. wpdev's mu-plugin points `rest_url()` at
the admin domain, which forwards `/wp-json/`. If your project has its own
admin-domain code, filter `rest_url` there the same way as `admin_url`.
The Customizer has the same problem: it previews the site domain unless
`home_url()` points at the admin domain while customizing (wpdev's
mu-plugin does this).

**Full-page cache.** Forwarded requests arrive with the site's own
`Host`, so the page cache could store an admin-domain response (e.g.
`/wp-json/`, whose links point at the admin domain) and serve it on the
site domain. The cached vhost never caches requests that carry
`X-Forwarded-Host`, and `on` regenerates a cached vhost from before this
rule (and purges the cache).

- **Certificate and hosts.** `on` issues an mkcert certificate for the
  admin domain, and prints the `/etc/hosts` line when it's missing (from
  the dashboard it adds the line itself).
  `wpdev hosts` lists admin domains too, and `wpdev cert <site>` reissues
  both certificates. `wpdev doctor` checks the certificate, the hosts
  entry, and that something rewrites wp-admin's URLs (the project's
  `WP_ADMIN_DOMAIN` code or wpdev's mu-plugin). Changing to another domain
  removes the old domain's certificate.
- **It survives everything else.** The admin server block lives in
  `nginx/sites/admin-domain/<site-domain>.conf` (included from
  `nginx/sites/default.conf`), and the site-domain redirects in
  `nginx/sites/admin-domain/frontend/<site-domain>.conf` (included from
  the site's vhost), so `wpdev cache on/off` keeps both. `remove` deletes
  them with the certificate. `clone` doesn't copy them or wpdev's
  mu-plugin, because one domain can't belong to two sites; give the clone
  its own.

The dashboard has the same controls in each site's **Admin domain** tab,
backed by `GET`/`POST /api/sites/<site>/admin-domain`, which takes
`{"domain": "…"}` or `{"mode": "on"|"off"}`.

> Generated from the repository's [README](https://github.com/itsomidho/wp-local-dev#readme) by `scripts/wiki-sync.mjs`. Edit the README, not this page.
