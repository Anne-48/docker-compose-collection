# mariadb_phpmyadmin

MariaDB + phpMyAdmin with data persistence

> **Note:** intended for personal and local use only

## Requirements

- Docker
- Docker Compose
- Compatible with MariaDB 11+

## What's included

- **mariadb** - MariaDB database, with healthcheck. Version `11`
- **phpmyadmin** - phpMyAdmin web UI, runs after mariadb healthcheck. Latest version

## Variables

All variables goes in the `.env` file, copied from `.env.example`<br>
`docker-compose.yml` has no default values, so the `.env` file is required

| Variable          | Default          | Description                                     |
| ----------------- | ---------------- | ----------------------------------------------- |
| `BIND_IP`         | `127.0.0.1`      | Who can reach the ports (see below)             |
| `MARIA_PASSWORD`  | `admin123`       | MariaDB root password                           |
| `MARIA_DB`        | `dbLocal`        | Database created on first start                 |
| `MARIA_DATA`      | `./data/mariadb` | Folder on your machine where MariaDB data lives |
| `MARIA_PORT`      | `3306`           | MariaDB port on your machine                    |
| `PHPMYADMIN_PORT` | `8082`           | phpMyAdmin port on your machine                 |

Ports are only reachable from your own machine (`127.0.0.1`) by default<br>
To reach them from other devices on your network, set `BIND_IP=0.0.0.0` (change the default password first)

> Only the port and the path on your machine change, the ones inside the container stay the same

## Data persistence

MariaDB data is stored on your machine, in the folder set by `MARIA_DATA`, so it is kept when the containers are removed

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

5. Access phpMyAdmin at [http://localhost:8082](http://localhost:8082) <br>Log in with the root user (always named `root`) and the password set in `MARIA_PASSWORD`<br><br>
6. Stop:

```bash
   docker compose down
```

7. Stop and wipe data:

```bash
   docker compose down -v
```

## Permissions

If you hit permission errors on the local data folder:<br>
Run this on your host machine from the same folder as `docker-compose.yml`:

```bash
sh -c "chown -R 999:999 ./data/mariadb"
```

(`999:999` is the UID:GID the `mysql` user runs as inside the `mariadb` image on docker)

## Author

Anne S. Pinheiro Lima&nbsp;
[Portfolio](https://anne48.dev/rm) · [LinkedIn](https://www.linkedin.com/in/anne-s-pinheiro-lima-16a607424/)
