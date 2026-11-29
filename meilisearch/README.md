# meilisearch

Meilisearch<br>
Search engine with typo tolerance, filters and facets, with a built-in web dashboard<br>
With data persistence

## Requirements

- Docker
- Docker Compose
- Compatible with Meilisearch 1.x

## What's included

- **meilisearch** - Meilisearch search engine protected by a master key, with healthcheck. Version `1`. Data is saved in `MEILI_DATA`. Runs in development mode, so the web dashboard is available. Usage statistics are turned off

## Variables

All variables go in the `.env` file, copied from `.env.example`<br>
`docker-compose.yml` has no default values, so the `.env` file is required

| Variable           | Default                            | Description                         |
| ------------------ | ---------------------------------- | ----------------------------------- |
| `BIND_IP`          | `127.0.0.1`                        | Who can reach the ports (see below) |
| `MEILI_MASTER_KEY` | `a1b2c3d4e5f60718293a4b5c6d7e8f90` | Master key, at least 16 characters  |
| `MEILI_PORT`       | `7700`                             | Meilisearch port on your machine    |
| `MEILI_DATA`       | `./data/meili`                     | Folder where the data is saved      |

The default master key is only an example, generate your own with:

```bash
openssl rand -hex 16
```

Ports are only reachable from your own machine (`127.0.0.1`) by default<br>
To reach them from other devices on your network, set `BIND_IP=0.0.0.0` (change the master key first)

> Example changing Meilisearch host port: `MEILI_PORT=<new_port>`<br>
> Only the port on your machine changes, the one inside the container stays the same

## Data persistence

Meilisearch saves its indexes in `MEILI_DATA`, a folder next to `docker-compose.yml`, created automatically on first start and kept when the container is stopped or removed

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

5. Access the dashboard at [http://localhost:7700](http://localhost:7700), it asks for the master key from `MEILI_MASTER_KEY`<br><br>

> **Note:** the dashboard does not remember the master key, it asks for it again every time the page is reloaded

6. Stop (the data is kept):

```bash
   docker compose down
```

## Test it

Check that the server is up (this route does not need the key):

```bash
curl http://localhost:7700/health
```

It should answer `{"status":"available"}`

Add a document to a new `movies` index, then search it. Replace `<MEILI_MASTER_KEY>` with the value from your `.env`:

```bash
curl -X POST 'http://localhost:7700/indexes/movies/documents' \
  -H 'Authorization: Bearer <MEILI_MASTER_KEY>' \
  -H 'Content-Type: application/json' \
  --data-binary '[{"id": 1, "title": "Açaí"}]'

curl -X POST 'http://localhost:7700/indexes/movies/search' \
  -H 'Authorization: Bearer <MEILI_MASTER_KEY>' \
  -H 'Content-Type: application/json' \
  --data-binary '{"q": "acai"}'
```

Documents are added in the background, so wait a second before searching<br>
The search should find the `Açaí` document, and the `movies` index also appears in the dashboard

## Connect from your code or another tool

| Setting | Value                   | Variable           |
| ------- | ----------------------- | ------------------ |
| Host    | `http://localhost:7700` | `MEILI_PORT`       |
| API key | the master key          | `MEILI_MASTER_KEY` |

The master key can do everything, so for your app it is better to create a search-only key through the API (see the Meilisearch docs on API keys)

## Using Podman

Replace `docker` with `podman` in the commands above, it needs a compose provider installed (`podman-compose` or `docker-compose`)

Create the data folder before starting, Podman does not create it:

```bash
cp .env.example .env
mkdir -p ./data/meili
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
  meilisearch:
    image: docker.io/getmeili/meilisearch:v1
```

## Author

Anne S. Pinheiro Lima&nbsp;
[Portfolio](https://anne48.dev/rm) · [LinkedIn](https://www.linkedin.com/in/anne-s-pinheiro-lima/)
