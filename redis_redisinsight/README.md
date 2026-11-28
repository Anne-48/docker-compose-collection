# redis_redisinsight

Redis + Redis Insight<br>
Pre-configured with Redis Insight connected to the Redis server<br>
Redis keeps data only in memory, Redis Insight data (accepted terms and settings) is persisted

> **Note:** intended for personal and local use only

## Requirements

- Docker
- Docker Compose
- Compatible with Redis 8+

## What's included

- **redis** - Redis with password, with healthcheck. Version `8`. Data is kept only in memory
- **redisinsight** - Redis Insight web UI (official Redis GUI), auto-connected to the `redis`, runs after redis healthcheck. Latest version

## Variables

All variables go in the `.env` file, copied from `.env.example`<br>
`docker-compose.yml` has no default values, so the `.env` file is required

| Variable          | Default               | Description                                           |
| ----------------- | --------------------- | ----------------------------------------------------- |
| `BIND_IP`         | `127.0.0.1`           | Who can reach the ports (see below)                   |
| `REDIS_PASSWORD`  | `admin123`            | Redis password                                        |
| `REDIS_PORT`      | `6379`                | Redis port on your machine                            |
| `REDINSIGHT_DATA` | `./data/redisinsight` | Folder on your machine where Redis Insight data lives |
| `REDINSIGHT_PORT` | `5540`                | Redis Insight port on your machine                    |

Ports are only reachable from your own machine (`127.0.0.1`) by default<br>
To reach them from other devices on your network, set `BIND_IP=0.0.0.0` (change the default password first)

> Example changing Redis host port (`<new_port>` is a placeholder): `REDIS_PORT=<new_port>`<br>
> Example changing the data path (`./your/new/path` is a placeholder): `REDINSIGHT_DATA=./your/new/path`<br>
> Only the port and the path on your machine change, the ones inside the container stay the same

## Data persistence

Redis keeps everything in memory, no folder is created for it<br>
Its data is lost when the container is stopped, restarted or removed, which fits cache use

Redis Insight data (accepted terms and settings) is stored on your machine, in the folder set by `REDINSIGHT_DATA`, so you accept the terms only once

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

5. Access Redis Insight at [http://localhost:5540](http://localhost:5540) <br>On the first access, accept the terms, the `Redis Local` database is already registered<br><br>
6. Stop:

```bash
   docker compose down
```

7. Stop and wipe data (deletes the `./data` folder, run it from the same folder as `docker-compose.yml`):

```bash
   docker compose down
   sudo rm -rf ./data
```

## Test it

Open `redis-cli` inside the container, it already uses the password from `.env`:

```bash
docker exec -it local-redis redis-cli
```

Then run:

```text
PING
SET hello world
GET hello
```

It should answer `PONG`, `OK` and `"world"`<br>
Type `exit` to leave. The `hello` key also appears in Redis Insight, in the Browser tab

## Connect from your code or another tool

Connection string (with the default values, change it if you changed the `.env`):

```text
redis://default:admin123@localhost:6379
```

| Part of the string | Variable         |
| ------------------ | ---------------- |
| `admin123`         | `REDIS_PASSWORD` |
| `6379`             | `REDIS_PORT`     |

If the password has special characters (`@`, `:`, `/`), they must be URL-encoded

## Enable Redis persistence (optional)

Redis has two ways to save data to disk, and this stack turns both off:

- **AOF** (`--appendonly yes`): appends every write command to a file and replays it when Redis starts, by default it loses at most about 1 second of data
- **RDB** (`--save <seconds> <changes>`): takes a snapshot of the memory from time to time, smaller file, but loses what changed since the last snapshot

To enable it, in the `redis` service of `docker-compose.yml`, change the lines below:

- **AOF:** `"no"` becomes `"yes"` after `--appendonly`
- **RDB:** the empty `""` after `--save` becomes a rule (example values: `"60 1"` is a snapshot every 60 seconds if at least 1 key changed)
- Use one of them or both, and uncomment the `volumes:` lines (right below the `# uncomment to keep the redis data...` comment)

```diff
     command:
       [
         ...,
         "--save",
-        "",
+        "60 1",
         "--appendonly",
-        "no",
+        "yes",
       ]
     environment:
       ...
-    # volumes:
-    #   - ./data/redis:/data
+    volumes:
+      - ./data/redis:/data
```

Then create the folder with the right owner, from the same folder as `docker-compose.yml`:

```bash
mkdir -p ./data/redis
sudo chown -R 999:999 ./data/redis
```

With Podman, use `podman unshare chown -R 999:999 ./data/redis` instead

## Permissions

If you hit permission errors on the Redis Insight data folder:<br>
Run this on your host machine from the same folder as `docker-compose.yml`:

```bash
sudo chown -R 1000:1000 ./data/redisinsight
```

(`1000:1000` is the UID:GID the `redisinsight` image runs as internally)

## Using Podman

Replace `docker` with `podman` in the commands above, it needs a compose provider installed (`podman-compose` or `docker-compose`)

To start the stack:

```bash
cp .env.example .env
mkdir -p ./data/redisinsight
podman unshare chown -R 1000:1000 ./data/redisinsight
podman compose up -d
podman compose ps
```

To wipe the container and the data:

```bash
podman compose down
podman unshare rm -rf ./data
```

If Podman cannot resolve the image name, add this line to `~/.config/containers/registries.conf` (create it if you don't have the path):

```toml
unqualified-search-registries = ["docker.io"]
```

Or write the full image name in `docker-compose.yml`, for example:

```yaml
services:
  redis:
    image: docker.io/library/redis:8
  redisinsight:
    image: docker.io/redis/redisinsight:latest
```

## Author

Anne S. Pinheiro Lima&nbsp;
[Portfolio](https://anne48.dev/rm) · [LinkedIn](https://www.linkedin.com/in/anne-s-pinheiro-lima-16a607424/)
