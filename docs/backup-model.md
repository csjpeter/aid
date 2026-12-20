# Backup model

All backup tooling lives in `backup/`. One entry point: `backup/aid-backup`.

## What is protected, where it goes

| What | Tool | Target (`~/backup/`) | Retention |
|---|---|---|---|
| GitHub repos (own account) | `github-sync.sh` | `github/<repo>` (live mirror) | none: fetch only, never prunes |
| `~/.claude`, `~/.local/share/claude-userdata` | `claude-backup.sh` | `claude/`, `claude-userdata/` | hourly 24, daily 7, weekly 4, monthly 12 |
| t14-only git repos (no GitHub remote) | `t14-backup.sh` | `t14/repos/<path>.git` (bare mirror) | none: objects never pruned |
| t14 folders that are not git repos | `t14-backup.sh` | `t14/files/<path>/{daily,weekly,monthly}` | daily 7, weekly 4, monthly 12 |

The t14 lists live in `~/.config/aid-backup/t14.conf` (example:
`backup/t14.conf.example`), not in the script.

## Schedule (crontab)

```
0 * * * *   aid-backup auto
```

`auto` runs hourly: `claude` every time; `t14` and `github` only when their
last success (a stamp file in `~/.local/state/aid-backup/`) is older than 20 h
and t14 is reachable. A laptop that slept through the night (a plain 03:30
cron entry would be skipped, cron does not catch up) therefore makes the
backup in the first hour after it wakes up. A failed step leaves its stamp
alone, so it is retried the next hour.

Output goes to `~/aid-backup.log` (each `auto` run starts with a timestamp
line). `aid-backup status` shows the state of every backup; `aid-backup all`
runs every step unconditionally and reports each failure.

## E-mail alerts

`auto` sends an e-mail when a step fails, when `t14`/`github` have had no
successful run for 72 h because t14 is unreachable, and when a stuck run has
blocked `claude` for 24 h. At most one e-mail per problem per day.

Addresses live outside the repository, in `~/.config/aid-backup/notify.conf`:

```
MAIL_FROM=sender@example.org          # an email-cli account with SMTP
MAIL_TO="one@example.org two@example.org"
```

No e-mail can be sent while the machine is off or cron does not run.
Only one `auto` run is active at a time (`flock`).

## Guarantees

- A Claude snapshot is ONE file, `<tier>/<label>.tar.gz`. For an sshfs-mounted
  source (`~/.claude` is normally a mount of t14's) `tar` runs on the sshfs
  host, reading its local disk, and the compressed stream comes here: no
  per-file traffic over sshfs. Daily/weekly/monthly entries are hard links to
  the hourly file (no copy, no extra space). A copy of `~/backup` that does not
  keep hard links (rsync without `-H`) still sees a handful of large files,
  not thousands of small ones per snapshot.
- A Claude snapshot gets a name only when it is complete: the archive is written
  to `hourly/.partial.tar.gz` (one, overwritten), must pass `gzip -t`, and only
  then is renamed. On a failure nothing is promoted or pruned, so an incomplete
  backup never pushes out a good one. A source that became empty (unmounted
  network folder) counts as a failure. `tar` exit 1 (a file changed while being
  read) is a warning, not a failure.
- Snapshots of the earlier directory format (rsync `--link-dest`) are still
  listed, promoted, pruned and restored; they age out by the normal retention.
- `~/.claude/jobs/*/tmp` (scratch space of background jobs) is not backed up.
- `github-sync.sh` never deletes a local branch, tag or commit; a force push
  on the remote is saved as a `backup/<timestamp>/...` tag; only fast-forward
  merges happen. (If the remote history was rewritten on purpose, e.g. to
  remove a private name, align the clone by hand with `reset --hard`.)
- A t14 repo mirror holds the committed state only. `t14-backup.sh` warns when
  the working tree has uncommitted changes: commit them on t14 to include them.
- Snapshots are ordered **by name**, never by mtime (rsync keeps the source
  mtime, so a fresh snapshot of an unchanged source would look the oldest).
- Everything is on the same machine (gulliver) as the sources of the t14
  copies are on t14: gulliver and t14 back each other up. There is no off-site copy.

## Restore

- Claude config: `claude-backup.sh restore [SNAPSHOT]` (the current directory is
  kept as `<dir>.bak`). By hand: `tar -xzpf <snapshot>.tar.gz -C <dest>`.
- t14 repo: `git clone ~/backup/t14/repos/<name>.git <dest>`.
- t14 folder: copy back from `~/backup/t14/files/<name>/daily/<date>/`.
- GitHub repo: it is a normal clone in `~/backup/github/<repo>`.

## Working away from home: `claude-travel.sh`

`~/.claude` on gulliver is normally an sshfs mount of t14's `~/.claude`.
`claude-travel.sh go` switches to a local copy in this order, so nothing
depends on the network after the unmount:

1. `claude-backup.sh backup --refresh`: fresh local snapshot (mount still alive)
2. `claude-share.sh sync-json`: `~/.claude.json`, the newer side wins
3. stop and disable the two mount services
4. copy the latest local snapshot into the now plain `~/.claude`

`go --from-backup` skips steps 1-2 and uses the latest existing snapshot as it
is: usable with no connection to t14 (for example if you forgot to switch
before leaving). `back` merges the local changes up to t14 without deleting
anything there (overwritten files go to `~/.claude/.travel-backup/<stamp>/`,
`history.jsonl` is stored beside the original, not merged), moves the local
copies aside as `<dir>.travel-<stamp>` and restores the mounts. Both refuse to
run while a `claude` process runs. `--dry-run` prints the steps. The real switch
has not been exercised yet because the first test needs a Claude-free moment.
