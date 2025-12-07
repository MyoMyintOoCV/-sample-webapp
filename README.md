# Sample Web Application

A simple Flask web application with Docker, Kubernetes, and Jenkins CI/CD pipeline.

## Features
- Flask web application
- Docker containerization
- Kubernetes manifests
- Jenkins multi-branch pipeline
- Docker Compose for local development

## For Quick Start Guide

# Local development with Docker Compose
docker-compose up

# Build Docker image
docker build -t sample-webapp .

# Run locally
docker run -p 5000:5000 sample-webapp