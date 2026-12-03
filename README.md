 <div align="center">

# Project 3 — CI/CD Pipeline

**Automated Docker Build and Deployment to AWS EC2**

A hands-on CI/CD project demonstrating automated application testing, Docker image publishing, and deployment using GitHub Actions.

[Overview](#overview) · [Architecture](#architecture) · [Pipeline](#pipeline-workflow) · [Screenshots](#screenshots) · [Deployment](#deployment) · [Security](#security)

[![Deploy Status](https://github.com/jlm-world/devops1.2-inventoryapi/actions/workflows/deploy.yml/badge.svg)](https://github.com/jlm-world/devops1.2-inventoryapi/actions/workflows/deploy.yml)

</div>

## Overview

This project demonstrates an automated CI/CD pipeline built for **Project 2 — Inventory API**.

The pipeline is triggered whenever code is pushed to the `main` branch of the Inventory API repository. GitHub Actions checks the application, builds a Docker image, publishes it to Docker Hub, and deploys the updated application to AWS EC2.

The actual application and deployment workflow are maintained in the [Project 2 repository](https://github.com/jlm-world/devops1.2-inventoryapi).

## Technology Stack

| Component | Technology |
|---|---|
| CI/CD Platform | GitHub Actions |
| Application | Flask REST API |
| Containerization | Docker |
| Container Registry | Docker Hub |
| Orchestration | Docker Compose |
| Cloud Platform | AWS EC2 |
| Remote Deployment | SSH |
| Operating System | Amazon Linux 2023 |

## Architecture

The pipeline connects GitHub, Docker Hub, and AWS EC2 to automate application deployment.

```mermaid
flowchart TD
    A["Developer pushes code"] --> B["GitHub Repository"]
    B --> C["GitHub Actions"]
    C --> D["Application Check"]
    D --> E["Build Docker Image"]
    E --> F["Push Image to Docker Hub"]
    F --> G["SSH into AWS EC2"]
    G --> H["Pull Latest Image"]
    H --> I["Restart Containers"]
    I --> J["Updated Inventory API"]
```

## Pipeline Workflow

| Stage | Action |
|---|---|
| Trigger | Push to `main` |
| Checkout | Retrieves application source code |
| Application Check | Installs dependencies and verifies the Flask app loads |
| Build | Builds the Docker image |
| Publish | Pushes the image to Docker Hub |
| Deploy | Connects to EC2 through SSH |
| Update | Pulls the latest image and restarts containers |

### How It Works

1. A code change is pushed to the Project 2 repository.
2. GitHub Actions automatically starts the workflow.
3. The application is checked for basic loading errors.
4. Docker builds a new application image.
5. The image is published to Docker Hub.
6. GitHub Actions connects to the EC2 instance using SSH.
7. EC2 retrieves the latest Compose configuration and Docker image.
8. Docker Compose recreates the application container using the updated image.

## Screenshots

**GitHub Actions — Successful Deployment**

![CI/CD Pipeline](./screenshots/cicd.png)

*Green checks indicate successful pipeline execution.*

## Docker Hub

The application image is published to:

[mfraj1/inventory-api](https://hub.docker.com/r/mfraj1/inventory-api)

Image tag: `latest`

## Deployment Environment

| Component | Configuration |
|---|---|
| Cloud Provider | AWS |
| Compute | EC2 |
| Operating System | Amazon Linux 2023 |
| Container Runtime | Docker |
| Deployment Method | GitHub Actions over SSH |
| Application Port | 5000 |

**Live API:** [http://16.4.36.59:5000/products](http://16.4.36.59:5000/products)

## Security

- Docker Hub credentials are stored in GitHub repository secrets.
- EC2 connection details are stored as GitHub secrets.
- SSH is used for remote deployment.
- No passwords or private SSH keys are hardcoded in the workflow.

The workflow uses the following repository secrets:

- `DOCKER_USERNAME`
- `DOCKER_PASSWORD`
- `EC2_HOST`
- `EC2_SSH_KEY`

## What I Learned

Through this project, I gained hands-on experience with:

- Understanding CI/CD pipeline stages.
- Automating workflows using GitHub Actions.
- Building and publishing Docker images.
- Managing container deployments on AWS EC2.
- Using SSH for automated remote deployment.
- Managing deployment credentials through GitHub secrets.

## Related Project

**Project 2 — Inventory API**

[View the application source code and actual deployment workflow](https://github.com/jlm-world/devops1.2-inventoryapi)

The CI/CD workflow is maintained in `.github/workflows/deploy.yml` inside the Project 2 repository.

## Project Status

**Completed**

The automated application check, Docker image build, Docker Hub publishing, and AWS EC2 deployment workflow have been implemented and tested.

This project is part of my hands-on DevOps portfolio.
