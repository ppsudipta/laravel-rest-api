# Versioned Task Management REST API | Laravel & Sanctum

Authenticated task management with two API versions, user-scoped queries, validation and token authentication. Both versions now require authentication — a deliberate breaking security change for previously public v1 routes.

## API
- POST /api/auth/register and /api/auth/login (rate limited)
- GET /api/v1/tasks and /api/v2/tasks, with per-owner listings
- POST /api/v1/tasks and /api/v2/tasks
- GET, PUT, DELETE /api/v1/tasks/{id} and /api/v2/tasks/{id}
- PATCH /api/v1/tasks/{id}/complete and /api/v2/tasks/{id}/complete
- POST /api/auth/logout

Clients send the Sanctum token using the Bearer authorization header. Cross-account operations return 404 to avoid disclosing resource existence. Feature tests cover authenticated CRUD, invalid input and cross-account denial.

## Run
```sh
composer install
cp .env.example .env
php artisan key:generate
# Configure an isolated development database.
php artisan migrate
php artisan test
php artisan serve
```

[Release operations](docs/release-operations.md) · [CI quality gate](.github/workflows/validate.yml)

Independent application implementation; a production deployment requires environment-specific controls and reviewed tests.
