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

## 📌 Prerequisite: Create a .env File

Before running Docker Compose, you must create a .env file in the root directory of your project.
If you’re unsure about setting up environment variables, refer to the [Installation & Setup Guide](https://github.com/amssdias/aerobox/wiki/Installation-&-Setup#2%EF%B8%8F%E2%83%A3-configure-environment-variables).

### 🔹 Required Environment Variables for Docker Compose

Below is a minimal .env file containing only the essential values needed for running the application with Docker Compose:

```env
# Database credentials
DB_USER=aerobox
DB_PASSWORD=supersecurepassword

# Django application secrets
SECRET_KEY=<my-very-secret-key>

# AWS S3 Configuration
AWS_ACCESS_KEY_ID=<my-aws-access-key>
AWS_SECRET_ACCESS_KEY=<my-aws-secret-key>
AWS_STORAGE_BUCKET_NAME=<my-s3-bucket>
AWS_S3_BUCKET_REGION=us-east-1

# Redis Configuration
REDIS_HOST=redis
REDIS_DB_CELERY=0

# Email configuration
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_PORT=587
EMAIL_HOST=<email-host>
EMAIL_HOST_USER=<email-host-user>
EMAIL_HOST_PASSWORD=<email-host-password>
DEFAULT_FROM_EMAIL=<default-from-email>

# Stripe API Keys
STRIPE_SECRET_KEY=my-stripe-secret-key
STRIPE_WEBHOOK_SECRET=my-stripe-webhook-secret
```

Replace <your-value> placeholders with actual values for your setup.

## Docker Compose Commands

### Build Only

```docker
docker-compose -f deployments/development/docker-compose.dev.yml build
```

### Build and Run the Containers

```docker
docker-compose -f deployments/development/docker-compose.dev.yml up
```

### Stop the Containers

```docker
docker-compose -f deployments/development/docker-compose.dev.yml stop
```