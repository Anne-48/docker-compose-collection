# mailpit

Mailpit<br>
Catches the emails your app sends and shows them in a web inbox, nothing is delivered to the real recipients<br>
Messages are kept only in memory

## Requirements

- Docker
- Docker Compose

## What's included

- **mailpit** - SMTP server (receives the emails) and web inbox (shows them), with healthcheck. Latest version

## Configuration

This stack has all values in `docker-compose.yml`

| Port   | What it is | Address in `docker-compose.yml` |
| ------ | ---------- | ------------------------------- |
| `1025` | SMTP       | `127.0.0.1:1025:1025`           |
| `8025` | Web inbox  | `127.0.0.1:8025:8025`           |

Ports are only reachable from your own machine (`127.0.0.1`) by default<br>
To reach them from other devices on your network, replace `127.0.0.1` with `0.0.0.0` in the `ports` lines

> To change a port on your machine, edit the first number (`<new_port>` is a placeholder): `127.0.0.1:<new_port>:1025`<br>
> The number after the last `:` is the port inside the container, do not change it

## Data persistence

No folder is created, messages live only in memory<br>
They are lost when the container is stopped, restarted or removed, which fits testing emails

## Usage

1. Create a folder for your project and place `docker-compose.yml` inside, open the terminal from the folder<br><br>
2. Start the stack:

```bash
   docker compose up -d
```

3. Check status:

```bash
   docker compose ps
```

4. Access the inbox at [http://localhost:8025](http://localhost:8025)<br><br>
5. Stop (this also deletes the messages):

```bash
   docker compose down
```

## Connect your app

Point the SMTP settings of your app to Mailpit:

| `.env`            | Setting  | Value               |
| ----------------- | -------- | ------------------- |
| `SMTP_HOST`       | Host     | `localhost`         |
| `SMTP_PORT`       | Port     | `1025`              |
| `SMTP_USERNAME`   | Username | any value, or empty |
| `SMTP_PASSWORD`   | Password | any value, or empty |
| `SMTP_ENCRYPTION` | TLS/SSL  | off (leave empty)   |

<br>The names in the `.env` column are examples

## Test it

Send a test email from the terminal (`from@example.com` and `to@example.com`, any address works):

```bash
printf 'Subject: Hello\n\nThis is a test' | curl --url smtp://localhost:1025 --mail-from from@example.com --mail-rcpt to@example.com -T -
```

It should appear right away in [http://localhost:8025](http://localhost:8025)

## Using Podman

Replace `docker` with `podman` in the commands above, it needs a compose provider installed (`podman-compose` or `docker-compose`)

To start the stack (no data folder, so no permission setup is needed):

```bash
podman compose up -d
podman compose ps
```

To stop and remove the container:

```bash
podman compose down
```

<br>If Podman cannot resolve the image name, add this line to `~/.config/containers/registries.conf` (create it if you don't have the path):

```toml
unqualified-search-registries = ["docker.io"]
```

Or write the full image name in `docker-compose.yml`, for example:

```yaml
services:
  mailpit:
    image: docker.io/axllent/mailpit:latest
```

## Author

Anne S. Pinheiro Lima&nbsp;
[Portfolio](https://anne48.dev/rm) · [LinkedIn](https://www.linkedin.com/in/anne-s-pinheiro-lima-16a607424/)
