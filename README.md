# Docker Compose Automated MySQL Backup

A multi-container **Docker Compose** lab running a decoupled **Apache + PHP-FPM + MySQL** web stack, extended with an automated sidecar container (`db_backup`) that performs scheduled `mysqldump` backups to a host-mounted volume.

Developed as a containerization and service resilience practice at the University of Jaén (UJA).

---

## Architecture

The stack inside `docker-project/` orchestrates four services:
- **`apache`:** Reverse proxy serving static files and forwarding `.php` requests over FastCGI (`port 9000`) to `php`. Exposed on `http://localhost:8080`.
- **`php`:** PHP-FPM application container running a sample `employees` CRUD app (`public/`).
- **`mysql`:** MySQL database initialized via `public/dump/dump.sql` with persistent storage (`db_data` volume).
- **`db_backup`:** Dedicated backup container running a scheduled `mysqldump` loop every 120 seconds, writing timestamped snapshots (`backup_YYYYMMDD_HHMMSS.sql`) into `./backups`.

---

## Repository Structure

```text
docker-compose-backup/
├── README.md
├── LICENSE
├── .gitignore
└── docker-project/
    ├── docker-compose.yml       # Multi-container stack + db_backup service
    ├── apache/                  # Apache HTTPd Dockerfile & FastCGI vhost config
    ├── php/                     # PHP-FPM Dockerfile with mysqli extension
    └── public/                  # Sample PHP CRUD app & initial SQL schema (dump/)
```

---

## Quick Start

### 1. Prerequisites
- Docker Engine and Docker Compose v2 (`docker compose version`)

### 2. Clone and Start the Stack
```bash
git clone [https://github.com/gfmanuel/docker-compose-backup.git](https://github.com/gfmanuel/docker-compose-backup.git)
cd docker-compose-backup/docker-project
docker compose up -d
```

### 3. Verify Least-Privilege Backup Permissions
Ensure the backup user has only the permissions required by `mysqldump` (avoiding `GRANT ALL PRIVILEGES`):

```bash
docker compose exec mysql mysql -u root -p
```

```sql
GRANT SELECT, LOCK TABLES, SHOW VIEW, EVENT, TRIGGER ON mydb.* TO 'user1'@'%';
GRANT PROCESS ON *.* TO 'user1'@'%';
FLUSH PRIVILEGES;
```

### 4. Monitor Backups
```bash
docker compose logs -f db_backup
ls -la backups/
```

---

## Academic Context & Security Improvements

This repository is preserved as an academic lab. Before using a similar pattern in production, the following hardening changes should be applied:
- **Secrets management:** Move hardcoded credentials out of `docker-compose.yml` into `.env` / Docker Secrets, remove `MYSQL_ROOT_PASSWORD` from `db_backup`, and avoid passing `-p$MYSQL_PASSWORD` on the CLI (use `MYSQL_PWD` or a read-only `.my.cnf` file so credentials are not exposed in process listings).
- **Startup healthchecks:** Add a `healthcheck` to the `mysql` service with `depends_on: condition: service_healthy` so `db_backup` does not create an empty `.sql` dump before MySQL finishes initializing.
- **Image pinning & patching:** Replace EOL base images (`httpd:2.4.33-alpine`, `php:7.2.7-fpm-alpine3.7`) and the floating `mysql:latest` tag with pinned, actively supported LTS versions.
- **Backup retention & rotation:** Add compression (`gzip`) and a retention policy (e.g., pruning dumps older than *N* days) to prevent unbounded disk growth.

---

## Credits & License
- **Base Stack Reference:** Decoupled PHP/Apache/MySQL template adapted from [yogesh174/docker-project](https://github.com/yogesh174/docker-project).
- **Backup Service & Documentation:** Manuel Garrido Fúnez — University of Jaén (UJA).
- **License:** Distributed under the MIT License. See `LICENSE` for details.
