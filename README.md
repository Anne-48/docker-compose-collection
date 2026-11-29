# docker-compose-collection

Ready-to-use docker-compose stacks for local development, configured through `.env` file

> **Note:** intended for personal and local use only

## Requirements

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/) (included in Docker Desktop or via the `docker compose` plugin)

[Podman](https://podman.io/docs/installation) with a compose provider (`podman-compose` or `docker-compose`) also works, see "Using Podman" in each stack's README

## Available stacks

| Stack                                      | Description                                                                                                            |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| [couchdb](./couchdb)                       | CouchDB (document NoSQL database over HTTP) with built-in web UI (Fauxton), with data persistence                      |
| [garage](./garage)                         | Garage (S3-compatible object storage, like Amazon S3) with built-in web UI, with data persistence                      |
| [mailpit](./mailpit)                       | Mailpit, a local email inbox: catches the emails your app sends instead of delivering them                             |
| [mariadb_phpmyadmin](./mariadb_phpmyadmin) | MariaDB (MySQL-compatible database) + phpMyAdmin (web UI to manage it), with data persistence                          |
| [meilisearch](./meilisearch)               | Meilisearch (search engine with typo tolerance, filters and facets) with built-in web dashboard, with data persistence |
| [mongodb](./mongodb)                       | MongoDB (document NoSQL database), with data persistence                                                               |
| [natsjetstream_nui](./natsjetstream_nui)   | NATS with JetStream (messaging and streaming) + NUI (web UI to browse it), with data persistence                       |
| [postgres_pgadmin](./postgres_pgadmin)     | PostgreSQL (relational database) + pgAdmin4 (web UI to manage it), with data persistence                               |
| [redis_redisinsight](./redis_redisinsight) | Redis (in-memory key-value store, used for cache) + Redis Insight (web UI to browse it)                                |
| [valkey_valkeyadmin](./valkey_valkeyadmin) | Valkey (open-source Redis fork) + Valkey Admin (web UI to browse it)                                                   |

## Security

Every published port is bound to `127.0.0.1` by default, so the services are only reachable from your own machine<br>
To expose a stack to your network, set `BIND_IP=0.0.0.0`, and change the default passwords (`admin123`) first

## Structure

```
docker-compose-collection/
├── README.md
│
├── couchdb/
│   ├── docker-compose.yml
│   ├── single-node.ini
│   ├── .env.example
│   └── README.md
│
├── garage/
│   ├── docker-compose.yml
│   ├── garage.toml
│   ├── .env.example
│   └── README.md
│
├── mailpit/
│   ├── docker-compose.yml
│   └── README.md
│
├── mariadb_phpmyadmin/
│   ├── docker-compose.yml
│   ├── .env.example
│   └── README.md
│
├── meilisearch/
│   ├── docker-compose.yml
│   ├── .env.example
│   └── README.md
│
├── mongodb/
│   ├── docker-compose.yml
│   ├── .env.example
│   └── README.md
│
├── natsjetstream_nui/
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
├── valkey_valkeyadmin/
│   ├── docker-compose.yml
│   ├── .env.example
│   └── README.md
│
└── (future stacks...)
```

Each stack has its own folder with `docker-compose.yml` and `.env.example` (copy it to `.env`), except `mailpit`, which has no `.env` <br>
With stack-specific README covering variables, ports and volumes

## Author

Anne S. Pinheiro Lima&nbsp;
[Portfolio](https://anne48.dev/rm) · [LinkedIn](https://www.linkedin.com/in/anne-s-pinheiro-lima/)<br><br>

## License

The files in this repository are released under the [MIT License](./LICENSE) <br><br>
The Docker images used by each stack keep their own licenses<br> (e.g. Redis 8 is available under RSALv2, SSPLv1 and AGPLv3)
