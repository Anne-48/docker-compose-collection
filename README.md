# docker-compose-collection

Ready-to-use docker-compose stacks, pre-configured with data persistence

> **Note:** intended for personal and local use only

## Requirements

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/) (included in Docker Desktop or via the `docker compose` plugin)

[Podman](https://podman.io/docs/installation) with a compose provider (`podman-compose` or `docker-compose`) also works
<br>See "Using Podman" in each stack's README

## Available stacks

| Stack                                      | Description                                  |
| ------------------------------------------ | -------------------------------------------- |
| [postgres_pgadmin](./postgres_pgadmin)     | PostgreSQL + pgAdmin4, with data persistence |
| [mariadb_phpmyadmin](./mariadb_phpmyadmin) | MariaDB + phpMyAdmin, with data persistence  |
| [mongodb](./mongodb)                       | MongoDB, with data persistence               |

## Security

Every published port is bound to `127.0.0.1` by default, so the services are only reachable from your own machine<br>
To expose a stack to your network, set `BIND_IP=0.0.0.0`, and change the default passwords (`admin123`) first

## Structure

```
docker-compose-collection/
├── README.md
│
├── mariadb_phpmyadmin/
│   ├── docker-compose.yml
│   ├── .env.example
│   └── README.md
│
├── mongodb/
│   ├── docker-compose.yml
│   ├── .env.example
│   └── README.md
│
├── postgres_pgadmin/
│   ├── docker-compose.yml
│   ├── .env.example
│   └── README.md
│
└── (future stacks...)
```

Each stack has its own folder with `docker-compose.yml` and `.env.example` (copy it to `.env`) <br>
With stack-specific README covering variables, ports and volumes

## Author

Anne S. Pinheiro Lima&nbsp;
[Portfolio](https://anne48.dev/rm) · [LinkedIn](https://www.linkedin.com/in/anne-s-pinheiro-lima-16a607424/)
