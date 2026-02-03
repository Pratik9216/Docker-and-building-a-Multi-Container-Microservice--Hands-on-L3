# Flask Redis Counter Application

A simple web application that tracks page visits using Flask and Redis, containerized with Docker Compose.

## Overview

This application demonstrates how to use Flask with Redis as a caching backend. Every time you visit the home page, the counter increments by one and persists the count in Redis.

## Features

- **Flask Web Server**: Simple Python web framework serving HTTP requests
- **Redis Cache**: In-memory data store for tracking page hit counts
- **Docker Compose**: Orchestrates both Flask and Redis containers
- **Persistent Data**: Counts are stored in Redis and persist across container restarts

## Project Structure

```
hands-on-l3/
├── app.py                 # Flask application
├── requirements.txt       # Python dependencies
├── Dockerfile            # Docker image configuration
├── compose.yaml          # Docker Compose configuration
└── README.md            # This file
```

## Prerequisites

- Docker Desktop (with Docker Compose)
- Windows, macOS, or Linux

## Installation & Setup

1. **Navigate to the project directory**:
   ```bash
   cd "e:\Cloud Computing\Hands-On L3\hands-on-l3"
   ```

2. **Build the Docker image**:
   ```bash
   docker build -t hands-on-l3-web .
   ```

## Running the Application

Start the application with Docker Compose:

```bash
docker compose up
```

This will:
1. Build the Flask web application image (if not already built)
2. Create a network for the containers
3. Start the Redis container
4. Start the Flask application container

The application will be accessible at: **`http://localhost:8000/`**

### Stop the Application

Press `Ctrl+C` in the terminal, or run:

```bash
docker compose down
```

## How It Works

### Flask Application (`app.py`)

The Flask app has one endpoint:

- **`GET /`**: Returns the current hit count with a greeting message

The application:
1. Connects to Redis on startup
2. Increments a counter each time the root path is accessed
3. Returns: `"Hello World! I have been seen {count} times."`

### Redis Connection

- **Host**: `redis` (Docker container name)
- **Port**: `6379` (default Redis port)
- **Key**: `hits` (stores the visit count)

## Docker Architecture

### Services

**`web`** - Flask application
- Image: Built from local Dockerfile
- Ports: `8000:5000` (host:container)
- Depends on: `redis` service

**`redis`** - Redis in-memory database
- Image: `redis:alpine` (lightweight Redis)
- Ports: Internal only (not exposed)

## Troubleshooting

### Flask cannot import 'app'
Ensure `app.py` is in the `hands-on-l3` directory alongside the Dockerfile.

### Connection refused to Redis
Redis must be running. Check that both containers are created:
```bash
docker compose ps
```

### Port 8000 already in use
Change the port mapping in `compose.yaml`:
```yaml
ports:
  - "9000:5000"  # Use 9000 instead
```

## Dependencies

### Python (in Docker)
- **Flask**: Web framework
- **Redis**: Python Redis client library

### System
- **Python 3.7 Alpine**: Lightweight Python runtime
- **Redis Alpine**: Lightweight Redis server

## Development

### Viewing Logs

**Flask logs**:
```bash
docker compose logs web
```

**Redis logs**:
```bash
docker compose logs redis
```

**Real-time logs**:
```bash
docker compose logs -f
```

### Rebuilding the Image

If you modify `app.py` or `requirements.txt`:

```bash
docker compose down
docker build --no-cache -t hands-on-l3-web .
docker compose up
```

Or use:
```bash
docker compose up --build
```

## Configuration

Edit `compose.yaml` to customize:
- Ports
- Environment variables
- Container names
- Resource limits

Edit `Dockerfile` to:
- Change Python version
- Add additional system packages
- Modify the working directory


