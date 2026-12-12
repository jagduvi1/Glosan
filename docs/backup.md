# Backups

Glosan's only irreplaceable state is MongoDB. The backend mounts no volumes —
there are no uploaded files on disk — so a `mongodump` of the `glosan`
database is the complete backup.

Backups go to a **Hetzner Storage Box** via [restic](https://restic.net),
which encrypts client-side, deduplicates, and enforces retention. The same
setup runs for Cellarion on the other VM.

| | |
|---|---|
| Nightly backup | 02:30 (+ up to 15 min jitter) |
| Weekly integrity check | Sundays 03:30 |
| Retention | 7 daily, 4 weekly, 6 monthly |
| Repository | `sftp:storagebox:/home/backups/glosan` |

## Why this shape

- **Nightly, not hourly.** Vocabulary lists change slowly; a day of loss is
  acceptable and the repo stays small.
- **`Persistent=true`** on the timer, so a VM that was down at 02:30 takes the
  missed run at boot instead of silently skipping a day.
- **A weekly `restic check`.** Corruption in a backup repository is invisible
  until the day you need it. The check reads 5% of the data, which is enough to
  catch bit-rot over time without a full download every week.
- **A minimum-size guard** in `backup.sh`. `mongodump` of an empty database
  exits 0 and writes a tiny archive; without the guard, a broken database would
  produce valid-looking snapshots that rotate the good ones away within a week.
- **`forget --group-by host,tags`.** Each run stages the dump in a fresh temp
  dir, and restic groups snapshots by host *and path* by default — so every
  snapshot was a group of its own and retention never removed anything. Until
  2026-09-30 it didn't: the restore drill that day found 34 snapshots, all kept.

## First-time setup on the VM

Everything below runs as `johan` on the Glosan VM. Only step 5 needs `sudo`.

### 1. Install restic

restic is a single static binary, so it needs no package manager:

```bash
mkdir -p ~/bin
curl -fsSL https://github.com/restic/restic/releases/download/v0.16.4/restic_0.16.4_linux_amd64.bz2 \
  | bunzip2 > ~/bin/restic
chmod +x ~/bin/restic
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
```

### 2. Give the VM access to the Storage Box

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_storagebox -N "" -C "glosan-vm-backup"
```

Then append `~/.ssh/id_ed25519_storagebox.pub` to the Storage Box's
`~/.ssh/authorized_keys`.

### 3. Add the `storagebox` host entry

```
Host storagebox
  HostName u558300.your-storagebox.de
  User u558300
  Port 23
  IdentityFile ~/.ssh/id_ed25519_storagebox
  BatchMode yes
  StrictHostKeyChecking accept-new
```

### 4. Configure and initialise

```bash
cd ~/apps/glosan/scripts/backup
cp backup.env.example backup.env && chmod 600 backup.env
# edit backup.env — set RESTIC_PASSWORD to a long random string, and
# MONGO_USER / MONGO_PASSWORD to the backup user (see below)
./backup.sh
```

> **Store `RESTIC_PASSWORD` somewhere other than this VM.** Without it the
> snapshots are unreadable, and a password that only exists on the machine the
> backup protects is no password at all. Put it in a password manager.

### 5. Install the timers

```bash
sudo cp systemd/glosan-backup*.{service,timer} /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now glosan-backup.timer glosan-backup-check.timer
systemctl list-timers 'glosan-*' --no-pager
```

## A database that asks for a login

In production MongoDB runs with `--auth` on a network of its own (`db` in
`docker-compose.prod.yml`), which only the backend joins. Four users live in
the `admin` database:

| User | Roles | Used by |
|---|---|---|
| `glosan-app` | `readWrite` on `glosan` | the backend, through `MONGO_URI` in `.env` |
| `glosan-backup` | `backup`, `restore`, `readWrite` + `dbAdmin` on `glosan` | `backup.sh`, `restore.sh` (which drops the database first) and `drill.sh`, through `backup.env` |
| `glosan-ro` | `read` on `glosan` | looking things up by hand |
| `glosan-root` | `root` | creating or changing users |

The passwords are long hex strings (`openssl rand -hex 32`), so they go into
`MONGO_URI` without escaping. Keep all four in `~/apps/glosan/.env`, and in a
password manager: the backup holds only the `glosan` database, not the users.
Compose reads only `MONGO_URI`; the four password lines are for the steps
below.

```
MONGO_APP_PASSWORD=<hex>
MONGO_BACKUP_PASSWORD=<hex>
MONGO_RO_PASSWORD=<hex>
MONGO_ROOT_PASSWORD=<hex>
MONGO_URI=mongodb://glosan-app:<MONGO_APP_PASSWORD>@mongo:27017/glosan?authSource=admin
```

### Creating the users

Once per machine: before the first start with `--auth`, or on a fresh
database already running with it (MongoDB lets a client inside the container
create the first user). The passwords come from the environment, never the
command line:

```bash
cd ~/apps/glosan
export $(grep -E '^MONGO_(APP|BACKUP|RO|ROOT)_PASSWORD=' .env)
docker exec -i -e MONGO_APP_PASSWORD -e MONGO_BACKUP_PASSWORD -e MONGO_RO_PASSWORD \
  -e MONGO_ROOT_PASSWORD glosan-mongo mongosh --quiet admin <<'EOF'
const e = process.env;
db.createUser({ user: 'glosan-root', pwd: e.MONGO_ROOT_PASSWORD, roles: ['root'] });
db.auth('glosan-root', e.MONGO_ROOT_PASSWORD);
db.createUser({ user: 'glosan-app', pwd: e.MONGO_APP_PASSWORD, roles: [{ role: 'readWrite', db: 'glosan' }] });
db.createUser({ user: 'glosan-backup', pwd: e.MONGO_BACKUP_PASSWORD,
  roles: ['backup', 'restore', { role: 'readWrite', db: 'glosan' }, { role: 'dbAdmin', db: 'glosan' }] });
db.createUser({ user: 'glosan-ro', pwd: e.MONGO_RO_PASSWORD, roles: [{ role: 'read', db: 'glosan' }] });
EOF
```

`backup.env` then names the backup user:

```bash
MONGO_USER="glosan-backup"
MONGO_PASSWORD="<the backup password>"
MONGO_AUTH_DB="admin"
```

### Looking things up by hand

```bash
docker exec -it glosan-mongo mongosh -u glosan-ro --authenticationDatabase admin glosan
```

mongosh asks for the password, so it stays out of the shell history. A bare
`docker exec glosan-mongo mongosh` still connects, but can read nothing.

### A lost password

Any user's password can be set again as `glosan-root`
(`db.getSiblingDB('admin').changeUserPassword(...)`). If the root password is
lost too, remove `--auth` from `docker-compose.prod.yml` for a moment, recreate
the `mongo` container, change the password, and put `--auth` back: the database
is on an internal network, so for those minutes only the backend can reach it.

## Restoring

```bash
cd ~/apps/glosan/scripts/backup
./restore.sh            # latest snapshot
./restore.sh 4b37e685   # a specific one — see `restic snapshots`
```

It asks for confirmation, drops the whole `glosan` database, then runs
`mongorestore`. Dropping first matters: `mongorestore --drop` only replaces the
collections that are in the archive, so collections added by a later release
(e.g. `studytests`) would otherwise survive and point at data that is gone.

### Restore drill

An untested backup is not a backup — the failure modes (wrong database name, a
password nobody wrote down, an `authorized_keys` entry that was rotated away)
only surface when you try. `drill.sh` tries without touching production:

```bash
cd ~/apps/glosan/scripts/backup
./drill.sh              # latest snapshot (or pass an id)
```

It restores the snapshot into a throwaway `mongo` container (same image, no
network, 512 MB cap), lists every collection's documents/indexes next to the
live database's (read-only), fails if the backup has no users, and removes
everything it created — including the container's volumes, which hold a full
copy of the database (the image declares `VOLUME /data/db`, so `docker rm`
needs `-v`). Differences are expected — they are what changed after
the snapshot was taken, including collections and indexes from later releases.
Run it monthly and after any change to the backup setup.

## The copy on the VM

The VM runs its own copy of these scripts in `~/apps/glosan/scripts/backup` —
that directory is not a git checkout. After changing a script here, copy it
there (`scp scripts/backup/<file> johan@<vm>:apps/glosan/scripts/backup/`)
and `chmod +x` it.

## Monitoring

`HEALTHCHECK_URL` and `HEALTHCHECK_CHECK_URL` in `backup.env` take a
dead-man's-switch URL (healthchecks.io or similar). The scripts ping it on
success and `<URL>/fail` on failure, so a backup that stops running raises an
alarm instead of being discovered during an incident.

This matters more than it looks. In August 2026 Glosan was down for three
weeks because the disk filled up and MongoDB crashed — nobody noticed, because
the only monitoring watched the front page, which nginx kept serving happily
without a backend. Whatever watches the backups should also watch
`/api/health`, not `/`.

`.github/workflows/uptime.yml` tries to do that from the outside: four times
an hour a GitHub-hosted runner fetches `https://glosan.app/api/health` (three
tries, half a minute apart, so a deploy restart doesn't count) and fails
unless it says `ok` with MongoDB `connected`. GitHub mails a failed scheduled
run to whoever last changed the schedule — keep Actions notifications on.
GitHub pauses schedules in public repos after 60 days without activity;
re-enable it under Actions if that happens.

**It is best effort, not a monitor.** GitHub starts scheduled runs when it has
capacity: Cellarion's weekly 06:17 check started between 07:16 and 13:57 in
August–September 2026, and runs of a frequent schedule are dropped — on
2026-09-30 this one had not run once in three hours. For real alerting, point
an external monitor (UptimeRobot, Better Stack or similar) at
`https://glosan.app/api/health` with the keyword `connected`, and put
healthchecks.io ping URLs in `backup.env` (above).

The backend watches the disk itself too: once an hour
`backend/src/services/maintenance.js` reads the host disk (the container's
root filesystem is the host's) and mails every admin account through Resend
when it is fuller than `DISK_ALERT_PERCENT` (default 85) — at most once a day
while it stays full. It needs `RESEND_API_KEY`; without it the warning only
goes to the backend log.

## Off-provider copy

`B2_RESTIC_REPOSITORY` and the `B2_*` credentials enable a second copy to
Backblaze B2 after each run. It is off by default. Turn it on if losing the
whole Hetzner account is a risk worth insuring against — the Storage Box and
both VMs live in the same account today.
