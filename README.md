## Overview

This project demonstrates a basic DevOps workflow:
containerization, CI pipeline, and automated deployment.

## Stack

- FastAPI
- Docker
- GitHub Actions

## CI/CD Flow

1. Developer pushes code to main
2. GitHub Actions triggers pipeline
3. Docker image is built
4. Image is deployed using Docker Compose

## Run locally

docker compose up --build
