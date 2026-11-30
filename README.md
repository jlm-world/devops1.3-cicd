# Project 3 — CI/CD Pipeline

Automated deployment pipeline for the Inventory API (Project 2) using GitHub Actions and AWS EC2.

## How it works

Whenever I push code to the `main` branch, the pipeline kicks off. It runs a quick test to make sure the app loads, builds a new Docker image, pushes it to Docker Hub, and then uses SSH to log into my EC2 server and restart the containers.

## Pipeline Steps

1. Checkout code.
2. Run a basic test (`python -c "import app"`) to catch syntax errors.
3. Build the Docker image.
4. Push to Docker Hub (`mfraj1/inventory-api:latest`).
5. SSH into EC2, pull the new image, and run `docker-compose up -d`.

## Live Link

The API is running on AWS here: 
http://3.111.37.122:5000/products

## Screenshot

<img src="screenshots/cicd.png" width="600" alt="GitHub Actions pipeline" />

*(Green checks mean the deployment worked)*

## Secrets

I had to add these to GitHub to make it work without hardcoding passwords:
- `DOCKER_USERNAME`
- `DOCKER_PASSWORD`
- `EC2_HOST`
- `EC2_SSH_KEY`

## Stack

GitHub Actions, Docker, Docker Hub, AWS EC2, SSH.

---
Status: Completed 