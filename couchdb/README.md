# couchdb

CouchDB<br>
Pre-configured as a single node, with the Fauxton web UI included<br>
With data persistence

> **Note:** this stack is a single node meant for local development only, it is not a production setup and does not run a CouchDB cluster

## Requirements

- Docker
- Docker Compose
- Compatible with CouchDB 3.x

## What's included

- **couchdb** - CouchDB document database (JSON over HTTP) with an admin user, with healthcheck. Version `3`. Runs as a single node: `single-node.ini` makes it create the system databases (`_users`, `_replicator`) by itself. Data is saved in `COUCHDB_DATA`. The Fauxton web UI is built in

## Variables

All variables go in the `.env` file, copied from `.env.example`<br>
`docker-compose.yml` has no default values, so the `.env` file is required

| Variable           | Default          | Description                         |
| ------------------ | ---------------- | ----------------------------------- |
| `BIND_IP`          | `127.0.0.1`      | Who can reach the ports (see below) |
| `COUCHDB_USER`     | `admin`          | Admin user                          |
| `COUCHDB_PASSWORD` | `admin123`       | Admin password                      |
| `COUCHDB_PORT`     | `5984`           | CouchDB port on your machine        |
| `COUCHDB_DATA`     | `./data/couchdb` | Folder where the data is saved      |

Ports are only reachable from your own machine (`127.0.0.1`) by default<br>
To reach them from other devices on your network, set `BIND_IP=0.0.0.0` (change the default password first)

> Example changing CouchDB host port: `COUCHDB_PORT=<new_port>`<br>
> Only the port on your machine changes, the one inside the container stays the same

## Data persistence

CouchDB saves its databases in `COUCHDB_DATA`, a folder next to `docker-compose.yml`, created automatically on first start and kept when the container is stopped or removed

To wipe the saved data (run it from the same folder as `docker-compose.yml`):

```bash
docker compose down
sudo rm -rf ./data
```

## Usage

1. Create a folder for your project and place `docker-compose.yml`, `single-node.ini` and `.env.example` inside, open the terminal from the folder<br><br>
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

5. Access Fauxton at [http://localhost:5984/\_utils](http://localhost:5984/_utils) and log in with `COUCHDB_USER` and `COUCHDB_PASSWORD`<br><br>
6. Stop (the data is kept):

```bash
   docker compose down
```

## Test it

With the default values (change the user and password if you changed the `.env`):

```bash
curl http://admin:admin123@localhost:5984/
curl http://admin:admin123@localhost:5984/_all_dbs
```

The first answers with the CouchDB welcome message, the second lists the databases, the system ones (like `_users` and `_replicator`) should be there

Create a database and add a document:

```bash
curl -X PUT http://admin:admin123@localhost:5984/test
curl -X POST http://admin:admin123@localhost:5984/test \
  -H 'Content-Type: application/json' \
  -d '{"name": "hello"}'
```

The `test` database and its document also appear in Fauxton

## Connect from your code or another tool

Connection string (with the default values, change it if you changed the `.env`):

```text
http://admin:admin123@localhost:5984
```

| Part of the string | Variable           |
| ------------------ | ------------------ |
| `admin`            | `COUCHDB_USER`     |
| `admin123`         | `COUCHDB_PASSWORD` |
| `5984`             | `COUCHDB_PORT`     |

If the password has special characters (`@`, `:`, `/`), they must be URL-encoded

## Using Podman

Replace `docker` with `podman` in the commands above, it needs a compose provider installed (`podman-compose` or `docker-compose`)

Create the data folder before starting, Podman does not create it:

```bash
cp .env.example .env
mkdir -p ./data/couchdb
podman compose up -d
podman compose ps
```

To stop and remove the container:

```bash
podman compose down
```

To also wipe the saved data:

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
  couchdb:
    image: docker.io/library/couchdb:3
```

## Author

Anne S. Pinheiro Lima&nbsp;
[Portfolio](https://anne48.dev/rm) · [LinkedIn](https://www.linkedin.com/in/anne-s-pinheiro-lima/)
