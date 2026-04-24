# Node.js API - Test Case 4 (Docker & Containerization)

This repository contains the implementation for Test Case 4, which builds upon the Node.js API by adding containerization.

## Features
- **Node.js API**: A simple Express server with a `/health` endpoint.
- **Dockerfile**: Packages the Node.js API using `node:18-alpine` as the base image.
- **docker-compose.yml**: Configures the API to run as a background service on port `8080`.
