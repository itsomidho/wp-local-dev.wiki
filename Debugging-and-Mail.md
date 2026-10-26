## WordPress debug mode and debug.log

```bash
wpdev debug mysite                     # WP_DEBUG & co. as WordPress sees them, and the log's size
wpdev debug mysite on                  # WP_DEBUG on, logging to wp-content/debug.log, not on the page
wpdev debug mysite off
wpdev debug mysite set SCRIPT_DEBUG true   # or WP_DEBUG_LOG, WP_DEBUG_DISPLAY, SAVEQUERIES
wpdev debug-log mysite                 # its last 200 lines (--lines=N), --follow to keep watching
wpdev debug-log mysite clear
```

`wpdev debug` edits `wp-config.php` itself rather than through `wp config
set`: a wpdev site defines `WP_DEBUG` twice (its own value, and WordPress's
`if ( ! defined( 'WP_DEBUG' ) )` fallback), and `wp config set` changes
only one of them, possibly the one that never runs. Every `define()` of
the constant is rewritten (or one added before "That's all, stop
editing!"), and the result is read back from WordPress to confirm it took.

A `debug.log` past 50 MB is moved to `debug.log.1` (replacing the previous
one) by the same once-a-minute check that runs scheduled backups. Every
site's vhost refuses `*.log` over the web; vhosts from before that rule
get it on the next `wpdev up`.

In the dashboard, the **Debug** page (in the sidebar; `#/debug/<site>`
opens it on a site) has a site's switches beside its log: newest first, by
level (fatal, warning, notice, deprecated, database, other), searchable,
with stack traces folded into their entry and similar messages grouped
(`×4,999 Duplicate entry …`) — and **Go live** to watch new entries
arrive. A site's **Manage → Debug** tab keeps the switches for a quick
change, with a button to that site's log on the Debug page.

## Xdebug

Xdebug is installed but only attaches on demand
(`xdebug.start_with_request=trigger` in `php/xdebug.ini`), so normal page
loads aren't slowed down. Trigger it per-request with the "Xdebug helper"
browser extension, or `?XDEBUG_TRIGGER=1`. VS Code config is in
`.vscode/launch.json` ("Listen for Xdebug (wp-local-dev)"), listening on 9003.

## Mail catching (Mailpit)

Every site's outgoing mail — password resets, WooCommerce order emails,
contact form notifications, comment alerts, anything sent via `wp_mail()` —
is caught by [Mailpit](https://mailpit.axllent.org/) instead of actually
being delivered. Nothing to configure per site: PHP's `mail()` (what
`wp_mail()` uses by default) is relayed to Mailpit at the PHP-container
level via `msmtp` (`php/msmtprc` + `php/mail.ini`), so it works
automatically for every site — including ones that predate this feature.

```bash
wpdev mailpit
```

Opens the web inbox at `http://localhost:39003`. Real SMTP too, at
`localhost:39004`, if some tool wants to connect directly instead of going
through `mail()`.

> Generated from the repository's [README](https://github.com/itsomidho/wp-local-dev#readme) by `scripts/wiki-sync.mjs`. Edit the README, not this page.
