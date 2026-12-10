# Nginx Proxy Manager Docker Compose Setup

A ready-to-use Docker Compose setup for deploying [Nginx Proxy Manager](https://github.com/NginxProxyManager/nginx-proxy-manager) backed by a PostgreSQL 17 database.

## Prerequisites

* [Docker](https://docker.com)
* [Docker Compose](https://docker.com) (v2+)

## Quick Start

1. **Clone this repository**
   ```bash
   git clone https://github.com/hubertnubert/docker_npm.git
   cd docker_npm
   ```

2. **Create host directories**
   Create the required directories on your host for persistent proxy data and SSL certificates:
   ```bash
   sudo mkdir -p /opt/npm/{data,letsencrypt}
   ```

3. **Create your `.env` file**
   ```bash
   cp .env.example .env
   ```

4. **Configure environment variables**
   Generate a secure database password:
   ```bash
   openssl rand -hex 32
   ```
   Open `.env` and set your `DB_NAME`, `DB_USER`, and the generated `DB_PASSWORD`:
   ```env
   DB_NAME=npm_database
   DB_USER=npm_user
   DB_PASSWORD=<your-generated-password>
   ```
   > **Note:** Avoid special characters such as `@`, `:`, `/`, or `#` in `DB_PASSWORD` as they can break the PostgreSQL connection URI. Using `openssl rand -hex 32` ensures safe alphanumeric credentials.

5. **Start the stack**
   ```bash
   docker compose up -d
   ```

6. **Access Nginx Proxy Manager**
   Open `http://localhost:81` (or `http://<your-server-ip>:81`) in your browser to complete the initial admin setup.

## Configuration Details

| Service | Image | Purpose |
| :--- | :--- | :--- |
| `npm` | `jc21/nginx-proxy-manager:latest` | Nginx Proxy Manager web UI & reverse proxy (ports `80`, `443`, `81`) |
| `postgres` | `postgres:17` | PostgreSQL 17 database instance |

### Persistent Volumes & Bind Mounts
* `postgres-data`: Named volume storing PostgreSQL database files (`/var/lib/postgresql/data`).
* `/opt/npm/data`: Bind mount storing Nginx Proxy Manager configuration and data (`/data`).
* `/opt/npm/letsencrypt`: Bind mount storing generated Let's Encrypt SSL certificates (`/etc/letsencrypt`).

## Management Commands

* **View logs:**
  ```bash
  docker compose logs -f
  ```
* **Update to the latest version:**
  ```bash
  docker compose pull
  docker compose up -d
  ```
* **Stop the stack:**
  ```bash
  docker compose down
  ```

## Security Note (Admin Port)

By default, the admin interface binds to `0.0.0.0:81`. After completing your initial setup and configuring an SSL-secured proxy host for the admin UI itself, restrict port `81` in `docker-compose.yml` to localhost so it is no longer publicly exposed:

```yaml
ports:
  - "80:80"
  - "443:443"
  - "127.0.0.1:81:81"
```

## License

This configuration template is provided under the MIT License. Nginx Proxy Manager itself is licensed under the [MIT License](https://github.com/NginxProxyManager/nginx-proxy-manager/blob/develop/LICENSE).