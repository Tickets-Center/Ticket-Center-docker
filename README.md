# Ticket Center – Docker Deployment

Production deployment configuration for **Ticket Center**, consisting of:

- **Backend:** Laravel API
- **Frontend:** React / Vite
- **Real-time communication:** Laravel Reverb
- **Background processing:** Laravel Queue Worker
- **Database:** SQLite
- **Container orchestration:** Docker Compose

This deployment uses separate containers for the API, frontend, queue worker, and WebSocket server.

---

## 1. Project Structure

Clone both repositories inside a common parent directory.

```text
TC/
├── docker-compose.yml
├── .env
│
├── Ticket-Center-api/
│   └── ...
│
└── Ticket-Center-web/
    └── ...
```

**Important:** The `docker-compose.yml` and `.env` files must be located in the parent directory, alongside both repositories.

The deployment uses prebuilt Docker images from Docker Hub. The source repositories are used to build and publish those images.

---

## 2. Architecture

```text
                   Users / Browser
                         |
              +----------+----------+
              |                     |
         Frontend                Reverb
         Port 8080             Port 8082
              |                     |
              |                     |
              v                     v
          API :8000 <---------- WebSocket
              |
       +------+------+
       |             |
    SQLite       Queue Worker
   /data          queue:work
```

### Docker services

| Service | Image | Purpose |
|---|---|---|
| `api` | tickets-center-api | Laravel API and HTTP requests |
| `web` | tickets-center-web | React frontend served through Nginx |
| `queue` | tickets-center-api | Processes background jobs |
| `reverb` | tickets-center-api | Handles WebSocket connections |

All services communicate through Docker's internal network.

### Port mapping

| Service | Container port | Host port |
|---|---:|---:|
| API | 8000 | 8081 |
| Web | 80 | 8080 |
| Reverb | 8080 | 8082 |

The application is accessible through:

- Frontend: `http://SERVER_IP:8080`
- API: `http://SERVER_IP:8081/api`
- Reverb: `http://SERVER_IP:8082`

---

## 3. Environment Configuration

Create a `.env` file in the parent `TC/` directory.

The environment file contains application settings, database configuration, broadcasting credentials, SMTP credentials, and initial administrator credentials.

### 3.1 Application Configuration

```env
APP_NAME=tickets-center
APP_ENV=production
APP_DEBUG=false
APP_KEY=base64:YOUR_GENERATED_KEY
APP_URL=http://SERVER_IP:8081
```

| Variable | Description |
|---|---|
| `APP_NAME` | Application name |
| `APP_ENV` | Application environment |
| `APP_DEBUG` | Must be false in production |
| `APP_KEY` | Encryption key used by Laravel |
| `APP_URL` | Public URL of the backend |

#### Generate APP_KEY

Laravel requires a secure encryption key.

You can generate one using Laravel Artisan:

```bash
php artisan key:generate --show
```

This prints a key without modifying your existing `.env` file.

If you don't have PHP or Composer installed locally, execute it inside a running Laravel container:

```bash
docker compose run --rm --no-deps api php artisan key:generate --show
```

Copy the generated value into:

```env
APP_KEY=base64:GENERATED_VALUE
```

**Important:**

- Keep the same `APP_KEY` between deployments.
- Changing it can invalidate existing encrypted data and sessions.
- Never commit your production key to Git.

---

### 3.2 Laravel Reverb Configuration

Reverb is responsible for real-time communication between the backend and connected clients.

It requires three credentials:

```env
REVERB_APP_ID=100001
REVERB_APP_KEY=ticketcenter-key
REVERB_APP_SECRET=YOUR_GENERATED_SECRET
```

#### REVERB_APP_ID

A unique identifier for your Reverb application.

You can use a numeric identifier:

```env
REVERB_APP_ID=100001
```

It does not need to be a secret.

#### REVERB_APP_KEY

The public identifier used by clients when connecting to Reverb.

```env
REVERB_APP_KEY=ticketcenter-key
```

This value is visible to the frontend, so it is not a password.

#### REVERB_APP_SECRET

A private credential used by Laravel to authenticate broadcasting requests.

Generate a secure secret using OpenSSL:

```bash
openssl rand -hex 32
```

Example:

```env
REVERB_APP_SECRET=YOUR_GENERATED_64_CHARACTER_SECRET
```

Keep this value private.

#### Alternative: Laravel Reverb installer

If configuring a fresh Laravel project, you can also use:

```bash
php artisan reverb:install
```

This command installs and configures Reverb and can generate the required application credentials.

---

### 3.3 Reverb Server Networking

```env
REVERB_HOST=reverb
REVERB_PORT=8080
REVERB_SCHEME=http
```

These variables configure communication from the Laravel backend to the Reverb server.

Notice:

- `reverb` is the Docker Compose service name.
- `8080` is the internal container port.
- Docker automatically resolves service names through its internal DNS.

**Do not replace `reverb` with the server IP here.** The API communicates with Reverb internally.

