# docker-compose-collection

Ready-to-use docker-compose stacks for local development, configured through `.env` file

> **Note:** intended for personal and local use only

## Requirements

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/) (included in Docker Desktop or via the `docker compose` plugin)

[Podman](https://podman.io/docs/installation) with a compose provider (`podman-compose` or `docker-compose`) also works, see "Using Podman" in each stack's README

## Available stacks

| Stack                                      | Description                                  |
| ------------------------------------------ | -------------------------------------------- |
| [mariadb_phpmyadmin](./mariadb_phpmyadmin) | MariaDB + phpMyAdmin, with data persistence  |
| [mongodb](./mongodb)                       | MongoDB, with data persistence               |
| [postgres_pgadmin](./postgres_pgadmin)     | PostgreSQL + pgAdmin4, with data persistence |
| [redis_redisinsight](./redis_redisinsight) | Redis + Redis Insight, Redis in memory       |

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
├── redis_redisinsight/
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
[Portfolio](https://anne48.dev/rm) · [LinkedIn](https://www.linkedin.com/in/anne-s-pinheiro-lima-16a607424/)<br><br>

## License

The files in this repository are released under the [MIT License](./LICENSE) <br><br>
The Docker images used by each stack keep their own licenses<br> (e.g. Redis 8 is available under RSALv2, SSPLv1 and AGPLv3)
