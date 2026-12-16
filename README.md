# Docker Hands-On Assignment

## Project Overview

This repository contains my Docker Hands-On Assignment, covering Docker fundamentals, image creation, container management, networking, volumes, and Docker Compose.

The assignment demonstrates how to build, run, manage, and connect containerized applications.

## Technologies Used

- Docker
- Docker Desktop
- Docker Compose
- Python
- Flask
- Nginx
- Redis
- Git and GitHub

## Project Structure

```text
docker-assignment-ashikha/
│
├── part-1/
├── part-2/
│   ├── static-site/
│   └── python-app/
├── part-3/
├── part-4/
├── part5/
│   ├── single-service/
│   └── guestbook/
│       ├── web/
│       ├── compose.yaml
│       └── .env.example
├── screenshots/
├── README.md
└── .gitignore
```

## Assignment Contents

### Part 1 – Docker Fundamentals

- Pulling and managing Docker images.
- Creating and managing containers.
- Running containers in interactive and detached modes.
- Inspecting container logs and statistics.

### Part 2 – Building Custom Docker Images

- Creating a static website using Nginx.
- Building a custom Python Flask application.
- Writing Dockerfiles.
- Using environment variables.
- Understanding Docker image layers and caching.
- Using `.dockerignore`.

### Part 3 – Docker Volumes and Bind Mounts

- Understanding container data persistence.
- Creating and managing named volumes.
- Using bind mounts.
- Testing read-only bind mounts.

### Part 4 – Docker Networking

- Understanding default Docker networks.
- Creating custom bridge networks.
- Enabling communication between containers.
- Connecting containers to multiple networks.
- Running a MySQL database container and accessing it from another container.

### Part 5 – Docker Compose

- Running an Nginx service using Docker Compose.
- Building a Flask application with Redis.
- Configuring custom networks and named volumes.
- Using healthchecks and service dependencies.
- Testing data persistence.
- Practising Docker Compose commands.

## Prerequisites

Install the following before running the projects:

- Docker Desktop
- Git
- Visual Studio Code

Make sure Docker Desktop is running.

## How to Run the Projects

### 1. Static Website – Part 2

Navigate to:

```bash
cd part-2/static-site
```

Build the image:

```bash
docker build -t static-site:v1 .
```

Run the container:

```bash
docker run -d -p 8081:80 --name static-web static-site:v1
```

Open: http://localhost:8081

### 2. Python Flask Application – Part 2

Navigate to:

```bash
cd part-2/python-app
```

Build the image:

```bash
docker build -t flask-app:v1 .
```

Run the container:

```bash
docker run -d -p 5000:5000 --name flask-web flask-app:v1
```

Open: http://localhost:5000

### 3. Nginx Using Docker Compose – Part 5

Navigate to:

```bash
cd part5/single-service
```

Start:

```bash
docker compose up -d
```

Open: http://localhost:8083

Stop and remove:

```bash
docker compose down
```

### 4. Flask and Redis Application – Part 5

Navigate to:

```bash
cd part5/guestbook
```

Create a local `.env` file using `.env.example` as a reference.

Build and start:

```bash
docker compose up -d --build
```

Check services:

```bash
docker compose ps
```

Open: http://localhost:5000

View logs:

```bash
docker compose logs -f web
```

Stop and remove containers:

```bash
docker compose down
```

Remove containers and persistent volumes:

```bash
docker compose down -v
```

## Data Persistence

The Flask and Redis application uses a named Docker volume to store visit-counter data. The data remains available after `docker compose down` and is deleted when `docker compose down -v` is executed.

## Screenshots

Screenshots demonstrating the commands, container outputs, network configurations, and browser results are available in the `screenshots/` folder.

## Author

**Name:** Ashikha

**Project:** Docker Hands-On Assignment
