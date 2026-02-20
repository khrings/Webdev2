# Task Manager API

A RESTful API built with Symfony and API Platform for managing tasks.

## Requirements

- PHP 8.2 or higher
- Composer
- Docker & Docker Compose
- Symfony CLI (optional but recommended)

## Setup Instructions

### 1. Clone the Repository

```bash
git clone <repository-url>
cd task-manager-api
```

### 2. Install Dependencies

```bash
composer install
```

### 3. Environment Configuration

Copy the `.env` file and configure your environment variables if needed:

```bash
cp .env .env.local
```

The default configuration includes:
- MySQL database connection on port 3307
- Development environment settings
- Database credentials

### 4. Start Docker Services

Start the MySQL database and PhpMyAdmin using Docker Compose:

```bash
docker-compose up -d
```

This will start:
- **MySQL 8.0** on port `3307`
- **PhpMyAdmin** on port `8080` (accessible at http://localhost:8080)

### 5. Create Database Schema

Run the migrations to create the database schema:

```bash
symfony console doctrine:migrations:migrate
```

Or if not using Symfony CLI:

```bash
php bin/console doctrine:migrations:migrate
```

### 6. Start the Development Server

Using Symfony CLI:

```bash
symfony server:start
```

Or using PHP built-in server:

```bash
php -S localhost:8000 -t public/
```

The API will be available at `http://localhost:8000`

## API Documentation

Once the server is running, access the API documentation at:

- **API Docs**: http://localhost:8000/api
- **OpenAPI Spec**: http://localhost:8000/api/docs.json

## Database Access

Access PhpMyAdmin to manage the database:

- **URL**: http://localhost:8080
- **Server**: `mysql`
- **Username**: `root`
- **Password**: `khringproj_root_password`

Or use the application user:
- **Username**: `khringproj_user`
- **Password**: `khringproj_password`
- **Database**: `task_manager_api`

## Development Commands

### Create a New Entity

```bash
symfony console make:entity
```

### Generate Migration

```bash
symfony console make:migration
```

### Run Migrations

```bash
symfony console doctrine:migrations:migrate
```

### Clear Cache

```bash
symfony console cache:clear
```

## Testing

Run the test suite:

```bash
php bin/phpunit
```

## Project Structure

```
task-manager-api/
├── config/             # Configuration files
├── migrations/         # Database migrations
├── public/             # Web server document root
├── src/
│   ├── Controller/     # API controllers
│   ├── Entity/         # Doctrine entities
│   └── Repository/     # Entity repositories
├── templates/          # Twig templates
├── tests/              # Test files
└── var/                # Cache and logs
```

## Technology Stack

- **Framework**: Symfony 7.x
- **API**: API Platform
- **ORM**: Doctrine
- **Database**: MySQL 8.0
- **Asset Management**: AssetMapper
- **Frontend**: Stimulus & Turbo

## Troubleshooting

### Port Conflicts

If port 3307 or 8080 is already in use, modify the ports in `docker-compose.yaml`:

```yaml
services:
  mysql:
    ports:
      - "3307:3306"  # Change 3307 to another port
```

### Database Connection Issues

Ensure Docker containers are running:

```bash
docker-compose ps
```

Check the database connection in `.env`:

```
DATABASE_URL="mysql://khringproj_user:khringproj_password@127.0.0.1:3307/task_manager_api?serverVersion=8.0.44&charset=utf8mb4"
```

### Clear Cache After Configuration Changes

```bash
symfony console cache:clear
```

## License

This project is for educational purposes.
