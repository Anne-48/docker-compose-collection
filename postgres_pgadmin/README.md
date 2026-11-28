# postgres_pgadmin

PostgreSQL + pgAdmin4<br>
Pre-configured with pgAdmin connected to Postgres server with data persistence

> **Note:** intended for personal and local use only

## Requirements

- Docker
- Docker Compose
- Compatible with Postgres 18+

## What's included

- **postgres** - Postgres database, with healthcheck. Version `18`
- **pgadmin4** - pgAdmin web UI, auto-connected to the `postgres`, runs after postgres healthcheck. Latest version

## Variables

All variables go in the `.env` file, copied from `.env.example`<br>
`docker-compose.yml` has no default values, so the `.env` file is required

| Variable                   | Default             | Description                                      |
| -------------------------- | ------------------- | ------------------------------------------------ |
| `BIND_IP`                  | `127.0.0.1`         | Who can reach the ports (see below)              |
| `POSTGRES_USER`            | `postgres`          | Postgres root user                               |
| `POSTGRES_PASSWORD`        | `admin123`          | Postgres password                                |
| `POSTGRES_DB`              | `dbLocal`           | Database created on first start                  |
| `POSTGRES_DATA`            | `./data/postgresql` | Folder on your machine where Postgres data lives |
| `POSTGRES_PORT`            | `5432`              | Postgres port on your machine                    |
| `PGADMIN_DEFAULT_EMAIL`    | `admin@admin.com`   | pgAdmin login email                              |
| `PGADMIN_DEFAULT_PASSWORD` | `admin123`          | pgAdmin login password                           |
| `PGADMIN_DATA`             | `./data/pgadmin`    | Folder on your machine where pgAdmin data lives  |
| `PGADMIN_PORT`             | `8080`              | pgAdmin port on your machine                     |

Ports are only reachable from your own machine (`127.0.0.1`) by default<br>
To reach them from other devices on your network, set `BIND_IP=0.0.0.0` (change the default passwords first)

`POSTGRES_USER` and `POSTGRES_DB` also feed the pgAdmin server config (`pgadmin4-server-config` block at the bottom of `docker-compose.yml`), so there is nothing else to update when you change them

> Example changing Postgres host port (`<new_port>` is a placeholder): `POSTGRES_PORT=<new_port>`<br>
> Example changing the data path (`./your/new/path` is a placeholder): `POSTGRES_DATA=./your/new/path`<br>
> Only the port and the path on your machine change, the ones inside the container stay the same

## Data persistence

Data is stored on your machine, in the folders set by `POSTGRES_DATA` and `PGADMIN_DATA`, so it is kept when the containers are removed

## Usage

1. Create a folder for your project and place `docker-compose.yml` and `.env.example` inside, open the terminal from the folder<br><br>
2. Create the `.env` file from the example (required) and change the values if needed:

```bash
   cp .env.example .env
```

3. Start the stack:

```bash
   docker compose up -d
```

4. Check status:

```bash
   docker compose ps
```

5. Access pgAdmin at [http://localhost:8080](http://localhost:8080) <br>Log in with `PGADMIN_DEFAULT_EMAIL` and `PGADMIN_DEFAULT_PASSWORD`, the Postgres server is already registered<br><br>
6. Stop:

```bash
   docker compose down
```

7. Stop and wipe data (deletes the `./data` folder, run it from the same folder as `docker-compose.yml`):

```bash
   docker compose down
   sudo rm -rf ./data
```

## Permissions

If you hit permission errors on the local data folders:<br>
Run this on your host machine from the same folder as `docker-compose.yml`:

```bash
sudo sh -c "chown -R 999:999 ./data/postgresql && chown -R 5050:5050 ./data/pgadmin"
```

(`999:999` and `5050:5050` are the UID:GID the `postgres` and `pgadmin4` images on docker)

## Using Podman

Replace `docker` with `podman` in the commands above, it needs a compose provider installed (`podman-compose` or `docker-compose`)

To start the stack:

```bash
cp .env.example .env
mkdir -p ./data/pgadmin
podman unshare chown -R 5050:5050 ./data/pgadmin
podman compose up -d
podman compose ps
```

To wipe the container and the data:

```bash
podman compose down
podman unshare rm -rf ./data
```

<br>If Podman cannot resolve the image name, add this line to `~/.config/containers/registries.conf` (create it if you don't have the path):

```toml
unqualified-search-registries = ["docker.io"]
```

Or write the full image name in `docker-compose.yml`, for example:

```yaml
services:
  postgres:
    image: docker.io/library/postgres:18
  pgadmin4:
    image: docker.io/dpage/pgadmin4
```

## Author

Anne S. Pinheiro Lima&nbsp;
[Portfolio](https://anne48.dev/rm) · [LinkedIn](https://www.linkedin.com/in/anne-s-pinheiro-lima-16a607424/)
