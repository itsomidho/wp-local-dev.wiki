A Docker-based environment for running any number of independent WordPress
sites locally — each with its own PHP version, database, SSL certificate,
and object cache — provisioned and managed through one command, `wpdev`.
It's built to behave like a real hosting stack (Nginx + PHP-FPM + MySQL +
Redis, optional full-page caching with auto-purge, a real WP-Cron loop,
outgoing-mail capture) rather than a bare WordPress container, so bugs that
only show up under production-like conditions (stale cache, cron backlogs,
wrong PHP version) show up here too, locally, before they show up somewhere
that matters. Adding a site is one interactive call, `wpdev add`, and never
touches `docker-compose.yml`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/itsomidho/wp-local-dev/main/docs/dashboard-dark.gif">
  <img alt="The wpdev dashboard: the overview, a site's database tools, and the command cheatsheet" src="https://raw.githubusercontent.com/itsomidho/wp-local-dev/main/docs/dashboard-light.gif">
</picture>

Everything `wpdev` does is also in a web dashboard at `http://localhost:39006`
(see [Web dashboard](Dashboard-and-API#web-dashboard)).

## In this wiki

- **[Installation and Updating](Installation-and-Updating)**: Prerequisites, Installation, Uninstalling, Updating
- **[Getting Started](Getting-Started)**: Getting started, Access points
- **[Command Reference](Command-Reference)**: Command reference
- **[Dashboard and API](Dashboard-and-API)**: Web dashboard, Status dashboard, Doctor, API service
- **[Managing Sites](Managing-Sites)**: Multiple PHP versions, Cloning a site, Switching a site off, Sharing a site with other devices, Production media proxy, Admin domain, Default plugins, File permissions
- **[Databases and Backups](Databases-and-Backups)**: Snapshots, Full-stack backup and restore, Scheduled database backups, Sharing a site's database
- **[Caching and Performance](Caching-and-Performance)**: Performance, Redis object cache, Full-page cache (nginx FastCGI), Real WP-Cron
- **[Debugging and Mail](Debugging-and-Mail)**: WordPress debug mode and debug.log, Xdebug, Mail catching (Mailpit)
- **[Troubleshooting](Troubleshooting)**: Troubleshooting, Host environment, Notes
- **[Project Structure](Project-Structure)**: Project structure

## Features

- **Multi-site, multi-PHP** — any number of sites, each genuinely running
  its own PHP version (7.4–8.5) in its own PHP-FPM container, not just a
  label — and only the versions your sites use are running. See
  [Multiple PHP versions](Managing-Sites#multiple-php-versions).
- **One-command provisioning** — `wpdev add` creates the vhost, database,
  SSL certificate, WordPress install, and default plugins in one
  interactive step. See [Getting started](Getting-Started#getting-started).
- **Redis object cache** — installed, activated, and enabled automatically
  on every site, with per-site cache-key prefixing so sites never collide.
  See [Redis object cache](Caching-and-Performance#redis-object-cache).
- **Optional nginx FastCGI full-page cache** — opt-in per site, with
  auto-purge-on-save (via the nginx-helper plugin), per-site TTL, and
  configurable bypass cookies/paths. See
  [Full-page cache (nginx FastCGI)](Caching-and-Performance#full-page-cache-nginx-fastcgi).
- **Sensible default plugins** — Hello Dolly and Akismet removed, Query
  Monitor and WP Crontrol installed and activated, on every site. See
  [Default plugins](Managing-Sites#default-plugins).
- **Real WP-Cron** — an actual per-minute cron loop per PHP version, not
  WordPress's page-load-triggered pseudo-cron, so scheduled posts and
  queued jobs actually run on a quiet dev site. See
  [Real WP-Cron](Caching-and-Performance#real-wp-cron).
- **Mail catching** — every site's outgoing mail (password resets, order
  emails, notifications) is caught by Mailpit instead of actually being
  sent, nothing to configure per site. See
  [Mail catching (Mailpit)](Debugging-and-Mail#mail-catching-mailpit).
- **Correct file permissions out of the box** — wp-admin plugin/theme
  installs and media uploads just work; no manual `chown`/`chmod` needed
  after creating a site. See [File permissions](Managing-Sites#file-permissions).
- **Production media without the uploads folder** — uploads missing
  locally are streamed from production through the local site by nginx,
  with no plugin and no `wp-config.php` change, regardless of how your
  `/etc/hosts` resolves production. See
  [Production media proxy](Managing-Sites#production-media-proxy).
- **Separate admin domain** — move a site's wp-admin to its own domain
  through a reverse proxy, the way many production setups do: the site
  domain redirects wp-admin there, and the project's own admin-domain code
  (or wpdev's mu-plugin) runs as it does in production. See
  [Admin domain](Managing-Sites#admin-domain).
- **Cloning, snapshots, and backups** — duplicate a site under a new
  domain, snapshot/restore before a risky change, full-stack or per-site
  database backup and restore. See [Cloning a site](Managing-Sites#cloning-a-site),
  [Snapshots](Databases-and-Backups#snapshots), and
  [Full-stack backup and restore](Databases-and-Backups#full-stack-backup-and-restore).
- **Status and diagnostics** — `wpdev status` for a live per-site
  dashboard (HTTP, database, cache), `wpdev doctor` for problems that will
  bite you later rather than right now. See
  [Status dashboard](Dashboard-and-API#status-dashboard) and [Doctor](Dashboard-and-API#doctor).
- **Xdebug on demand** — installed but only attaches when triggered, so
  normal page loads stay fast. See [Xdebug](Debugging-and-Mail#xdebug).
- **ionCube Loader** — for themes and plugins shipped as ionCube-encoded
  PHP. Available on every PHP version except 8.0, which ionCube never
  released a loader for.
- **Adminer included** — database browsing in the browser, no extra setup.
  Container stats, images and volumes are on the dashboard's Docker page.
  See [Access points](Getting-Started#access-points) and [Web dashboard](Dashboard-and-API#web-dashboard).
- **Tab completion** — fish, bash, and zsh, completing subcommands, PHP
  versions, and site names. See [Tab completion](Installation-and-Updating#tab-completion).
- **HTTP API** — every `wpdev` command available over HTTP (with live
  progress streaming for the slow ones), for a GUI or other tooling to
  drive this stack without a shell. See [API service](Dashboard-and-API#api-service).
- **Web dashboard** — a React GUI for the API above: add/remove/clone
  sites, snapshots, caching, WP-CLI, all from the browser. See
  [Web dashboard](Dashboard-and-API#web-dashboard).

> Generated from the repository's [README](https://github.com/itsomidho/wp-local-dev#readme) by `scripts/wiki-sync.mjs`. Edit the README, not this page.