### 3.4 Frontend Configuration (Vite)

```env
VITE_API_BASE_URL=http://SERVER_IP:8081/api

VITE_REVERB_APP_KEY=ticketcenter-key
VITE_REVERB_HOST=SERVER_IP
VITE_REVERB_PORT=8082
VITE_REVERB_SCHEME=http
```

These variables configure how the browser communicates with the API and Reverb.

| Variable | Description |
|---|---|
| `VITE_API_BASE_URL` | Public API address |
| `VITE_REVERB_APP_KEY` | Reverb public application key |
| `VITE_REVERB_HOST` | Public server IP or domain |
| `VITE_REVERB_PORT` | Public Reverb port |
| `VITE_REVERB_SCHEME` | Connection protocol |

**Important: Vite build-time variables**

Unlike Laravel environment variables, `VITE_*` variables are embedded into the frontend during the build process.

Changing them in the deployment `.env` file does not automatically update an already-built frontend image.

You must rebuild the frontend image whenever these values change.

Also, never put `REVERB_APP_SECRET` or other private credentials inside a `VITE_*` variable.

---

### 3.5 Database Configuration

```env
DB_CONNECTION=sqlite
DB_DATABASE=/data/database.sqlite
```

This deployment uses SQLite instead of MySQL.

The database is stored in:

```text
/data/database.sqlite
```

The `/data` directory is mounted as a persistent Docker volume.

This means:

- Restarting containers does not delete the database.
- Recreating containers does not delete the database.
- Updating Docker images does not delete the database.

**Do not remove the `./data` directory unless you intend to remove the database.**

### 3.6 Laravel Session, Cache and Queue

```env
SESSION_DRIVER=database
CACHE_STORE=database
QUEUE_CONNECTION=database
BROADCAST_CONNECTION=reverb
```

| Variable | Purpose |
|---|---|
| `SESSION_DRIVER` | Stores sessions in the database |
| `CACHE_STORE` | Uses the database for caching |
| `QUEUE_CONNECTION` | Stores queued jobs in the database |
| `BROADCAST_CONNECTION` | Uses Reverb for real-time events |

The `queue` service processes jobs stored by Laravel.

### 3.7 Logging

```env
LOG_CHANNEL=stderr
LOG_LEVEL=warning
```

Logs are written to standard error, making them accessible through Docker:

```bash
docker compose logs -f api
```

### 3.8 Mail Configuration

```env
MAIL_MAILER=smtp
MAIL_HOST=YOUR_SMTP_HOST
MAIL_PORT=587
MAIL_USERNAME=YOUR_SMTP_USERNAME
MAIL_PASSWORD=YOUR_SMTP_PASSWORD
MAIL_FROM_ADDRESS=noreply@example.com
```

Configure these values using your actual SMTP provider.

For example, you can use Gmail SMTP, your hosting provider, or another SMTP service.

For production, use a real SMTP account and valid sender address.

### 3.9 Initial Administrator

```env
ADMIN_NAME="Admin"
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=CHANGE_THIS_PASSWORD
```

These variables are intended for initial administrator account creation.

The backend's startup/seeder implementation must read these variables and create the administrator if one does not already exist.

Use a strong password and change the example credentials before deployment.

---

## 4. Docker Compose Explanation

The `docker-compose.yml` defines four independent services.

### API

```yaml
api:
  image: mezouarwalid/tickets-center-api:latest
  restart: unless-stopped
  env_file: .env
  environment:
    RUN_MIGRATIONS: "true"
  ports:
    - "8081:8000"
  volumes:
    - ./data:/data
    - ./storage-app:/var/www/storage/app
```

Responsibilities:

- Runs the Laravel HTTP server.
- Handles API requests.
- Connects to SQLite.
- Executes database migrations.
- Provides the API to the frontend.

`RUN_MIGRATIONS=true` ensures that the API container is responsible for running database migrations.

Only this service should run migrations during normal startup.

### Queue Worker

```yaml
queue:
  image: mezouarwalid/tickets-center-api:latest
  restart: unless-stopped
  user: www-data
  working_dir: /var/www
  entrypoint:
    - php
    - artisan
    - queue:work
    - --tries=3
    - --timeout=90
  env_file: .env
  environment:
    RUN_MIGRATIONS: "false"
```

Responsibilities:

- Processes background jobs.
- Handles queued notifications and other asynchronous tasks.
- Retries failed jobs up to three times.

It shares the same database and application storage as the API.

It waits until the API passes its health check before starting.

### Reverb

```yaml
reverb:
  image: mezouarwalid/tickets-center-api:latest
  restart: unless-stopped
  user: www-data
  working_dir: /var/www
  entrypoint:
    - php
    - artisan
    - reverb:start
    - --host=0.0.0.0
    - --port=8080
  env_file: .env
  environment:
    RUN_MIGRATIONS: "false"
  ports:
    - "8082:8080"
```

Responsibilities:

