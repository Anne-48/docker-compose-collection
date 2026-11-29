# natsjetstream_nui

NATS with JetStream + NUI<br>
Pre-configured with NUI, a web UI to browse streams, KV and messages<br>
With data persistence

## Requirements

- Docker
- Docker Compose
- Compatible with NATS 2.x

## What's included

- **nats** - NATS server with JetStream enabled, with user and password, with healthcheck. Version `2` (alpine). Data is saved in `NATS_DATA`
- **nui** - NUI, a third-party web UI for NATS (core pub/sub, streams, KV), runs after nats healthcheck. Latest version. Its saved connections are kept in `NUI_DATA`

## Variables

All variables go in the `.env` file, copied from `.env.example`<br>
`docker-compose.yml` has no default values, so the `.env` file is required

| Variable            | Default       | Description                               |
| ------------------- | ------------- | ----------------------------------------- |
| `BIND_IP`           | `127.0.0.1`   | Who can reach the ports (see below)       |
| `NATS_USER`         | `admin`       | NATS user                                 |
| `NATS_PASSWORD`     | `admin123`    | NATS password                             |
| `NATS_PORT`         | `4222`        | NATS client port on your machine          |
| `NATS_MONITOR_PORT` | `8222`        | NATS http monitoring port on your machine |
| `NATS_DATA`         | `./data/nats` | Folder where JetStream saves its data     |
| `NUI_PORT`          | `31311`       | NUI port on your machine                  |
| `NUI_DATA`          | `./data/nui`  | Folder where NUI saves its connections    |

Ports are only reachable from your own machine (`127.0.0.1`) by default<br>
To reach them from other devices on your network, set `BIND_IP=0.0.0.0` (change the default password first)

> Example changing NATS host port: `NATS_PORT=<new_port>`<br>
> Only the port on your machine changes, the ones inside the container stay the same

## Data persistence

JetStream saves its streams and messages in `NATS_DATA`, and NUI saves its connections in `NUI_DATA`<br>
Both are folders next to `docker-compose.yml`, created automatically on first start, and kept when the containers are stopped or removed

To wipe the saved data (run it from the same folder as `docker-compose.yml`):

```bash
docker compose down
sudo rm -rf ./data
```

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

5. Access NUI at [http://localhost:31311](http://localhost:31311)<br><br>

> **Note:** NUI starts without any connection, click **NEW** and fill:
>
> | Field            | Value                                                                                 |
> | ---------------- | ------------------------------------------------------------------------------------- |
> | NAME             | any name, for example `local`                                                         |
> | HOST             | `nats://nats:4222` (the container name `nats`, not `localhost`)                       |
> | AUTH (click `+`) | `AUTH_USER_PASSWORD`, with the user and password from `NATS_USER` and `NATS_PASSWORD` |
> | METRICS          | optional, enable **HTTP SOURCE** with `http://nats:8222` to see the server metrics    |
>
> Then click **CREATE**<br>
> With Podman, NUI may log `failed to create cddl directory ... permission denied`, it only affects the decoding of CBOR messages with schemas and can be ignored

6. Stop (the data is kept):

```bash
   docker compose down
```

## Test it

Check that the server is healthy and JetStream is on:

```bash
curl http://localhost:8222/healthz
curl http://localhost:8222/jsz
```

The first should answer `{"status":"ok"}`, the second lists the JetStream state (streams, consumers, memory and storage in use)

To create a stream and publish a message, run the NATS CLI in a temporary container, on the stack network (with the default values, change the user and password if you changed the `.env`):

```bash
docker run --rm -it --network natsjetstream_nui_default natsio/nats-box
```

Inside it:

```bash
nats context save local --server nats://nats:4222 --user admin --password admin123 --select
nats stream add TEST --subjects "test.>" --defaults
nats pub test.hello "hello world"
nats stream info TEST
```

The `TEST` stream and its message also appear in NUI<br>
Type `exit` to leave

## Connect from your code or another tool

Connection string (with the default values, change it if you changed the `.env`):

```text
nats://admin:admin123@localhost:4222
```

| Part of the string | Variable        |
| ------------------ | --------------- |
| `admin`            | `NATS_USER`     |
| `admin123`         | `NATS_PASSWORD` |
| `4222`             | `NATS_PORT`     |

If the password has special characters (`@`, `:`, `/`), they must be URL-encoded

## Using Podman

Replace `docker` with `podman` in the commands above, it needs a compose provider installed (`podman-compose` or `docker-compose`)

Create the data folders before starting, Podman does not create them:

```bash
cp .env.example .env
mkdir -p ./data/nats ./data/nui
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
  nats:
    image: docker.io/library/nats:2-alpine
```

## Author

Anne S. Pinheiro Lima&nbsp;
[Portfolio](https://anne48.dev/rm) · [LinkedIn](https://www.linkedin.com/in/anne-s-pinheiro-lima/)
