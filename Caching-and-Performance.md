## Performance

Defaults are tuned for a development machine, not for surviving a power cut:

- **MySQL** (`mysql/wpdev.cnf`) runs with no binary log, flushes its redo log
  about once a second instead of on every commit, has a 512M buffer pool, and
  `performance_schema` off. Small writes (WordPress makes many) are around 6x
  faster. The trade-off: an OS crash or power loss can lose the last second of
  writes. Your data is otherwise safe; `wpdev backup` and snapshots are
  unaffected. Edit the file and run `wpdev restart mysql` to change it.
- **PHP-FPM** (`php/fpm-pool.conf`) allows up to 16 workers per PHP version
  (the image default is 5), so a busy admin screen doesn't queue behind itself.
- **`wpdev status`** reads whether the Redis object cache is connected from the
  site's drop-in file and one ping, rather than booting WordPress per site.

Upgrading from a version without `mysql/wpdev.cnf`: MySQL's old binary logs
stay on disk (they were hundreds of MB). Once `wpdev update` has recreated the
database container, remove them with
`docker exec wp-mysql sh -c 'rm -f /var/lib/mysql/binlog.*'` and
`wpdev restart mysql`.

## Redis object cache

Every site provisioned by `wpdev add` gets the [redis-cache](https://wordpress.org/plugins/redis-cache/)
plugin, installed, activated, and enabled against the shared `redis`
container automatically — no per-site setup needed. Since Redis is shared
across all sites, each site's `wp-config.php` sets its own
`WP_REDIS_PREFIX` (its site name) so cache keys never collide between sites.

```bash
wpdev wp mysite redis status     # connection status, drop-in, hit/miss info
wpdev shell redis                # raw redis-cli, e.g. KEYS mysite:*
```

Redis has no volume — it's purely a cache, so a restart just means the next
few page loads repopulate it. `wpdev remove` flushes a site's own keys.

## Full-page cache (nginx FastCGI)

Off by default — Redis above only caches WordPress's own objects/queries;
this caches entire rendered HTML pages at the nginx level, the same way a
production box fronted by something like WordOps often does. Useful for
catching cache-interaction bugs locally (stale content after an edit,
logged-in users seeing an anonymous-cached page, broken cache-busting on a
form submit) before they show up somewhere that actually matters.

```bash
wpdev cache mysite on     # regenerates mysite's nginx vhost with caching added
wpdev cache mysite off    # regenerates it back to plain (no caching)
wpdev cache-purge         # clears the cache -- shared across every site
                           # that has it enabled, not per-site
```

Bypassed automatically for logged-in users, commenters, password-protected
posts, `POST` requests, anything with a query string, and `/wp-admin/`,
`wp-login.php`, `wp-cron.php`, `xmlrpc.php` — the standard WordPress FastCGI
cache recipe. Check what actually happened on any request:

```bash
curl -skI https://mysite.test/ | grep -i x-fastcgi-cache
# MISS the first request, HIT after, BYPASS whenever the rules above apply
```

### Auto-purge on save ([nginx-helper](https://wordpress.org/plugins/nginx-helper/))

`wpdev cache <site> on` also installs and configures the nginx-helper
plugin, so saving a post actually invalidates that stale cache instead of
leaving it to expire on its own after the TTL. It's configured to use
nginx-helper's "unlink files" purge method — deleting the exact cache
file directly from disk — rather than its default (an HTTP request back
to nginx), because that default needs a commercial/third-party nginx
module (`ngx_cache_purge`) this project's stock `nginx:alpine` image
doesn't have. "Unlink files" needs real filesystem access to the same
cache nginx wrote to, which is why the `wp_fastcgi_cache` volume in
`docker-compose.yml` is shared between the `nginx` and every `phpXX`
service, not kept container-local.

Turning cache `off` deactivates the plugin again (it has nothing to
purge without caching on); the 30+ other plugin settings (purge rules,
Redis options for an unrelated caching mode the plugin also supports,
etc.) are set once from the plugin's own documented defaults, not
guessed — verified directly against its source.

**The core caching feature doesn't depend on this plugin.** Installing
it needs the internet (downloading from wordpress.org); the actual
FastCGI cache — MISS/HIT/BYPASS, TTL, every bypass rule above — is pure
nginx config with zero WordPress involvement. If the plugin install
fails for any reason, `wpdev cache <site> on` still enables real caching
and just prints a warning instead of aborting — confirmed by forcing the
install to fail on purpose. You'd only lose auto-purge-on-save, and can
still clear things manually with `wpdev cache-purge` or just wait out
the TTL. Re-running `wpdev cache <site> on` retries the plugin setup.

A config change (or a stale page from before you last purged) can still
show up as a `HIT` until you `wpdev cache-purge` — the cache stores the
whole response including headers, so toggling or editing doesn't
retroactively fix what's already sitting in it.

### Per-site TTL, extra bypass cookies, and extra bypass paths

Three optional settings in `config/sites/<site>.env` (see
[Per-site settings](Getting-Started#per-site-settings)), read when you run
`wpdev cache <site> on`:

```
CACHE_TTL=5m                 # a plain duration, e.g. 5m or 1h -- defaults to 60m
CACHE_BYPASS_COOKIES=…       # space-separated cookie names, added to the baseline rules above
CACHE_BYPASS_PATHS=…         # space-separated URL paths, added to the baseline rules above
```

Both bypass lists take plain names, never nginx regex — a trailing `*`
means "starts with" (for a cookie with a dynamic suffix, or a path whose
sub-pages should all bypass too), anything else must match exactly:

```
CACHE_BYPASS_COOKIES=woocommerce_items_in_cart wp_woocommerce_session_*
CACHE_BYPASS_PATHS=/cart/ /checkout/*
```

The two lists aren't matched the same way under the hood, deliberately.
Cookies use a loose substring match, same as the baseline WordPress rules
already did — a cookie name colliding by coincidence with another
cookie's name or value is rare enough not to matter. Paths are anchored
(`^pattern$` for an exact path, `^pattern` for a prefix) because URL
hierarchies routinely share prefixes for real — a loose substring match on
`/cart/` would also incorrectly bypass `/shop/cart/`.

`wpdev cache` validates every line against a strict whitelist and escapes
it itself before it reaches nginx, so a typo fails here with a clear
message instead of silently breaking the generated config or (worse)
being interpreted as nginx syntax. A bare `*` or a leading `*` (e.g.
`*_session`, `*/checkout/`) is rejected either way — the contract is
prefix-only, and only at the end.

## Real WP-Cron

WordPress's default "cron" isn't a real scheduler — it only checks for due
events on a page load, so scheduled posts, WooCommerce order processing,
and plugin maintenance tasks can silently sit unrun on a quiet local site
with little traffic. Every site `wpdev add` creates gets
`DISABLE_WP_CRON` set automatically, and each PHP container (php81–php84)
runs its own cron daemon that processes the actual due events for every
site assigned to *its* version (see "Multiple PHP versions" above), once a
minute, regardless of whether anyone loads a page:

```bash
tail -f logs/cron.log             # watch it run
wpdev wp mysite cron event run --due-now   # trigger a site's cron manually, right now
```

This is genuinely necessary, not theoretical — building this surfaced a
real backlog of dozens of unrun events (Yoast SEO, Gravity Forms, Elementor,
All-in-One WP Migration) on the sites in this repo that had been silently
queued for who knows how long under the old page-load-triggered pseudo-cron.

A few things worth knowing if you ever touch `php/crontab` or
`php/wp-cron-runner.sh`:

- The crontab file (and `entrypoint.sh`, which writes `/etc/php-version` at
  startup) are **baked into the image**, not bind-mounted like the other
  `php/*` configs — Debian's `cron` silently ignores `/etc/cron.d` files
  that aren't root-owned and non-group-writable, which a bind mount can't
  guarantee (it inherits the host file's ownership). Changing either needs
  `docker compose build php81 php82 php83 php84`, not just an edit.
- `wp-cron-runner.sh` **is** bind-mounted and does pick up edits live in
  principle, but some editors/tools replace-rather-than-modify a file on
  save, which can orphan an already-open bind mount — if a change doesn't
  seem to take effect, `docker compose restart php81 php82 php83 php84`
  forces a fresh mount.
- The runner is `flock`-guarded against overlapping itself — a slow event
  (a big first-run backlog, or just a slow plugin hook) can take longer
  than cron's one-minute interval, and without the lock, overlapping runs
  pile up.

> Generated from the repository's [README](https://github.com/itsomidho/wp-local-dev#readme) by `scripts/wiki-sync.mjs`. Edit the README, not this page.
