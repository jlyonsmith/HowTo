Restic is a free, modern and easy to use Linux backup tool.  Use as an alternative to [[Duplicity]].
## Installation

```sh
apt install restic
```

> [!warning] Distro packages can be old
> Ubuntu 24.04 ships restic 0.16.4, which lacks `--stdin-from-command` (needed for the [[#PostgreSQL Backup]] approach below; added in 0.17.0).  Ubuntu's package also disables `restic self-update`.  If you need a newer version, install the official binary instead.

To install the official binary (check [releases](https://github.com/restic/restic/releases) for the latest version):

```bash
V=0.20.0
cd $(mktemp -d)
curl -fsSLO https://github.com/restic/restic/releases/download/v$V/restic_${V}_linux_amd64.bz2
curl -fsSLO https://github.com/restic/restic/releases/download/v$V/SHA256SUMS
grep " restic_${V}_linux_amd64.bz2\$" SHA256SUMS | sha256sum -c -
bunzip2 restic_${V}_linux_amd64.bz2
sudo apt remove -y restic   # avoid two versions on the PATH
sudo install -m 755 -o root -g root restic_${V}_linux_amd64 /usr/local/bin/restic
restic version
```

Upgrade later with `sudo restic self-update`.
## Configuration

### S3 Bucket

First, configure an S3 bucket, create a backup user and get the access & secret access keys.

1. Create a general purpose bucket, account regional, no versioning, ACL's or encryption needed
2. Create a backup user and give them the inline policy below
3. Add AWS credentials for the user and export them to a `.csv`

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ListObjectsInBucket",
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::your-backup-bucket"
            ]
        },
        {
            "Sid": "AllObjectActions",
            "Effect": "Allow",
            "Action": "s3:*Object",
            "Resource": [
                "arn:aws:s3:::your-backup-bucket/*"
            ]
        }
    ]
}
```

### Configure Files to Backup

Create a file `~/.config/files-to-backup` containing what you want to back up, e.g.:

```txt
/etc/gitea/app.ini
/var/lib/gitea/custom
/var/lib/gitea/data
/var/lib/gitea/log
/home/git/gitea-repositories
```

### Configure Restic Environment

Create a file `~/.config/restic-backup.conf` with the desired backup schedule and other information:

```conf
RETENTION_DAYS=7
RETENTION_WEEKS=4
RETENTION_MONTHS=6
RETENTION_YEARS=3
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
RESTIC_REPOSITORY=s3:s3.us-west-2.amazonaws.com/your-backup-bucket
RESTIC_PASSWORD=...
```

Generate a `RESTIC_PASSWORD` with your favorite password generator (e.g. `openssl rand -base64 33`) and paste in the AWS access key information, and the correct region and bucket name for `your-backup-bucket`.  Note the variable must be `AWS_ACCESS_KEY_ID` (not `AWS_ACCESS_KEY`) or restic won't find it.  Make the file readable only by its owner with `chmod 600`.

> [!important] Save the `RESTIC_PASSWORD` in a password manager.  Without it the backups cannot be restored.

### Initialize the Repo on S3

Run `export $(grep -v '^#' .config/restic-backup.conf | xargs)` in your shell to get the needed environment variables, then run:

```bash
restic init
```

This will initialize the repository for use.

### Do a Test Backup

Do a test backup with 

```
restic backup --verbose --one-file-system --files-from /home/git/.config/files-to-backup
```

 Then do a `restic snapshots` and ensure your backup looks correct (don't forget to set the necessary environment variables as mentioned above.)

## Configure for Specific User

This section assumes you want to configure Restic for a specific user, not the entire system. In our example a user called `git`.

While running as `root` become the `git` user, e..g. `sudo su git`.

Then, ensure that you have the required variables to run `systemctl --user`.  Add the following to `.bashrc`:

```bash
export XDG_RUNTIME_DIR="/run/user/$UID"
export DBUS_SESSION_BUS_ADDRESS="unix:path=${XDG_RUNTIME_DIR}/bus"
```

### Create a Backup Service and Timer

Create a file `~/.config/systemd/user/restic-backup.service` with:

```conf
[Unit]
Description=Restic backup service

[Service]
Type=oneshot
ExecStart=restic backup --verbose --one-file-system --tag systemd.timer --files-from /home/git/.config/files-to-backup
ExecStartPost=restic forget --verbose --tag systemd.timer --group-by "paths,tags" --keep-daily $RETENTION_DAYS --keep-weekly $RETENTION_WEEKS --keep-monthly $RETENTION_MONTHS --keep-yearly $RETENTION_YEARS
WorkingDirectory=/home/git
EnvironmentFile=/home/git/.config/restic-backup.conf
```

 Test with `systemctl --user daemon-reload` then `systemctl --user start restic-backup.service`.  If a problem is reported set `StandardOutput=file:/home/git/restic-backup.out` and `StandardError=file:/home/git/restic-backup.err` and see what the output and errors are.  You can also try `ExecStart=/bin/bash -c 'env'` to see what the environment is set too.

Now create a timer to start the service:

```conf
[Unit]
Description=Daily Restic backup

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
```

Enable the timer with `systemctl --user enable restic-backup.timer`.

Check with `systemctl --user list-timers`.

### Create a Prune Service and Timer

Add a separate pruning service that runs less frequently.  Add a file `~/.config/systemd/user/restic-prune.service`:

```conf
[Unit]
Description=Restic backup service (data pruning)

[Service]
Type=oneshot
ExecStart=restic prune
EnvironmentFile=/home/git/.config/restic-backup.conf
```

Again, `deaemon-reload` and `start`, then debug if needed.

Add a `~/.config/systemd/user/restic-prune.timer`:

```conf
[Unit]
Description=Prune data from the restic repository monthly

[Timer]
OnCalendar=monthly
Persistent=true

[Install]
WantedBy=timers.target
```

Enable the time with `systemctl --user enable restic-prune.timer`.

Check with `systemctl --user list-timers`.

## Debugging

To read Restic environment into the local shell for testing in `bash`:

```bash
set -a
. ./.config/restic-backup.conf
set +a
```

and in `fish`:

```fish
function envsource
    for line in (cat $argv | grep -v '^#' | grep -v '^\s*$')
        set item (string split -m 1 '=' $line)
        set -gx $item[1] $item[2]
    end
end
```

then:

```fish
envsource .env
```

## Configuring for System Backups

Systems backups will run as `root` and follow the exact same steps as above, only you don't need to add `--user` to the `systemctl` commands,  `.timer` and `.service` files will go in the `/etc/systemd/system/` directory, and configuration files will go under `/root` or wherever the `root` users home directory is.

System services run without `$HOME` set, so restic fails with `unable to locate cache directory: neither $XDG_CACHE_HOME nor $HOME are defined`.  Add these lines to the `[Service]` section of **both** the backup and prune services so systemd creates and manages `/var/cache/restic`:

```conf
CacheDirectory=restic
Environment=RESTIC_CACHE_DIR=/var/cache/restic
```

Also add `Wants=network-online.target` and `After=network-online.target` to the `[Unit]` section so the job doesn't start before the network is up.

To run a specific time of day instead of midnight, use e.g. `OnCalendar=*-*-* 02:00:00` in the timer (system local time).  Validate unit files with `systemd-analyze verify /etc/systemd/system/restic-*`.

When running restic by hand as `root`, also `export RESTIC_CACHE_DIR=/var/cache/restic` so you share the service's cache.

## PostgreSQL Backup

### Recommended Approach: Stream Directly to Restic

Restic can read directly from standard input, allowing you to stream your database dump straight to S3 without writing a temporary file to your local disk.

Using the `--stdin-from-command` flag is the safest method because restic checks the exit code of `pg_dump`. If the dump fails, Restic will abort rather than saving an empty or broken snapshot.  This flag requires **restic 0.17.0 or later** (see [[#Installation]]).

#### Create a Read-Only Backup Role

Rather than running `pg_dump` as the `postgres` superuser, create a login role with only the built-in `pg_read_all_data` role (PostgreSQL 14+).  Name it after the OS user that runs the backup (`root` for system backups) and the default `local all all peer` line in `pg_hba.conf` lets it connect over the Unix socket with no password:

```bash
sudo -u postgres psql -c "CREATE ROLE root LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE IN ROLE pg_read_all_data;"
```

If a database has had `CONNECT` revoked from `PUBLIC` you'll get `User does not have CONNECT privilege`; grant it explicitly:

```bash
sudo -u postgres psql -c "GRANT CONNECT ON DATABASE your_database_name TO root;"
```

Test with `sudo pg_dump -d your_database_name | head`.

> [!note] `pg_read_all_data` does not cover large objects or tables with row-level security.  Check with `SELECT count(*) FROM pg_largeobject_metadata;` and `SELECT relname FROM pg_class WHERE relrowsecurity;` in each database.  If either returns results, dump as `postgres` instead (e.g. `runuser -u postgres -- pg_dump ...`).

#### Back Up Each Database

Give each database its own `--stdin-filename` so snapshots can share one repository and still be told apart, and tag them so `restic forget` can apply retention per database:

```bash
restic backup --tag postgres --tag your_database_name \
  --stdin-from-command \
  --stdin-filename=your_database_name.sql \
  -- pg_dump --dbname=your_database_name
```

Also back up roles and other cluster-wide objects, since restoring a database needs its owner roles to exist first.  `--no-role-passwords` makes this work for a non-superuser:

```bash
restic backup --tag postgres --tag globals \
  --stdin-from-command \
  --stdin-filename=pg-globals.sql \
  -- pg_dumpall --globals-only --no-role-passwords
```

For a system service, use one `ExecStart=` line per command (`Type=oneshot` runs them in order and stops at the first failure), followed by:

```conf
ExecStartPost=restic forget --verbose --tag postgres --group-by host,paths --keep-daily $RETENTION_DAYS --keep-weekly $RETENTION_WEEKS --keep-monthly $RETENTION_MONTHS --keep-yearly $RETENTION_YEARS
```

> If you want to back up all databases and roles in one file, use `pg_dumpall` instead, but this needs superuser access and you can't restore a single database from it as easily.

#### Back Up Every Database Automatically

On a server that holds many databases, a script saves adding an `ExecStart=` line for each one.  It backs up the roles, then finds every database that accepts connections and backs each one up as its own snapshot, so new databases are picked up with no changes.  If a dump fails it carries on with the rest and exits with an error at the end.  Save it as `/usr/local/sbin/restic-pg-backup` and `chmod 755` it:

```bash
#!/bin/bash
# Back up PostgreSQL roles and every database to restic, one snapshot each.
# Run as root by restic-backup.service, with the environment from
# /root/.config/restic-backup.conf.  New databases are picked up automatically.
set -uo pipefail

failed=()

restic backup --tag postgres --tag globals \
  --stdin-from-command --stdin-filename=pg-globals.sql \
  -- pg_dumpall --globals-only --no-role-passwords || failed+=(globals)

mapfile -t databases < <(psql -d postgres -AtX -c \
  "SELECT datname FROM pg_database WHERE datallowconn AND NOT datistemplate ORDER BY 1")
[ ${#databases[@]} -gt 0 ] || { echo "No databases found" >&2; exit 1; }

for db in "${databases[@]}"; do
  restic backup --tag postgres --tag "$db" \
    --stdin-from-command --stdin-filename="$db.sql" \
    -- pg_dump --dbname="$db" || failed+=("$db")
done

if [ ${#failed[@]} -gt 0 ]; then
  echo "Backup failed for: ${failed[*]}" >&2
  exit 1
fi
```

New databases are reachable by the backup role, because `CONNECT` is granted to `PUBLIC` by default.  Check what the script will dump, without touching the repository, with `sudo -i` then `for db in $(psql -d postgres -AtX -c "SELECT datname FROM pg_database WHERE datallowconn AND NOT datistemplate"); do echo "$db: $(pg_dump -d $db | wc -c) bytes"; done`.

Then `/etc/systemd/system/restic-backup.service` is:

```conf
[Unit]
Description=Restic backup of PostgreSQL databases
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/restic-pg-backup
ExecStartPost=restic forget --verbose --tag postgres --group-by host,paths --keep-daily $RETENTION_DAYS --keep-weekly $RETENTION_WEEKS --keep-monthly $RETENTION_MONTHS --keep-yearly $RETENTION_YEARS
EnvironmentFile=/root/.config/restic-backup.conf
CacheDirectory=restic
Environment=RESTIC_CACHE_DIR=/var/cache/restic
```

Use the timer and the prune service from [[#Configure for Specific User]] with the changes in [[#Configuring for System Backups]].  Grouping by `host,paths` keeps the retention for each database separate, because each one has its own `--stdin-filename`.

> [!note] `--no-role-passwords` leaves role passwords out of `pg-globals.sql`.  After restoring the roles, set each application role's password again, e.g. from the application's config file.

> [!tip] One bucket can hold several repositories.  Give each host its own path, e.g. `RESTIC_REPOSITORY=s3:s3.us-west-2.amazonaws.com/your-backup-bucket/postgres`, so the database server and the application servers back up separately.

#### Restore a Database

```bash
sudo bash -c 'set -a; . /root/.config/restic-backup.conf; set +a; export RESTIC_CACHE_DIR=/var/cache/restic; restic dump latest /your_database_name.sql --tag your_database_name' > your_database_name.sql
```

Restore `pg-globals.sql` first if the roles don't exist, then create the database with the right owner and load the dump with `psql -d your_database_name -f your_database_name.sql`.

### Alternative: Dump to Disk First (For Large Databases)

If you have a large database, plain-text SQL dumps streamed via `stdin` can be slow to restore. In that case, dump to a local staging directory using PostgreSQL's custom (`-Fc`) or directory format—which supports compression and parallel restores—and then back up that file with restic before deleting it locally: 

```bash
pg_dump -U postgres -Fc your_database_name -f /tmp/db.dump
restic backup /tmp/db.dump --tag postgresql
rm -f /tmp/db.dump
```

### Key Best Practices

- **Do not pre-compress:** If you use `pg_dump` with compression enabled, it changes the binary output significantly between runs, which breaks restic's deduplication. Leave compression off in `pg_dump` (`-Z 0`) and let restic handle compression and deduplication natively.
- **Automate retention:** Restic keeps snapshots forever unless told otherwise. Pair your backup script with a cleanup command, e.g., `restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune`. 
## References

- [Restic Documentation](https://restic.readthedocs.io/en/stable/index.html)
- [Automate backups with restic and systemd - Fedora Magazine](https://fedoramagazine.org/automate-backups-with-restic-and-systemd/)
- [sudo - Managing another user's systemd units - Unix & Linux Stack Exchange](https://unix.stackexchange.com/questions/245768/managing-another-users-systemd-units/245866#245866)
- [systemd.exec](https://www.freedesktop.org/software/systemd/man/systemd.exec.html)
- [systemd user services - unixsysadmin.com](https://www.unixsysadmin.com/systemd-user-services/)
