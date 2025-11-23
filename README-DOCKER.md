# 🐳 Professional Docker Setup for QR-Tag

This project is fully containerized using Docker, providing a professional development and production environment.

## 🚀 Quick Start

```bash
# 1. Clone and navigate to project
git clone https://github.com/MaherElshimy/qr-tag.git
cd qr-tag

# 2. Copy environment file
cp .env.example .env

# 3. Build and start all services
docker compose up -d --build

# 4. Install dependencies and setup
docker compose exec app composer install
docker compose exec app npm install
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate

# 5. Access the application
# Open http://localhost:8080 in your browser
# (Port 8080 is used because port 80 is typically in use)
```

## 📋 Services

| Service | Description | Port |
|---------|-------------|------|
| **app** | PHP 8.2-FPM with Laravel | 9000 (internal) |
| **nginx** | Nginx web server | 80 |
| **postgres** | PostgreSQL 16 database | 5432 |

## 🛠️ Common Commands

### Start/Stop Services

```bash
# Start all services
docker compose up -d

# Stop all services
docker compose down

# View logs
docker compose logs -f

# Restart a specific service
docker compose restart app
```

### Laravel Commands

```bash
# Artisan commands
docker compose exec app php artisan [command]

# Examples:
docker compose exec app php artisan migrate
docker compose exec app php artisan make:controller UserController
docker compose exec app php artisan cache:clear
```

### Database Access

```bash
# PostgreSQL CLI
docker compose exec postgres psql -U postgres -d laravel

# Backup database
docker compose exec postgres pg_dump -U postgres laravel > backup.sql
```

### Development

```bash
# Install new Composer package
docker compose exec app composer require package/name

# Install new NPM package
docker compose exec app npm install package-name

# Run NPM dev server
docker compose exec app npm run dev

# Run tests
docker compose exec app php artisan test
```

## 📁 Project Structure

```
qr-tag/
├── docker/
│   ├── nginx/
│   │   └── nginx.conf          # Nginx configuration
│   └── php/
│       └── local.ini           # PHP settings
├── Dockerfile                  # PHP application image
├── docker-compose.yml          # Services orchestration
├── docker-entrypoint.sh        # Container initialization
├── .dockerignore              # Build exclusions
└── DOCKER.md                  # Detailed documentation
```

## 🔧 Configuration

### Environment Variables

Key variables in `.env`:

```env
APP_NAME=QR-Tag
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8080
APP_PORT=8080

DB_CONNECTION=pgsql
DB_HOST=postgres
DB_PORT=5432
DB_DATABASE=laravel
DB_USERNAME=postgres
DB_PASSWORD=postgres
```

### Changing Ports

To use a different port (e.g., 8080), update `.env`:

```env
APP_PORT=8080
```

Then restart:
```bash
docker-compose down
docker-compose up -d
```

## 🐛 Troubleshooting

### Permission Issues

```bash
docker compose exec app chmod -R 775 storage bootstrap/cache
docker compose exec app chown -R www-data:www-data storage bootstrap/cache
```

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

### View Service Logs

```bash
# All services
docker compose logs -f

# Specific service
docker compose logs -f app
docker compose logs -f nginx
docker compose logs -f postgres
```

## 📚 More Information

For detailed documentation, see [DOCKER.md](./DOCKER.md)

## 🎯 Production Deployment

1. Set `APP_ENV=production` and `APP_DEBUG=false`
2. Generate strong `APP_KEY`
3. Change database passwords
4. Run optimization commands:
   ```bash
   docker compose exec app php artisan config:cache
   docker compose exec app php artisan route:cache
   docker compose exec app php artisan view:cache
   docker compose exec app composer install --optimize-autoloader --no-dev
   docker compose exec app npm run build
   ```
5. Configure HTTPS (use reverse proxy or SSL in Nginx)

---

**Happy Coding! 🚀**

