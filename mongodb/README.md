# mongodb

> MongoDB has a compatibility issue with Linux kernels 6.19 through 7.0.13<br>Version 7.0.45 was used because it successfully started on an affected kernel

MongoDB with data persistence

> **Note:** intended for personal and local use only

## Requirements

- Docker
- Docker Compose
- Compatible with MongoDB 7+

## What's included

- **mongodb** - MongoDB Community Server, with healthcheck. Version `7.0.45-ubi8`

## Variables

All variables go in the `.env` file, copied from `.env.example`<br>
`docker-compose.yml` has no default values, so the `.env` file is required

| Variable              | Default          | Description                                     |
| --------------------- | ---------------- | ----------------------------------------------- |
| `BIND_IP`             | `127.0.0.1`      | Who can reach the port (see below)              |
| `MONGO_ROOT_USERNAME` | `admin`          | MongoDB root user                               |
| `MONGO_ROOT_PASSWORD` | `admin123`       | MongoDB root password                           |
| `MONGO_DATA`          | `./data/mongodb` | Folder on your machine where MongoDB data lives |
| `MONGO_PORT`          | `27017`          | MongoDB port on your machine                    |

The port is only reachable from your own machine (`127.0.0.1`) by default<br>
To reach it from other devices on your network, set `BIND_IP=0.0.0.0` (change the default password first)

> Only the port and the path on your machine change, the ones inside the container stay the same

## Data persistence

> **Note:** it does not create an example database

MongoDB data is stored on your machine, in the folder set by `MONGO_DATA`, so it is kept when the container is removed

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

5. Connect to MongoDB with the CLI or a GUI (see the sections below)<br><br>
6. Stop:

```bash
   docker compose down
```

7. Stop and wipe data (deletes the `./data` folder, run it from the same folder as `docker-compose.yml`):

```bash
   docker compose down
   sudo rm -rf ./data
```

## Connect with a GUI

To use MongoDB Compass or the MongoDB extension for VS Code, the connection string is the same for both, with the default values it is:

```text
mongodb://admin:admin123@localhost:27017/?authSource=admin
```

If you changed the values in `.env`, change them in the string too:

| Part of the string | Variable              |
| ------------------ | --------------------- |
| `admin` (user)     | `MONGO_ROOT_USERNAME` |
| `admin123`         | `MONGO_ROOT_PASSWORD` |
| `27017`            | `MONGO_PORT`          |

```text
mongodb://<user>:<password>@localhost:<port>/?authSource=admin
```

If the password has special characters (`@`, `:`, `/`), they must be URL-encoded

**[MongoDB Compass](https://www.mongodb.com/products/tools/compass)**

1. Click to add a new connection
2. Paste the connection string in the URI field
3. Optionally give it a name (for example `Local MongoDB`) and save it as a favorite, to reuse it later
4. Connect

**[MongoDB extension for VS Code](https://marketplace.visualstudio.com/items?itemName=mongodb.mongodb-vscode)**

1. Open the Command Palette and run `MongoDB: Connect with Connection String...`
2. Paste the connection string
3. The connection appears in the extension's Connections list

## Connect with the CLI

Open `mongosh` inside the container, it uses the user and password from `.env`:

```bash
docker exec -it local-mongodb sh -c 'mongosh -u "$MONGODB_INITDB_ROOT_USERNAME" -p "$MONGODB_INITDB_ROOT_PASSWORD" --authenticationDatabase admin'
```

Or with the connection string (default values, change them if you changed the `.env`):

```bash
docker exec -it local-mongodb mongosh "mongodb://admin:admin123@localhost:27017/?authSource=admin"
```

Type `exit` to leave the shell

## Permissions

If you hit permission errors on the local data folder:<br>
Run this on your host machine from the same folder as `docker-compose.yml`:

```bash
sudo chown -R 1000:1000 ./data/mongodb
```

(`1000:1000` is the UID:GID the MongoDB image runs as internally)

## Using Podman

Replace `docker` with `podman` in the commands above, it needs a compose provider installed (`podman-compose` or `docker-compose`)

To start the stack:

```bash
cp .env.example .env
mkdir -p ./data/mongodb
podman unshare chown -R 1000:1000 ./data/mongodb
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
image: docker.io/mongodb/mongodb-community-server:7.0.45-ubi8
```

## Author

Anne S. Pinheiro Lima&nbsp;
[Portfolio](https://anne48.dev/rm) · [LinkedIn](https://www.linkedin.com/in/anne-s-pinheiro-lima-16a607424/)