- Runs Laravel Reverb.
- Handles WebSocket connections.
- Sends real-time events to connected clients.

The server listens on port `8080` inside the container.

Docker exposes it externally through port `8082`.

### Web

```yaml
web:
  image: mezouarwalid/tickets-center-web:latest
  restart: unless-stopped
  ports:
    - "8080:80"
  depends_on:
    - api
  env_file: .env
```

Responsibilities:

- Serves the React application through Nginx.
- Provides the user interface.
- Connects users to the API and Reverb.

Remember that the frontend's `VITE_*` configuration is embedded during its Docker image build, not dynamically loaded from `env_file`.

---

## 5. Persistent Storage

Two host directories are mounted into the containers.

```yaml
volumes:
  - ./data:/data
  - ./storage-app:/var/www/storage/app
```

| Host directory | Container directory | Purpose |
|---|---|---|
| `./data` | `/data` | SQLite database |
| `./storage-app` | `/var/www/storage/app` | Uploaded files and application storage |

These directories preserve important application data when containers are recreated.

Make sure the containers have appropriate permissions to read and write these directories.

---

## 6. Build and Publish Docker Images

The deployment uses two Docker images:

```text
mezouarwalid/tickets-center-api:latest
mezouarwalid/tickets-center-web:latest
```

Build the backend image from the API repository:

```bash
cd Ticket-Center-api

docker build -t mezouarwalid/tickets-center-api:latest .
docker push mezouarwalid/tickets-center-api:latest
```

Build the frontend image from the web repository:

Before building, configure the frontend's Vite variables using the production server address.

```bash
cd Ticket-Center-web

docker build -t mezouarwalid/tickets-center-web:latest .
docker push mezouarid/tickets-center-web:latest
```

Correct the image name in the commands to match your Docker Hub account:

```text
mezouarwalid/tickets-center-web:latest
```

The frontend build must receive its production `VITE_*` variables through its Docker build configuration.

---

## 7. Deployment

After building and publishing both images, return to the parent directory:

```bash
cd TC
```

### Download images

```bash
docker compose pull
```

### Start the application

```bash
docker compose up -d
```

### Check running containers

```bash
docker compose ps
```

### View logs

```bash
docker compose logs -f
```

View logs for an individual service:

```bash
docker compose logs -f api
docker compose logs -f web
docker compose logs -f queue
docker compose logs -f reverb
```

### Restart services

```bash
docker compose restart
```

### Update deployment

After publishing new Docker images:

```bash
docker compose pull
docker compose up -d
```

### Stop deployment

```bash
docker compose down
```

This stops and removes containers and the Compose network. It does not remove the bind-mounted `data` and `storage-app` directories.

---

## 8. Security Recommendations

Before deploying to production:

1. Set `APP_DEBUG=false`.
2. Generate a unique `APP_KEY`.
3. Generate a strong `REVERB_APP_SECRET`.
4. Change the default administrator password.
5. Never commit `.env` to Git.
6. Restrict access to the SQLite database and storage directories.
7. Do not expose the Reverb secret to the frontend.
8. Use HTTPS and secure WebSocket connections (`wss://`) when deploying behind a production reverse proxy.
9. Configure firewall rules to expose only the necessary public ports.
10. Back up the SQLite database and uploaded files regularly.

Add the following to `.gitignore`:

```gitignore
.env
data/
storage-app/
```

---

## 9. Troubleshooting

### API is not starting

```bash
docker compose logs -f api
```

Check database permissions, environment variables, and migrations.

### Frontend cannot communicate with API

Check:

```env
VITE_API_BASE_URL=http://SERVER_IP:8081/api
```

Make sure the server address is reachable from the browser.

### Reverb connection fails

Check the distinction between internal and public configuration:

```env
# Backend -> Reverb (Docker network)
REVERB_HOST=reverb
REVERB_PORT=8080

# Browser -> Reverb (host network)
VITE_REVERB_HOST=SERVER_IP
VITE_REVERB_PORT=8082
```

Both services must use the same Reverb application key.

### Queue jobs are not processed

```bash
docker compose logs -f queue
```

Verify that the queue worker is running and that `QUEUE_CONNECTION=database`.

### Database does not persist

Make sure the `./data` directory exists and is mounted correctly:

```bash
docker compose exec api ls -la /data
```

---

## 10. Quick Reference

| Task | Command |
|---|---|
| Pull images | `docker compose pull` |
| Start application | `docker compose up -d` |
| Stop application | `docker compose down` |
| Restart services | `docker compose restart` |
| Check status | `docker compose ps` |
| View all logs | `docker compose logs -f` |
| API logs | `docker compose logs -f api` |
| Queue logs | `docker compose logs -f queue` |
| Reverb logs | `docker compose logs -f reverb` |
| Execute Artisan | `docker compose exec api php artisan` |
| Run migrations manually | `docker compose exec api php artisan migrate --force` |

---

**Ticket Center – Production Docker Deployment**

Laravel API · React · Reverb · Docker Compose
