# valkey_valkeyadmin

Valkey + Valkey Admin<br>
Pre-configured with Valkey Admin, ready to connect to the Valkey server<br>
Valkey keeps data only in memory

## Requirements

- Docker
- Docker Compose
- Compatible with Valkey 9+

## What's included

- **valkey** - Valkey with password, with healthcheck. Version `9`. Data is kept only in memory
- **valkeyadmin** - Valkey Admin web UI (official Valkey GUI), used to connect to the `valkey`, runs after valkey healthcheck. Latest version

## Variables

All variables go in the `.env` file, copied from `.env.example`<br>
`docker-compose.yml` has no default values, so the `.env` file is required

| Variable           | Default     | Description                         |
| ------------------ | ----------- | ----------------------------------- |
| `BIND_IP`          | `127.0.0.1` | Who can reach the ports (see below) |
| `VALKEY_PASSWORD`  | `admin123`  | Valkey password                     |
| `VALKEY_PORT`      | `6379`      | Valkey port on your machine         |
| `VALKEYADMIN_PORT` | `8085`      | Valkey Admin port on your machine   |

Ports are only reachable from your own machine (`127.0.0.1`) by default<br>
To reach them from other devices on your network, set `BIND_IP=0.0.0.0` (change the default password first)

> Example changing Valkey host port: `VALKEY_PORT=<new_port>`<br>
> Only the port on your machine changes, the ones inside the container stay the same

## Data persistence

Valkey keeps everything in memory, no folder is created for it<br>
Its data is lost when the container is stopped, restarted or removed, which fits cache use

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

5. Access Valkey Admin at [http://localhost:8085](http://localhost:8085)<br><br>

> **Note:** if the connection to Valkey is not listed, add it with host `valkey`, port `6379`, user `default` and the password from `VALKEY_PASSWORD`

6. Stop (the Valkey data is lost):

```bash
   docker compose down
```

## Test it

Open `valkey-cli` inside the container, it already uses the password from `.env`:

```bash
docker exec -it local-valkey valkey-cli
```

Then run:

```text
PING
SET hello world
GET hello
```

It should answer `PONG`, `OK` and `"world"`<br>
Type `exit` to leave. The `hello` key also appears in Valkey Admin

## Connect from your code or another tool

Connection string (with the default values, change it if you changed the `.env`):

```text
redis://default:admin123@localhost:6379
```

| Part of the string | Variable          |
| ------------------ | ----------------- |
| `admin123`         | `VALKEY_PASSWORD` |
| `6379`             | `VALKEY_PORT`     |

Valkey speaks the same protocol as Redis, so most client libraries use the `redis://` scheme<br>
`valkey-cli -u` also accepts `valkey://`<br>
If the password has special characters (`@`, `:`, `/`), they must be URL-encoded

## Enable Valkey persistence (optional)

Valkey has two ways to save data to disk, and this stack turns both off:

- **AOF** (`--appendonly yes`): appends every write command to a file and replays it when Valkey starts, by default it loses at most about 1 second of data
- **RDB** (`--save <seconds> <changes>`): takes a snapshot of the memory from time to time, smaller file, but loses what changed since the last snapshot

To enable it, in the `valkey` service of `docker-compose.yml`, change the lines below, `-` is the line to replace and `+` is the new one:

- **AOF:** `"no"` becomes `"yes"` after `--appendonly`
- **RDB:** the empty `""` after `--save` becomes a rule (example values: `"60 1"` is a snapshot every 60 seconds if at least 1 key changed)
- Use one of them or both, and uncomment the `volumes:` lines (right below the `# uncomment to keep the valkey data...` comment)

```diff
     command:
       [
         "valkey-server",
         "--requirepass",
         "${VALKEY_PASSWORD}",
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
-    #   - ./data/valkey:/data
+    volumes:
+      - ./data/valkey:/data
```

Then create the folder with the right owner, from the same folder as `docker-compose.yml`:

```bash
mkdir -p ./data/valkey
sudo chown -R 999:999 ./data/valkey
```

With Podman, use `podman unshare chown -R 999:999 ./data/valkey` instead

To wipe the saved data (run it from the same folder as `docker-compose.yml`):

```bash
docker compose down
sudo rm -rf ./data
```

## Using Podman

Replace `docker` with `podman` in the commands above, it needs a compose provider installed (`podman-compose` or `docker-compose`)

To start the stack (no data folder, so no permission setup is needed):

```bash
cp .env.example .env
podman compose up -d
podman compose ps
```

With persistence enabled (see "Enable Valkey persistence (optional)"), create the folder and set its owner before starting:

```bash
cp .env.example .env
mkdir -p ./data/valkey
podman unshare chown -R 999:999 ./data/valkey
podman compose up -d
podman compose ps
```

To stop and remove the containers:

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
  valkey:
    image: docker.io/valkey/valkey:9
  valkeyadmin:
    image: docker.io/valkey/valkey-admin:latest
```

## Author

Anne S. Pinheiro Lima&nbsp;
[Portfolio](https://anne48.dev/rm) · [LinkedIn](https://www.linkedin.com/in/anne-s-pinheiro-lima-16a607424/)
