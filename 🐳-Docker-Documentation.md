# 🐳 Dockerfile

This document explains the structure and usage of the Dockerfile located in the `deployments/development/` directory for building and running the Django project in a Docker container.

## Dockerfile

```dockerfile
FROM python:3.9-slim-bullseye

WORKDIR /usr/src/app

RUN pip install pipenv

# Copy the Pipfile and Pipfile.lock
COPY Pipfile Pipfile.lock ./

# Install all packages (including development packages) system-wide
RUN pipenv install --dev --system

# Copy app
COPY . .

ENV DJANGO_SETTINGS_MODULE=config.settings.settings_development

EXPOSE 8000

CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
```

### Dockerfile Breakdown

- `FROM python:3.9-slim-bullseye`: Uses a smaller version of the Debian Bullseye image (slim), reducing image size while maintaining compatibility with most Python packages.

- `WORKDIR /usr/src/app`: Sets the working directory inside the container, where your application code will reside.

- `RUN pip install pipenv`: Installs pipenv, a Python dependency manager, to handle dependencies efficiently.

- `COPY Pipfile Pipfile.lock ./`: Copies the Pipfile and Pipfile.lock into the container to ensure that the correct dependencies are installed.

- `RUN pipenv install --dev --system`: Installs both regular and development dependencies globally (--system flag), making them available to the entire system (not just the virtual environment). The --dev flag ensures that development dependencies are included.

- `COPY . .`: Copies the entire application code (excluding files in .dockerignore) into the container.

- `ENV DJANGO_SETTINGS_MODULE=config.settings.settings_development`: Sets the environment variable to use the development settings for Django.

- `EXPOSE 8000`: Exposes port 8000 to allow access to the Django development server.

- `CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]`: Runs the Django development server, accessible from any IP (0.0.0.0) on port 8000.

### How to Build and Run the Docker Container

```shell
docker build -f deployments/development/Dockerfile -t aerobox .
docker run -p 8000:8000 aerobox
```

# 🐳 Docker Compose Documentation

This section explains the setup and usage of the docker-compose.yml file for running the Django application alongside its dependencies in a Docker environment.

## Prerequisite: Create a .env File

Before running Docker Compose, create a .env file in the root directory of your project with the following variables:

```env
# Database credentials
DB_USER=<your-postgres-user>
DB_PASSWORD=<your-postgres-password>

# Django application secrets
SECRET_KEY=<your-django-secret-key>

# AWS S3 Configuration (if applicable)
AWS_ACCESS_KEY_ID=<your-aws-access-key-id>
AWS_SECRET_ACCESS_KEY=<your-aws-secret-access-key>
AWS_STORAGE_BUCKET_NAME=<your-s3-bucket-name>
AWS_S3_BUCKET_REGION=<your-s3-bucket-region>
AWS_S3_BUCKET_FOLDER=<your-s3-bucket-folder>

# Email MailTrap settings
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=sandbox.smtp.mailtrap.io
EMAIL_HOST_USER=api
EMAIL_HOST_PASSWORD=<email-host-password>
DEFAULT_FROM_EMAIL=noreply@demomailtrap.com

# Redis
REDIS_PROTOCOL=redis
REDIS_PASSWORD=myredispassword
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_DB_CELERY=0

# CSRF AND CORS
CSRF_TRUSTED_ORIGINS=http://localhost.com,https://localhost.com
CORS_ALLOWED_ORIGINS=http://localhost.com,https://localhost.com

# STRIPE KEYS
STRIPE_SECRET_KEY=<your-stripe-secret-key>
```

Replace <your-value> placeholders with actual values for your setup.

## Docker Compose Commands

### Build Only

```docker
docker-compose -f docker-compose.dev.yml build
```

### Build and Run the Containers

```docker
docker-compose -f docker-compose.dev.yml up
```

### Stop the Containers

```docker
docker-compose -f docker-compose.dev.yml stop
```