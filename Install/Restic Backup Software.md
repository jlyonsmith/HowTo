Restic is a free, modern and easy to use Linux backup tool.  Use as an alternative to [[Duplicity]].
## Installation

```sh
apt install restic
```
## Configuration

### S3 Bucket

First, configure an S3 bucket, create a backup user and get the access & secret access keys.

1. Create the bucket, no versioning, ACL's or encryption needed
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
AWS_ACCESS_KEY=...
AWS_SECRET_ACCESS_KEY=...
RESTIC_REPOSITORY=s3:s3.us-west-2.amazonaws.com/your-backup-bucket
RESTIC_PASSWORD=...
```

Generate a `RESTIC_PASSWORD` with your favorite password generator and paste in the AWS access key information, and the correct bucket name for `your-backup-bucket`.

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
EnvironmentFile=/home/git/.config/restic-environment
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
EnvironmentFile=/home/git/.config/restic-environment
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

## PostgreSQL Backup

### Recommended Approach: Stream Directly to Restic

Restic can read directly from standard input, allowing you to stream your database dump straight to S3 without writing a temporary file to your local disk.

Using the `--stdin-from-command` flag is the safest method because restic checks the exit code of `pg_dump`. If the dump fails, Restic will abort rather than saving an empty or broken snapshot: 

```bash
export RESTIC_REPOSITORY="s3:https://amazonaws.com"
export RESTIC_PASSWORD="your-encryption-password"
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"

restic backup \
  --stdin-from-command \
  --stdin-filename=postgres_backup.sql \
  -- pg_dump -U postgres your_database_name
```

> If you want to back up all databases and roles at once, replace `pg_dump -U postgres your_database_name` with `pg_dumpall -U postgres`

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
