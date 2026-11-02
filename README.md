# docker-compose-collection

Ready-to-use docker-compose stacks, pre-configured with data persistence

> **Note:** intended for personal and local use only

## Requirements

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/) (included in Docker Desktop or via the `docker compose` plugin)

## Available stacks

| Stack                                            | Description                                    |
| ------------------------------------------------ | ---------------------------------------------- |
| [postgres_pgadmin](./postgres_pgadmin)           | PostgreSQL + pgAdmin4, with data persistence   |
| [mariadb_phpmyadmin](./mariadb_phpmyadmin)       | MariaDB + phpMyAdmin, with data persistence    |
| [mongodb_mongo-express](./mongodb_mongo-express) | MongoDB + mongo-express, with data persistence |

## Structure

```
docker-compose-collection/
├── README.md
│
├── postgres_pgadmin/
│   ├── docker-compose.yml
│   └── README.md
│
├── mariadb_phpmyadmin/
│   ├── docker-compose.yml
│   └── README.md
│
├── mongodb_mongo-express/
│   ├── docker-compose.yml
│   └── README.md
│
└── (future stacks...)
```

Each stack has its own folder with `docker-compose.yml` <br>
With stack-specific README covering ports, variables and volumes

## Author

Anne S. Pinheiro Lima
[LinkedIn](https://www.linkedin.com/in/anne-s-pinheiro-lima-16a607424/)
