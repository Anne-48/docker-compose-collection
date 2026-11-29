# garage

Garage, an S3-compatible object storage<br>
Pre-configured as a single node, with the bucket and the access key already created, and the web UI enabled

> **Note:** intended for personal and local use only

## Requirements

- Docker
- Docker Compose
- Compatible with Garage 2.6+ (the web UI and the `--default-bucket` flag need a recent version)

## What's included

- **garage** - Garage single node, S3 API on port `3900` and web UI on port `3903`. Version `v2.6.0`

## Variables

All variables go in the `.env` file, copied from `.env.example`<br>
`docker-compose.yml` has no default values, so the `.env` file is required

| Variable             | Default                | Description                                    |
| -------------------- | ---------------------- | ---------------------------------------------- |
| `BIND_IP`            | `127.0.0.1`            | Who can reach the ports (see below)            |
| `GARAGE_BUCKET`      | `default-bucket`       | Bucket created on the first start              |
| `GARAGE_ACCESS_KEY`  | GK + 32 hex characters | S3 access key                                  |
| `GARAGE_SECRET_KEY`  | 64 hex characters      | S3 secret key                                  |
| `GARAGE_RPC_SECRET`  | 64 hex characters      | Internal secret                                |
| `GARAGE_ADMIN_TOKEN` | `admin123`             | Token to log in to the web UI                  |
| `GARAGE_DATA`        | `./data/garage`        | Folder on your machine where Garage data lives |
| `GARAGE_S3_PORT`     | `3900`                 | S3 API port on your machine                    |
| `GARAGE_ADMIN_PORT`  | `3903`                 | Web UI port on your machine                    |

Ports are only reachable from your own machine (`127.0.0.1`) by default<br>
To reach them from other devices on your network, set `BIND_IP=0.0.0.0` (generate your own keys and change the token first)

> The access key, secret key and RPC secret in `.env.example` are only examples, anyone who clones this repo has them<br>
> To generate your own: `echo GK$(openssl rand -hex 16)` for the access key and `openssl rand -hex 32` for the secrets<br>

## Data persistence

Garage data (objects and metadata) is stored on your machine, in the folder set by `GARAGE_DATA`, so it is kept when the container is removed

**The bucket and the access key are created only on the first start**<br>
Do not change `GARAGE_SECRET_KEY` afterwards, Garage may refuse to start, to start over wipe the data (last step of Usage)

## Usage

1. Create a folder for your project and place `docker-compose.yml`, `garage.toml` and `.env.example` inside, open the terminal from the folder<br><br>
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

5. Access the web UI at [http://localhost:3903](http://localhost:3903) <br>Log in with the token from `GARAGE_ADMIN_TOKEN`<br><br>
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

List the buckets with the Garage CLI inside the container, you should see the bucket from `GARAGE_BUCKET`:

```bash
docker exec local-garage /garage bucket list
```

## Connect from your code or another tool

Use these settings in any S3 client (with the default values, change them if you changed the `.env`):

| Setting    | Value                             | Variable            |
| ---------- | --------------------------------- | ------------------- |
| Endpoint   | `http://localhost:3900`           | `GARAGE_S3_PORT`    |
| Region     | `garage`                          |                     |
| Access key | `GKa1b2c3d4e5...` (see the table) | `GARAGE_ACCESS_KEY` |
| Secret key | `a1b2c3d4e5f6...` (see the table) | `GARAGE_SECRET_KEY` |
| Bucket     | `default-bucket`                  | `GARAGE_BUCKET`     |
| Addressing | path-style                        |                     |

Example with the AWS CLI (the values are the defaults, replace them if you changed the `.env`):

```bash
export AWS_ACCESS_KEY_ID=GKa1b2c3d4e5f60718293a4b5c6d7e8f90
export AWS_SECRET_ACCESS_KEY=a1b2c3d4e5f60718293a4b5c6d7e8f900f9e8d7c6b5a49382716f5e4d3c2b1a0
export AWS_DEFAULT_REGION=garage
aws --endpoint-url http://localhost:3900 s3 ls s3://default-bucket
```

## Using Podman

Replace `docker` with `podman` in the commands above, it needs a compose provider installed (`podman-compose` or `docker-compose`)

To start the stack:

```bash
cp .env.example .env
mkdir -p ./data/garage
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
image: docker.io/dxflrs/garage:v2.6.0
```

## Author

Anne S. Pinheiro Lima&nbsp;
[Portfolio](https://anne48.dev/rm) · [LinkedIn](https://www.linkedin.com/in/anne-s-pinheiro-lima-16a607424/)
