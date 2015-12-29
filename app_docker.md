# Docker

# PostgreSQL
Container: https://hub.docker.com/_/postgres/

## Persistence with dump on host volume:
- Start: `docker run --volume <host_dir>:<container_dir> --name some-postgres -e POSTGRES_PASSWORD=mypassword -d postgres`

- Backup: `docker exec some-postgres /bin/sh -c 'pg_dumpall --username=postgres | gzip > <host_dir>/pg_dumpall.sql.gz'`

- Restore: `docker exec some-postgres /bin/sh -c 'gunzip -c <host_dir>/pg_dumpall.sql.gz | psql --username=postgres'`