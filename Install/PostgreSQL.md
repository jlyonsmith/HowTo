# Install PostgreSQL

```sh
sudo apt update
sudo apt install postgresql
```

The package creates the `main` cluster and starts and enables the `postgresql@<version>-main` service, so there is nothing to start by hand. On Ubuntu 26.04 this installs PostgreSQL 18. There is no separate `postgresql-contrib` package any more (it has no installation candidate); the contrib extensions, such as `unaccent`, ship in `postgresql-18`.

Configuration is in `/etc/postgresql/<version>/main`. Put local settings in a file in its `conf.d/` directory rather than editing `postgresql.conf`.

## Testing

> Default installation uses *peer authentication* where Postgres roles are associated with Unix users if they exist. With this authentication mode, Postgres looks for a database with the name of the role that is currently logged in.

```sh
sudo -i -u postgres
psql
```

Hit `\q` to exit the `psql` shell.

Or you can just do, `sudo -u postgres psql`.

## Creating Databases

```sh
sudo -u postgres createdb myapp
```

## Creating New Roles

```sh
sudo -u postgres createuser --interactive
```

Then, if you add a new Linux user with `sudo adduser myapp`, you can do:

```sh
sudo -i -u myapp
psql
```

And the default database will be `myapp`.

## Roles for Applications on Other Hosts

An application connecting over the network logs in with a password rather than peer authentication. Create the role and a database it owns:

```sh
sudo -u postgres createuser --pwprompt myapp
sudo -u postgres createdb -O myapp myapp
```

## Remote Access on a Private Network

By default PostgreSQL only listens on `localhost`. To reach it from other containers on the `gs-2` private network (`vmbr1`: `10.10.0.0/16` and `fc00::/64`), make it listen on all addresses. That is safe only because the container has no public interface; `pg_hba.conf` decides who may connect.

```sh
sudo tee /etc/postgresql/18/main/conf.d/10-local.conf <<'EOF'
# Reachable only on the private vmbr1 network; access is limited in pg_hba.conf
listen_addresses = '*'
EOF
```

Then allow password logins from the private network only, IPv4 and IPv6, at the end of `/etc/postgresql/18/main/pg_hba.conf`. Allow IPv6 too, because the `hel1.mozayik.net` names resolve to `fc00::` addresses first:

```
# Private network on gs-2 (vmbr1), IPv4 and IPv6
host    all             all             10.10.0.0/16            scram-sha-256
host    all             all             fc00::/64               scram-sha-256
```

```sh
sudo systemctl restart postgresql@18-main
ss -ltn | grep 5432
```

SSL is on by default with the package's self-signed certificate, so clients can use `sslmode=require`. Test from another container with `psql "host=postgres.hel1.mozayik.net user=myapp dbname=myapp sslmode=require"`. Installing a client needs only `sudo apt install postgresql-client`.

## ParadeDB Full Text Search (pg_search)

[ParadeDB](https://www.paradedb.com/docs/operate/deploy/self-hosted/extension) adds BM25 full text search to the stock PostgreSQL. It has prebuilt packages for PostgreSQL 15+ on Ubuntu 24.04 (`noble`) and 26.04 (`resolute`). Pick the release from [GitHub](https://github.com/paradedb/paradedb/releases), and match the PostgreSQL major version and the Ubuntu codename:

```sh
curl -fsSL -o /tmp/pg_search.deb \
  https://github.com/paradedb/paradedb/releases/download/v0.28.4/postgresql-18-pg-search_0.28.4-1PARADEDB-resolute_amd64.deb
sudo apt install -y /tmp/pg_search.deb
rm /tmp/pg_search.deb
```

It must be preloaded. Add to `/etc/postgresql/18/main/conf.d/10-local.conf` and restart:

```
shared_preload_libraries = 'pg_search'
```

```sh
sudo systemctl restart postgresql@18-main
```

Then create the extension, as the superuser, in each database that uses it. Add `unaccent` too if the application uses it for accent-insensitive search:

```sh
sudo -u postgres psql -d myapp -c 'CREATE EXTENSION IF NOT EXISTS pg_search; CREATE EXTENSION IF NOT EXISTS unaccent;'
```

To make a BM25 index ignore accents, so that `resume` finds `Résumé`, give its text fields a tokenizer with `ascii_folding`. In the V1 `text_fields` syntax it is `"title": {"tokenizer": {"type": "default", "ascii_folding": true}}`; in the current syntax it is `(title::pdb.simple('ascii_folding=true'))`. See [ASCII folding](https://www.paradedb.com/docs/reference/token-filters/ascii-folding).

## References

- [How To Install and Use PostgreSQL on Ubuntu 20.04  | DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-20-04)
- [ParadeDB: install as a PostgreSQL extension](https://www.paradedb.com/docs/operate/deploy/self-hosted/extension)