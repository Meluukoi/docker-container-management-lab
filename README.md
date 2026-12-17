# Docker Container Management Lab

## Overview

A hands-on Docker lab covering container deployment, custom image creation,
networking, persistent storage, multi-container applications, troubleshooting,
and security fundamentals.

## Environment

- Windows 11
- WSL 2 and Ubuntu 24.04 LTS
- Docker Desktop
- Docker Compose
- NGINX (Alpine Linux)

## Architecture

Browser (localhost:8082)
    |
NGINX Gateway (reverse proxy)
    |
Docker Compose Network
    |
Custom NGINX Web Service

Only the gateway publishes a host port. The backend communicates through
the Compose network without a published host port.

## Practical Exercises

- Pulled and executed container images.
- Managed container creation, startup, shutdown, and logs.
- Created a custom Dockerfile and built a version-tagged image.
- Configured a user-defined bridge network.
- Verified bidirectional container communication using DNS names.
- Demonstrated persistent data using a named Docker volume.
- Deployed a two-service Docker Compose application.
- Configured an NGINX reverse proxy and read-only bind mount.
- Simulated application outages and verified service recovery.
- Tested container privilege and isolation controls.

## Troubleshooting

| Incident | Investigation | Resolution |
| --- | --- | --- |
| Docker CLI not recognized | Executable and PATH inspection | Refreshed session PATH |
| Docker API connection failure | Client, context, and engine verification | Waited for engine initialization |
| Standalone web server outage | Container status and logs | Restarted container; HTTP 200 verified |
| Backend service outage | curl timeout and NGINX 499 log | Restarted backend; HTTP 200 verified |

The backend outage produced curl error 28 and an NGINX 499 log entry,
rather than the initially anticipated HTTP 502 response.

## Security Validation

An isolated temporary container was used to verify the following controls:

| Control | Observed result |
| --- | --- |
| Non-root execution | UID 65534 |
| Effective capabilities | All dropped |
| Capability bounding set | All dropped |
| No new privileges | Enabled |
| Network isolation | Loopback interface only |
| Read-only root filesystem | Write attempt denied |

These tests demonstrate foundational security controls, not a fully
hardened production deployment.

## Reproduce the Compose Application

Requirements: Docker Engine and Docker Compose.

    docker compose config --quiet
    docker compose up -d --build
    docker compose ps

Open http://localhost:8082 to view the application.

To verify HTTP connectivity:

    curl -I http://localhost:8082

## Project Files

- Dockerfile: custom web image build instructions.
- index.html: demonstration website.
- compose.yaml: multi-container application definition.
- gateway.conf: NGINX reverse proxy configuration.
- .dockerignore: restrictive build context.
- .gitignore: exclusions for potentially sensitive files.

## Limitations

This project is a local training environment using fictional test data.
The base image tag is not pinned to an immutable digest.
It does not represent professional production administration experience.

## Deployment Screenshots

### 1. Initial NGINX Deployment

Default NGINX web server deployed and accessed through localhost:8080.

![NGINX Deployment](screenshots/01-nginx-success.webp)

### 2. Custom Docker Image

Custom website packaged using a Dockerfile and served through localhost:8081.

![Custom Container](screenshots/02-custom-web-deployment.webp)

### 3. Docker Compose Application

Custom web application accessed through the NGINX reverse proxy on localhost:8082.

![Compose Deployment](screenshots/03-compose-web-deployment.webp)

## Supporting Technical Evidence

See [Technical Evidence](EVIDENCE.md) for command output excerpts,
networking tests, persistent storage verification, troubleshooting results,
and security validation.
