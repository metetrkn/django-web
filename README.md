# Django Sample Project

A production-ready Django 5 project organized with a settings package, Poetry (preferred) or pip, PostgreSQL, optional AWS S3 storage, and basic apps for core pages, mail, and photos.

- Project module: `configuration`
- Django apps: `apps.core`, `apps.mail`, `apps.photo`
- Admin URL: `/supadmin/`
- Default locale: `sv` (Swedish), TZ: `Europe/Stockholm`

## Prerequisites
- Python 3.10–3.12
- PostgreSQL 13+
- Node is NOT required (no frontend build step)

## Quickstart

### 1) Clone and environment
```bash
# Copy environment template
cp .env.example .env
# Edit .env with your secrets (see Environment variables)
```

### 2) Install dependencies

Using Poetry (recommended):
```bash
pip install poetry
poetry install
```

Using pip/venv:
```bash
python -m venv .venv
. .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 3) Database and static
```bash
# Run migrations
poetry run python manage.py migrate  # or: python manage.py migrate

# Create a superuser (optional)
poetry run python manage.py createsuperuser

# Collect static (needed for prod; optional for dev)
poetry run python manage.py collectstatic --noinput
```

### 4) Run the server (development)
```bash
# DJANGO_ENV defaults to development via configuration/settings/__init__.py
poetry run python manage.py runserver 0.0.0.0:8000
```
Visit:
- Site: http://127.0.0.1:8000/
- Admin: http://127.0.0.1:8000/supadmin/

## Environment variables
This project expects configuration via `.env`. Key variables include:

- SECRET_KEY
- DJANGO_ENV: `development` or `production`
- PostgreSQL (development defaults exist):
  - DB_NAME_DEV, DB_USER_DEV, DB_PASSWORD_DEV, DB_HOST_DEV, DB_PORT_DEV
- AWS (used in production for S3 via `django-storages`):
  - AWS_ACCESS_KEY_ID
  - AWS_SECRET_ACCESS_KEY
  - AWS_STORAGE_BUCKET_NAME
  - AWS_S3_REGION_NAME (optional)
  - AWS_QUERYSTRING_AUTH (optional)

Use `.env.example` as a starting point.

## Project layout
- `configuration/`
  - `settings/` with `base.py`, `development.py`, `production.py`
  - `urls.py`, `wsgi.py`
- `apps/`
  - `core/` main site pages and context processors
  - `mail/` contact/email features
  - `photo/` photo management and related commands
- `manage.py` entry point

## Tooling
- Formatter: Black
- Import sorter: isort
- Linters: flake8, pylint
- Tests: pytest, pytest-django
- Misc: autoflake, mypy, vulture

Use Make targets (Poetry is assumed inside commands):
```bash
make quality-format     # format with black & isort
make quality-lint       # run linters and static checks
make quality-check-all  # full suite
```

## Running tests
```bash
poetry run pytest
```

## Static and media
- Development: served by Django as defined in `configuration/urls.py`
- Production: collected into `staticfiles/` via `collectstatic`
- S3 can be used for static/media when `AWS_*` variables are provided

## Deployment notes
- Gunicorn entry: `configuration.wsgi:application`
  - Procfile currently has `web: gunicorn myproject.wsgi:application`. If deploying to Heroku/EB, ensure it points to `configuration.wsgi:application`.
- `buildspec.yml` shows an AWS CodeBuild flow using Poetry, running migrations and collectstatic, and producing `app.zip`.
- Whitenoise is available; when serving static via a traditional server (Nginx) or S3, configure accordingly in production settings.

## Common commands
```bash
# Migrations
poetry run python manage.py makemigrations
poetry run python manage.py migrate

# Superuser
poetry run python manage.py createsuperuser

# Collect static
poetry run python manage.py collectstatic --noinput
```

## Troubleshooting
- SECRET_KEY must be set; `configuration/settings/base.py` will raise an error if missing.
- PostgreSQL: confirm connection vars (dev defaults exist). Ensure server is running and accessible.
- Admin not accessible: verify `ALLOWED_HOSTS` in `development.py` or prod settings.

## License
See `LICENSE`.
