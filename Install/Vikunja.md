# Install Vikunja

## Summary

[Vikunja](https://vikunja.io) is a free task and project management system. It ships as one Go binary with both the API and the web frontend. These steps run it on an Ubuntu 26.04 LXC container on `gs-2`, as the `vikunja` user. Its database is on the separate `postgres` container, with ParadeDB full text search that ignores accents. Caddy on `proxy-1` publishes it at https://todo.escapegallery.net. It includes an MCP server for AI assistants.

| Piece      | Where                                                        |
| ---------- | ------------------------------------------------------------ |
| Vikunja    | `vikunja.hel1.mozayik.net:3456`, config `/etc/vikunja/config.yml`, data `/var/lib/vikunja` |
| PostgreSQL | `postgres.hel1.mozayik.net:5432`, database and role `vikunja` |
| Proxy      | Caddy on `proxy-1`, `/etc/caddy/Caddyfile`                   |
| MCP        | `https://todo.escapegallery.net/api/v2/mcp`                  |

## Step 1: Create the Containers

Create both containers with `ct-create.fish` in `~/projects/scripts/proxmox` on `gs-2`. It also installs the Starfish agent.

```sh
sudo ./ct-create.fish -g <host-group> ubuntu-26.04   # hostname: postgres
sudo ./ct-create.fish -g <host-group> ubuntu-26.04   # hostname: vikunja
```

> Each hostname must be unique. If an old container with the same name still has a DHCP lease, `vikunja.hel1.mozayik.net` keeps resolving to it. Check it with `getent hosts vikunja.hel1.mozayik.net` on `gs-2`.

## Step 2: Set Up PostgreSQL

On `postgres`, install PostgreSQL and ParadeDB `pg_search` as described in [[PostgreSQL]]. That covers remote access from the private network and `shared_preload_libraries = 'pg_search'`. Then create the role, the database and the extensions. Vikunja detects `pg_search` and `unaccent` when it starts.

```sh
sudo -u postgres createuser --pwprompt vikunja
sudo -u postgres createdb -O vikunja vikunja
sudo -u postgres psql -d vikunja -c 'CREATE EXTENSION IF NOT EXISTS pg_search; CREATE EXTENSION IF NOT EXISTS unaccent;'
```

The extensions must be created by the superuser, so do it here; the `vikunja` role cannot.

## Step 3: Install the Package

On `vikunja`, install the `.deb` from the [download page](https://dl.vikunja.io/vikunja/). For amd64 it is named `x86_64`:

```sh
VERSION=v2.9.1
curl -fsSLO https://dl.vikunja.io/vikunja/$VERSION/vikunja-$VERSION-x86_64.deb
sudo apt install -y ./vikunja-$VERSION-x86_64.deb
rm vikunja-$VERSION-x86_64.deb
```

The package installs:

- the binary as `/usr/local/bin/vikunja`
- a hardened `vikunja.service` unit, enabled but not started
- `/etc/vikunja/config.yml`, which is the full commented sample with a generated `service.secret`

> The package unit runs Vikunja as root in `/opt/vikunja`. Step 5 changes that.

## Step 4: Configure

Keep the sample for reference and write a short config. Copy the generated secret into it: the secret signs login tokens, and it must stay the same across restarts.

```sh
cd /etc/vikunja
sudo cp -p config.yml config.yml.sample
sudo grep '^  secret:' config.yml.sample
sudo nano config.yml
```

```yaml
# Vikunja configuration.  Every option, with its default, is described in
# config.yml.sample beside this file and at https://vikunja.io/docs/config-options
service:
  secret: "<the secret from config.yml.sample>"
  interface: ":3456"
  publicurl: "https://todo.escapegallery.net"
  rootpath: "/var/lib/vikunja"
  # Accounts are created with: vikunja user create
  enableregistration: false
  # Caddy on proxy-1 forwards the client address in X-Forwarded-For
  ipextractionmethod: "xff"
  trustedproxies: "10.10.0.0/16,fc00::/64"

database:
  type: "postgres"
  host: "postgres.hel1.mozayik.net"
  user: "vikunja"
  password: "<the vikunja role's password>"
  database: "vikunja"
  sslmode: "require"

files:
  basepath: "/var/lib/vikunja/files"

log:
  standard: "stdout"
  level: "INFO"
```

The config holds the database password, so only the `vikunja` user may read it. The user is created in Step 5, so set the permissions after that step.

Email is not configured, so there are no password reset or reminder emails. To add it, see `mailer:` in `config.yml.sample`.

## Step 5: Run as an Unprivileged User

Create the user and add a systemd drop-in that runs the service as it, with its data in `/var/lib/vikunja`:

```sh
sudo useradd --system --home-dir /var/lib/vikunja --no-create-home --shell /usr/sbin/nologin vikunja
sudo chown root:vikunja /etc/vikunja/config.yml
sudo chmod 640 /etc/vikunja/config.yml
sudo mkdir -p /etc/systemd/system/vikunja.service.d
sudo tee /etc/systemd/system/vikunja.service.d/local.conf <<'EOF'
# Run as an unprivileged user with its data in /var/lib/vikunja
[Unit]
After=network-online.target
Wants=network-online.target

[Service]
User=vikunja
Group=vikunja
StateDirectory=vikunja vikunja/files
StateDirectoryMode=0750
WorkingDirectory=/var/lib/vikunja
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
EOF
sudo systemctl daemon-reload
sudo systemctl restart vikunja
```

Vikunja runs its database migrations on the first start. Check the log:

```sh
journalctl -u vikunja -n 30 --no-pager
```

It should show `unaccent extension detected, search is accent-insensitive` and `HTTP server listening on :3456`. Then run the built-in checks, which cover the config, the database, ParadeDB and the files directory:

```sh
cd /var/lib/vikunja && sudo -u vikunja vikunja doctor
```

## Step 6: Accent-Insensitive Full Text Search

With `pg_search` installed, Vikunja uses ParadeDB BM25 search with fuzzy matching (see [ParadeDB](https://vikunja.io/docs/paradedb/)). It creates the indexes itself the first time it starts. Those indexes do not fold accents, though: `cafe` finds `Café` only because the fuzzy match allows one edit, and `resume` does not find `Résumé`. `unaccent` covers only the search that runs when ParadeDB is not installed.

The fix is to rebuild Vikunja's four indexes with the same definitions plus ParadeDB's `ascii_folding`. Vikunja only runs `CREATE INDEX IF NOT EXISTS`, so it keeps them. Searches use the index's tokenizer for the query as well, so `résumé`, `resume` and `RESUME` all match. Words shorter than three letters are matched by a regex instead, and those still depend on accents.

On `postgres`, save this as `/root/vikunja-paradedb-ascii-folding.sql`. The definitions are taken from `CreateParadeDBIndexes` in Vikunja's `pkg/db/db.go` (v2.9.1):

```sql
-- Rebuild the bm25 indexes Vikunja creates (pkg/db/db.go, CreateParadeDBIndexes,
-- v2.9.1) with ASCII folding, so "resume" also finds "Résumé".  Vikunja only
-- runs CREATE INDEX IF NOT EXISTS, so it keeps these.  Run again after a
-- Vikunja upgrade changes its index definitions.
--   sudo -u postgres psql -d vikunja < /root/vikunja-paradedb-ascii-folding.sql
BEGIN;
DROP INDEX IF EXISTS idx_tasks_paradedb, idx_projects_paradedb,
    idx_time_entries_paradedb, idx_labels_paradedb;

CREATE INDEX idx_tasks_paradedb ON tasks USING bm25 (id, title, description, project_id, done)
WITH (key_field='id',
    text_fields='{
        "title": {"fast": true, "record": "freq", "tokenizer": {"type": "default", "ascii_folding": true}},
        "description": {"fast": true, "record": "freq", "tokenizer": {"type": "default", "ascii_folding": true}}
    }',
    numeric_fields='{"project_id": {"fast": true}}',
    boolean_fields='{"done": {"fast": true}}');

CREATE INDEX idx_projects_paradedb ON projects USING bm25 (id, title, description, identifier)
WITH (key_field='id',
    text_fields='{
        "title": {"fast": true, "record": "freq", "tokenizer": {"type": "default", "ascii_folding": true}},
        "description": {"fast": true, "record": "freq", "tokenizer": {"type": "default", "ascii_folding": true}},
        "identifier": {"fast": true, "record": "freq", "tokenizer": {"type": "default", "ascii_folding": true}}
    }');

CREATE INDEX idx_time_entries_paradedb ON time_entries USING bm25 (id, comment)
WITH (key_field='id',
    text_fields='{
        "comment": {"fast": true, "record": "freq", "tokenizer": {"type": "default", "ascii_folding": true}}
    }');

CREATE INDEX idx_labels_paradedb ON labels USING bm25 (id, title, description)
WITH (key_field='id',
    text_fields='{
        "title": {"fast": true, "record": "freq", "tokenizer": {"type": "default", "ascii_folding": true}},
        "description": {"fast": true, "record": "freq", "tokenizer": {"type": "default", "ascii_folding": true}}
    }');
COMMIT;
```

Run it after Vikunja has started once, so the tables exist:

```sh
sudo -u postgres psql -v ON_ERROR_STOP=1 -d vikunja < /root/vikunja-paradedb-ascii-folding.sql
```

ParadeDB prints warnings that `USING bm25` and `text_fields` are its deprecated V1 syntax. That is expected: it is the syntax Vikunja uses. Read the script from standard input as shown; `psql -f` running as `postgres` cannot open a file in `/root`. To check the result, this should print 4:

```sh
sudo -u postgres psql -d vikunja -Atc "select count(*) from pg_indexes where indexname like 'idx_%_paradedb' and indexdef ~ 'ascii_folding'"
```

> After upgrading Vikunja, compare `CreateParadeDBIndexes` in the new release with the script. If the definitions changed, update the script and run it again.

## Step 7: Create the First Account

Registration is off, so create accounts from the command line, then change the password under Settings after logging in:

```sh
cd /var/lib/vikunja
sudo -u vikunja vikunja user create -u <username> -e <email>
```

It prompts for the password if `-p` is not given.

## Step 8: Publish Through Caddy

Point the domain's A record at `proxy-1` (`95.216.238.184`). Then add a site to `/etc/caddy/Caddyfile` on `proxy-1`. `flush_interval -1` sends streamed responses straight through, which the MCP endpoint needs.

```
todo.escapegallery.net {
	encode zstd gzip
	# flush_interval -1 streams responses as they come, for the MCP endpoint
	# at /api/v2/mcp (Streamable HTTP) and event streams
	reverse_proxy vikunja.hel1.mozayik.net:3456 {
		flush_interval -1
	}
}
```

```sh
sudo cp -p /etc/caddy/Caddyfile /etc/caddy/Caddyfile.bak-$(date +%Y%m%d)
caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
sudo systemctl reload caddy
```

Caddy gets the Let's Encrypt certificate when it reloads. Check it with `curl -s https://todo.escapegallery.net/api/v1/info`, which reports the version and the frontend URL.

## Step 9: MCP Server

The [MCP server](https://vikunja.io/help/mcp) is built into Vikunja (2.7.0 and later) at `/api/v2/mcp`, and it needs no configuration. Clients authenticate with an API token that has MCP access:

1. In Vikunja, go to Settings → MCP and create a token. The presets are "Read only", "Typed tools read + write" (the default) and "Full access". Choose an expiry. The token is shown only once.
2. Add it to Claude Code:

    ```sh
    claude mcp add --transport http --header 'Authorization: Bearer YOUR_TOKEN' vikunja 'https://todo.escapegallery.net/api/v2/mcp'
    ```

3. In a Claude Code session, run `/mcp` to check the connection.

To revoke access, delete the token in Settings → MCP. A request without a valid token gets `401`.

## Upgrading

Download the new `.deb` and install it as in Step 3. The drop-in, the config and the data are kept. Then check Step 6.

```sh
sudo systemctl restart vikunja
cd /var/lib/vikunja && sudo -u vikunja vikunja doctor
```

## References

- [Vikunja: installing](https://vikunja.io/docs/installing/)
- [Vikunja: config options](https://vikunja.io/docs/config-options)
- [Vikunja: ParadeDB](https://vikunja.io/docs/paradedb/)
- [Vikunja: MCP](https://vikunja.io/help/mcp)
- [ParadeDB: ASCII folding](https://www.paradedb.com/docs/reference/token-filters/ascii-folding)
