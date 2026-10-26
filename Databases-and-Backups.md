## Snapshots

```bash
wpdev snapshot mysite before-risky-plugin-update   # label is optional
wpdev snapshots mysite                             # list what's saved
wpdev restore mysite                               # defaults to the latest snapshot
wpdev restore mysite 20260115_143022_before-risky-plugin-update
```

Take a snapshot before doing anything you might want to undo — updating a
plugin, testing a theme change, whatever. Each snapshot is a full files +
database backup, stored under `snapshots/<site>/<timestamp>[_label]/`
(git-ignored — these live on disk only, never committed).

`restore` overwrites the site's *current* files and database with the
snapshot's, and flushes that site's Redis cache afterward so you don't end
up looking at stale cached content from before the rollback. It asks you to
type the domain to confirm first (skip with `--yes` for scripted use) — the
current state is not auto-saved before restoring, so if you want to keep it,
take a snapshot of it first.

Snapshots are never deleted automatically — not by `restore`, and not by
`wpdev remove` on the site they belong to (a safety net shouldn't quietly
disappear as a side effect of something else). Clean up `snapshots/<site>/`
by hand when you no longer need them.

## Full-stack backup and restore

```bash
wpdev backup                       # -> backups/all_databases_<timestamp>.sql
wpdev restore-all                  # restores the latest backup in backups/
wpdev restore-all path/to/file.sql # or a specific one (.sql or .sql.gz)
```

`wpdev backup` used to be one-directional — the only way to actually use a
dump was hand-crafting a `mysql < dump.sql` yourself. `restore-all` replaces
*every* database currently in MySQL with the backup's contents, so it asks
you to type `RESTORE` (not just `y`/`yes`) before doing anything — skip with
`--yes` for scripted use — and doesn't back up the current state first — run
`wpdev backup` right before it if you want to keep what's there now.

## Scheduled database backups

Each site can back up its own database, now or on a schedule, into
`backups/<site>/` as `<site>_<UTC time>Z_<manual|auto>.sql.gz`:

```bash
wpdev db-backup mysite                       # now (also: several sites, or --all)
wpdev db-backups mysite schedule 6h --keep=10  # automatically every 6 hours, newest 10 kept
wpdev db-backups mysite schedule off         # stop
wpdev db-backups mysite                      # list: file, kind, bytes, time
wpdev db-backups mysite rm <file>            # delete one
wpdev db-import mysite backups/mysite/<file> # restore one
```

An interval is a number and `m`, `h`, `d` or `w` (`30m`, `12h`, `1d`, `1w`;
5 minutes at least), saved in the site's `config/sites/<site>.env` as
`BACKUP_EVERY` / `BACKUP_KEEP` (7 unless set). Only automatic backups are
pruned; ones you make yourself stay until you delete them.

The api container keeps the schedule: once a minute it runs
`wpdev db-backup --due`, which backs up each site whose newest automatic
backup is older than its interval. So backups run while the stack is up,
and a stack that was down catches up with one backup per site when it
starts again. To run them without the stack's api, call
`wpdev db-backup --due` from cron instead.

In the dashboard, it's the **Backups** part of a site's **Manage →
Database** tab: pick an interval, back up now, and download, restore or
delete each backup. A restore there first backs up the current database,
so it can be undone. Removing a site leaves its backups in place.

## Sharing a site's database

`wpdev backup` dumps every database at once — useful for a full-stack backup,
not for handing one site's data to someone else. For that:

```bash
wpdev db-export mysite                       # -> backups/mysite_<timestamp>.sql.gz
wpdev db-export mysite mysite-for-bob.sql.gz # or a specific path
wpdev db-export mysite --tables=wp_posts,wp_postmeta  # only some tables
wpdev db-tables mysite                       # its tables: name, rows, bytes

wpdev db-import mysite that-file.sql.gz      # .sql or .sql.gz, auto-detected
wpdev db-import mysite prod.sql.gz --rewrite-urls  # and re-point its URLs here
wpdev db-import mysite prod.sql.gz --tables=wp_posts,wp_postmeta  # just those
```

`db-import` **replaces** the site's entire current database (asks you to
confirm — skip with `--yes` for scripted use) and flushes its Redis cache afterward. If the dump came from a
different domain (production, say), add `--rewrite-urls`: it reads the
dump's own `home` option and search-replaces that URL, then its bare host,
with this site's across every table (GUIDs left alone). Without it,
`wpdev` prints the `wp search-replace` command to run yourself. If the
import fails part way, MySQL's error is shown.

With `--tables=`, only those tables are replaced and the site's others are
kept: the dump is loaded into a scratch database first, and the chosen
tables are moved across, so a dump that fails to load leaves the site
untouched. `--rewrite-urls` then re-points URLs in those tables only.

The dashboard does both from a site's **Manage → Database** tab, with a
checklist of tables for each: the site's own for an export, and, for an
import, the ones in the dump you pick (read in the browser before
anything uploads). Type the domain to confirm an import; URL re-pointing
is on by default.

> Generated from the repository's [README](https://github.com/itsomidho/wp-local-dev#readme) by `scripts/wiki-sync.mjs`. Edit the README, not this page.
