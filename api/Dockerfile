# Use official uv image with Python 3.14 with uv preinstalled
# (alpine is smaller, but longer to build and less compatible with setuptools-scm)
# https://docs.astral.sh/uv/guides/integration/docker/
FROM ghcr.io/astral-sh/uv:python3.14-trixie-slim

# Python environment variables:
# PYTHONDONTWRITEBYTECODE=1: Prevents Python from writing .pyc files (speeds up development and reduces container size)
# PYTHONUNBUFFERED=1: Prevents Python from buffering stdout/stderr (ensures log messages are output immediately)
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    UV_NO_DEV=1

# Copy the project into the image
ADD . /app

# Set work directory and install dependencies in a new environment
WORKDIR /app
# Sync the project, asserting the lockfile is up to date
RUN uv sync --locked

# Document that the container listens on internal port 8000
EXPOSE 8000

# App version and Sentry release, set by CI from the git tag
ARG APP_VERSION
ENV APP_VERSION=${APP_VERSION}

# Run migrations, collect static files, and start the server
CMD uv run python manage.py migrate && \
    uv run python manage.py collectstatic --noinput && \
    exec uv run gunicorn vj_api.asgi:application -w 1 -k uvicorn.workers.UvicornWorker --bind "0.0.0.0:8000"
