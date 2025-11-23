# Docker Setup Guide

This project uses Docker to containerize all services including the Laravel application, Nginx web server, and PostgreSQL database.

## Architecture

- **app**: PHP 8.2-FPM container running Laravel application
- **nginx**: Nginx web server serving the application
- **postgres**: PostgreSQL 16 database

## Prerequisites

- Docker Engine 20.10+
- Docker Compose 2.0+

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/MaherElshimy/qr-tag.git
cd qr-tag
```

### 2. Configure Environment

Copy the example environment file:

```bash
cp .env.example .env
```

Update the `.env` file with your configuration:

```env
APP_NAME=QR-Tag
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost

DB_CONNECTION=pgsql
DB_HOST=postgres
DB_PORT=5432
DB_DATABASE=laravel
DB_USERNAME=postgres
DB_PASSWORD=postgres

APP_PORT=80
```

### 3. Build and Start Containers

```bash
docker compose up -d --build
```

This will:
- Build the PHP application container
- Start PostgreSQL database
- Start PHP-FPM application
- Start Nginx web server

### 4. Install Dependencies and Setup

```bash
docker compose exec app composer install

docker compose exec app npm install

docker compose exec app php artisan key:generate

docker compose exec app php artisan migrate

docker compose exec app php artisan db:seed
```

### 5. Access the Application

Open your browser and navigate to:

```
http://localhost
```

## Docker Commands

### Start Services

```bash
docker compose up -d
```

### Stop Services

```bash
docker compose down
```

### Stop and Remove Volumes (⚠️ This will delete database data)

```bash
docker compose down -v
```

### View Logs

```bash
docker compose logs -f

docker compose logs -f app
docker compose logs -f nginx
docker compose logs -f postgres
```

### Execute Commands in Containers

```bash
docker compose exec app php artisan [command]
docker compose exec app composer [command]
docker compose exec app npm [command]

docker compose exec postgres psql -U postgres -d laravel

docker compose exec app sh
docker compose exec nginx sh
```

### Rebuild Containers

```bash
docker compose build --no-cache

docker compose build --no-cache app
```

## Laravel Artisan Commands

Run Laravel commands through Docker:

```bash
docker compose exec app php artisan migrate
docker compose exec app php artisan migrate:fresh
docker compose exec app php artisan migrate:rollback

docker compose exec app php artisan cache:clear
docker compose exec app php artisan config:clear
docker compose exec app php artisan route:clear
docker compose exec app php artisan view:clear

docker compose exec app php artisan make:controller ControllerName
docker compose exec app php artisan make:model ModelName
docker compose exec app php artisan make:migration create_table_name

docker compose exec app php artisan queue:work

docker compose exec app php artisan test
```

## Development Workflow

### Making Code Changes

Code changes are automatically reflected since the project directory is mounted as a volume. However, you may need to:

1. **Clear caches after config changes:**
   ```bash
   docker compose exec app php artisan config:clear
   ```

2. **Rebuild assets:**
   ```bash
   docker compose exec app npm run dev
   # or for production
   docker compose exec app npm run build
   ```

### Database Management

**Access PostgreSQL CLI:**
```bash
docker compose exec postgres psql -U postgres -d laravel
```

**Backup Database:**
```bash
docker compose exec postgres pg_dump -U postgres laravel > backup.sql
```

**Restore Database:**
```bash
docker compose exec -T postgres psql -U postgres laravel < backup.sql
```

## Production Deployment

### 1. Update Environment Variables

Set `APP_ENV=production` and `APP_DEBUG=false` in `.env`:

```env
APP_ENV=production
APP_DEBUG=false
APP_URL=https://yourdomain.com
```

### 2. Optimize Application

```bash
docker compose exec app php artisan config:cache
docker compose exec app php artisan route:cache
docker compose exec app php artisan view:cache
docker compose exec app composer install --optimize-autoloader --no-dev
docker compose exec app npm run build
```

### 3. Security

- Change default database passwords
- Use strong `APP_KEY`
- Enable HTTPS (use reverse proxy like Traefik or configure SSL in Nginx)
- Review file permissions

## Troubleshooting

### Port Already in Use

If port 80 is already in use, change `APP_PORT` in `.env`:

```env
APP_PORT=8080
```

Then restart:
```bash
docker compose down
docker compose up -d
```

### Permission Issues

Fix storage and cache permissions:

```bash
docker compose exec app chmod -R 775 storage bootstrap/cache
docker compose exec app chown -R www-data:www-data storage bootstrap/cache
```

### Database Connection Issues

1. Check if PostgreSQL is running:
   ```bash
   docker compose ps postgres
   ```

2. Check database logs:
   ```bash
   docker compose logs postgres
   ```

3. Verify `.env` database credentials match `docker compose.yml`

### Clear All Caches

```bash
docker compose exec app php artisan optimize:clear
```

### Rebuild Everything

```bash
docker compose down -v
docker compose build --no-cache
docker compose up -d
```

## File Structure

```
.
├── docker/
│   ├── nginx/
│   │   └── nginx.conf          # Nginx configuration
│   └── php/
│       └── local.ini           # PHP configuration
├── Dockerfile                  # PHP application image
├── docker compose.yml          # Docker Compose configuration
├── .dockerignore              # Files to exclude from Docker build
└── docker-entrypoint.sh       # Container startup script
```

## Additional Resources

- [Laravel Documentation](https://laravel.com/docs)
- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

