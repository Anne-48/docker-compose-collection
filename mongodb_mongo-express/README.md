# mongodb_mongo-express

> MongoDB has a compability issue with Linux kernels 6.19 through 7.0.13<br>Version 7.0.45 was used because it sucessfully started on an affected kernel

MongoDB + mongo-express<br>
Pre-configured with mongo-express connected to the local MongoDB server with data persistence<br>
**Intended for personal and local use only**

## Requirements

- Docker
- Docker Compose
- Compatible with MongoDB 7+

## What's included

- **mongodb** - MongoDB Community Server, with healthcheck. Version `7.0.45-ubi8`
- **mongo-express** - Web UI auto-connected to the `mongodb` service. Latest version.
  > **Warning:** mongo-express has not been maintained since 2024. Using the CLI is recommended

## Default config

|                        | Value      |
| ---------------------- | ---------- |
| MongoDB root user      | `admin`    |
| MongoDB root password  | `admin123` |
| mongo-express user     | `admin`    |
| mongo-express password | `admin123` |

Modifiable variables in order (`MONGODB_INITDB_ROOT_USERNAME`, `MONGODB_INITDB_ROOT_PASSWORD`, `MONGO_PORT`, `MONGO_EXPRESS_USERNAME`, `MONGO_EXPRESS_PASSWORD`, `MONGO_EXPRESS_PORT`).

If you change the MongoDB service settings, also check and update the environment configurations in the mongo-express service<br>
If your password has special characters (`@`, `:`, `/`), they must be URL-encoded

## Ports

| Service       | Port  |
| ------------- | ----- |
| MongoDB       | 27017 |
| mongo-express | 8081  |

Modifiable variables in order (`MONGO_PORT`, `MONGO_EXPRESS_PORT`)<br>

> Example changing MongoDB host port: `${MONGO_PORT:-<new_port>}:27017`

## Data persistence

> **Note:** It does not create an example database

Data is stored locally in:

`./data/mongodb` (MongoDB). This path is also modifiable<br>
Edit the `volumes:` section in `docker-compose.yml`

> Example changing volume: `./your/new/path:/data/db`<br>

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
4. Access mongo-express at [http://localhost:8081](http://localhost:8081)<br>Log-in with the mongo-express user/password created.<br><br>
   Or to log in directly to MongoDB from the CLI:
   ```bash
   docker exec -it local-mongodb mongosh -u admin -p admin123 --authenticationDatabase admin
   ```
5. Stop:
   ```bash
   docker compose down
   ```
6. Stop and wipe data:
   ```bash
   docker compose down -v
   ```

## Permissions

If you hit permission errors on the local data folder, run this on your host machine from the same folder as `docker-compose.yml`:

```bash
sh -c "chown -R 999:999 ./data/mongodb"
```

(`999:999` is the UID:GID the MongoDB image runs as internally.)

## Author

Anne S. Pinheiro Lima
[LinkedIn](https://www.linkedin.com/in/anne-s-pinheiro-lima-16a607424/)
