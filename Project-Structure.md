## Project structure

```
wp-local-dev/
├── docker-compose.yml           # mysql, php74-85 (on demand), redis, mailpit, nginx, adminer, api, dashboard
├── .env                         # DB password, ports, optional build proxy (git-ignored)
├── .env.example                 # template for .env, copied by install.sh
├── wpdev                        # the whole interface — `wpdev help` (see Getting started)
├── install.sh                   # curl|bash installer (see Installation)
├── install-mkcert.sh            # one-time mkcert installer, called by `wpdev install-mkcert`
│
├── completions/                 # see Tab completion
│   ├── fish/wpdev.fish
│   ├── bash/wpdev.bash
│   └── zsh/{_wpdev,wpdev.plugin.zsh}
│
├── data/
│   └── iana-tlds.txt            # real top-level domains `add` refuses (`wpdev update-tlds`)
├── scripts/
│   └── edit-in-terminal.sh      # opens a site in Neovim in a terminal window (`wpdev open --editor=nvim`)
│
├── api/                         # HTTP API wrapping wpdev — see "API service"
│   ├── Dockerfile
│   ├── entrypoint.sh            # drops from root to your own uid/gid before running anything
│   ├── server.js
│   ├── lib/
│   │   ├── wpdev.js              # exec/stream wrapper — the only code that calls wpdev
│   │   └── systemStats.js        # host CPU/memory/disk -- not wpdev, see "Web dashboard"
│   └── package.json
│
├── dashboard/                   # React GUI for the api service — see "Web dashboard"
│   ├── Dockerfile                # build: npm run build; runtime: nginx serving dist/
│   ├── docker-entrypoint.sh      # renders config.js from .env's API_PORT on every start
│   ├── nginx.conf
│   └── src/
│       ├── api.js                # fetch + SSE client for the api service
│       ├── theme.js               # dark/light persistence, follows prefers-color-scheme
│       └── components/
│           ├── Header.jsx, SitesPanel.jsx, MachineStats.jsx
│           ├── AddSiteDialog.jsx, SiteManageDialog.jsx, ConfirmDialog.jsx
│           ├── LogModal.jsx, StatusTable.jsx, Terminal.jsx
│
├── mysql/
│   └── wpdev.cnf                # MySQL dev tuning: no binary log, lazier fsync, 512M buffer pool
│
├── php/
│   ├── Dockerfile               # wordpress:php${PHP_VERSION}-fpm + xdebug + phpredis + msmtp + cron + wp-cli
│   ├── install-php-extensions   # mlocati/docker-php-extension-installer, used by the Dockerfile
│   ├── xdebug.ini
│   ├── fpm-pool.conf            # PHP-FPM worker pool (up to 16 workers instead of 5)
│   ├── mail.ini                 # sendmail_path -> msmtp
│   ├── msmtprc                  # msmtp: relay to mailpit:1025
│   ├── crontab                  # /etc/cron.d entry — baked into the image, see "Real WP-Cron"
│   ├── wp-cron-runner.sh        # runs due cron events for every site, once a minute
│   └── entrypoint.sh            # starts cron, then hands off to the base image's entrypoint
│
├── nginx/
│   ├── nginx.conf
│   ├── sites/                   # one *.conf per site, served directly — no enable/disable step
│   │   ├── site.conf.template   # used by `wpdev add`
│   │   ├── site.conf.cached.template  # used by `wpdev cache <site> on`
│   │   └── default.conf         # catch-all for unmatched domains
│   └── ssl/{certs,private}/     # mkcert output
│
├── sites/<name>/                 # each site's own files: WordPress core + wp-content (git-ignored)
│
├── config/sites/<name>.env       # wpdev's settings + credentials per site (git-ignored, mode 600)
│
├── logs/
│   ├── nginx/                   # access/error logs, per site
│   └── cron.log                 # real WP-Cron activity, every site, one file
│
├── snapshots/<site>/            # `wpdev snapshot`/`restore` (git-ignored, created on demand)
├── backups/                      # `wpdev backup`/`db-export`, and <site>/ for db-backup (git-ignored, created on demand)
│
├── .vscode/launch.json          # Xdebug VS Code config, shipped — see "Xdebug"
└── .github/workflows/           # CI: provisions real sites and exercises every feature above on each push
```

> Generated from the repository's [README](https://github.com/itsomidho/wp-local-dev#readme) by `scripts/wiki-sync.mjs`. Edit the README, not this page.
