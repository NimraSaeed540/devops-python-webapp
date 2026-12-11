# DevOps Python Web App

![CI](https://github.com/NimraSaeed540/devops-python-webapp/actions/workflows/ci.yml/badge.svg)

A simple Python web application containerized with Docker, version-controlled with Git, tested automatically with a GitHub Actions CI pipeline, and published on Docker Hub.

## What it does
- `/` returns a welcome page
- `/health` returns `{"status": "ok"}` (used for health checks)

## Run locally
```bash
python3 app.py
```

## Run from Docker Hub
```bash
docker run -d -p 8000:8000 nimrasaeed/devops-webapp:v1
```

## Build and Run locally with Docker
```bash
docker build -t devops-webapp .
docker run -d -p 8000:8000 --name webapp devops-webapp
```

Open http://localhost:8000

## Tools used
Python, Docker, Git, GitHub, Linux (Ubuntu on WSL)
