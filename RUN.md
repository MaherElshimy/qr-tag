# How to Run the Project

## Prerequisites
- PHP 8.2 or higher
- Composer
- Node.js and npm
- Docker and Docker Compose

## Step-by-Step Setup

### 1. Start PostgreSQL Database with Docker

```bash
docker-compose up -d
```

This will start the PostgreSQL container in the background. Verify it's running:

```bash
docker-compose ps
```

### 2. Install PHP Dependencies

```bash
composer install
```

### 3. Install Node Dependencies

```bash
npm install
```

### 4. Configure Environment

The `.env` file should already exist. Make sure it has:

```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=laravel
DB_USERNAME=postgres
DB_PASSWORD=postgres
```

**Note:** If you're running Laravel locally (not in Docker), use `DB_HOST=127.0.0.1`. If Laravel is also in Docker, use `DB_HOST=postgres`.

### 5. Generate Application Key (if not already done)

```bash
php artisan key:generate
```

### 6. Run Database Migrations

```bash
php artisan migrate
```

### 7. Start the Development Server

**Option A: Using Laravel's built-in server**
```bash
php artisan serve
```
The application will be available at: http://localhost:8000

**Option B: Using the dev script (includes queue, logs, and Vite)**
```bash
composer run dev
```
This runs the server, queue worker, logs, and Vite dev server concurrently.

**Option C: Using Vite for frontend assets**
In one terminal:
```bash
php artisan serve
```

In another terminal:
```bash
npm run dev
```

## Useful Commands

### Docker Commands
```bash
# Start PostgreSQL
docker-compose up -d

# Stop PostgreSQL
docker-compose down

# View PostgreSQL logs
docker-compose logs postgres

# Access PostgreSQL CLI
docker-compose exec postgres psql -U postgres -d laravel
```

### Laravel Commands
```bash
# Clear configuration cache
php artisan config:clear

# Clear all caches
php artisan cache:clear
php artisan route:clear
php artisan view:clear

# Run migrations
php artisan migrate

# Run migrations with seeders
php artisan migrate --seed

# Create a new migration
php artisan make:migration create_table_name

# Run tests
php artisan test
```

## Troubleshooting

### Database Connection Issues
- Make sure PostgreSQL container is running: `docker-compose ps`
- Check if port 5432 is available: `netstat -tuln | grep 5432`
- Verify `.env` database credentials match `docker-compose.yml`

### Permission Issues
```bash
# Fix storage and cache permissions
sudo chmod -R 775 storage bootstrap/cache
sudo chown -R $USER:www-data storage bootstrap/cache
```

### Port Already in Use
If port 8000 is in use, specify a different port:
```bash
php artisan serve --port=8080
```

