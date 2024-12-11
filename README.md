# Building a CICD Pipeline with Jenkins in Docker Starter Code

## About

This repository provides starter code for the [**Building a CI/CD Pipeline with Jenkins in Docker**](https://pages.git.generalassemb.ly/modular-curriculum-all-courses/building-a-cicd-pipline-with-jenkins-in-docker/canvas-landing-pages/fallback.html) lesson module.

By following the steps below, you’ll set up and run a Jenkins instance inside a Docker container. You’ll then have a working environment to practice creating a CI/CD pipeline.

## Starting the containers

### 1. Basic Start (Pre-built Images):

- To start Jenkins using the pre-built images, run:
  ```bash
  docker-compose up -d node
  ```
- This command will pull and start a Jenkins container along with the necessary environment, running in the background (`-d` means “detached mode”).

### 2. Building Your Own Images:

- If you prefer to build the Docker images yourself, use the `-f build-docker-compose.yaml` flag. For example:
  ```bash
  docker-compose -f build-docker-compose.yaml up -d node
  ```
- This tells Docker to use the `build-docker-compose.yaml` file, which contains instructions for building images from scratch before starting them.

**Tip:** If you’re just getting started, try the basic approach first. Use the build option later if you want more control or need to modify the images.

## Verifying the Jenkins installation

### 1. Check Container Status:

- After running the `docker-compose` command, verify that your Jenkins container is running:
  ```bash
  docker ps
  ```
  or
  ```bash
  docker-compose ps
  ```
- This will show a list of running containers. Your Jenkins container should be listed with a status like “Up” or “Running.”

### 2. Access Jenkins in Your Browser:

- Open a web browser and go to:
  ```
  http://127.0.0.1:8080
  ```
- You should see the Jenkins UI. If prompted, use the credentials provided in your lesson or the documentation to log in.

## Cleaning up

### 1. Stop and Remove Containers:

- When you’re finished and want to stop the containers, run:
  ```bash
  docker-compose down
  ```
- This stops and removes the containers but leaves any created data volumes intact.

### 2. Handling Orphan Containers:

- If Docker warns that a resource is still in use, try:
  ```bash
  docker-compose down --remove-orphans
  ```
- This ensures any leftover containers not defined in the current Docker Compose file are also removed.

### 3. Removing Data Volumes:

- If you want a completely fresh start, removing all data volumes can help:
  ```bash
  docker-compose down -v
  ```
- This command deletes the volumes associated with the containers, giving you a clean slate for the next run.
