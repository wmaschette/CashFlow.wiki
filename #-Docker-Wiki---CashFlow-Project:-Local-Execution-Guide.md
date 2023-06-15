# Docker Wiki

This wiki provides an overview of Docker and explains how to use it with the CashFlow project. Docker is an open-source platform that allows you to automate the deployment, scaling, and running of applications using container technology. The CashFlow project utilizes Docker to provide a consistent and portable environment for running its services.

## Table of Contents

1. [Introduction to Docker](#introduction-to-docker)
2. [Using Docker Compose](#using-docker-compose)
3. [Setting Up the CashFlow Database](#setting-up-the-cashflow-database)
4. [Accessing the Services](#accessing-the-services)
5. [Customizing the Environment](#customizing-the-environment)
6. [Stopping the Services](#stopping-the-services)

## Introduction to Docker

Docker is a container platform that allows you to package an application and its dependencies into a standardized unit called a container. Containers are isolated, lightweight, and portable, enabling consistent application execution across different environments.

## Using Docker Compose

[Docker Compose](https://docs.docker.com/compose/) is a tool for defining and managing multi-container Docker applications. It allows you to specify the services, networks, and volumes required for your application in a YAML file. In the CashFlow project, Docker Compose is used to orchestrate the deployment of services.

To use the CashFlow project with Docker Compose, follow these steps:

1. Make sure you have Docker and Docker Compose installed on your machine. You can download them and follow the installation instructions from the following links: [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/).

2. In the root directory of the CashFlow project, where the `docker-compose.yml` file is located, open a terminal or command prompt.

3. Run the following command to start the services defined in the `docker-compose.yml` file:

```bash
docker-compose up -d
```

The `-d` option runs the services in detached mode, meaning they will continue to run in the background.

4. Wait for Docker Compose to download the necessary images and create the containers.

5. Once the process is complete, the CashFlow services, including the database and API, will be up and running.

6. You can now access the following services:

   - CashFlow API: The CashFlow API is accessible at `http://localhost:5000`. It listens on port 5000 of your local machine. You can use this endpoint to interact with the CashFlow application.

   - PgAdmin: PgAdmin is an administration interface for PostgreSQL. It is accessible at `http://localhost:5050`. PgAdmin provides a web-based interface for managing and viewing the data in the CashFlow database.

   - Swagger API Documentation: The CashFlow API documentation can be accessed at `http://localhost:5000/swagger`. It provides an interactive interface to explore and test the available API endpoints.

## Setting Up the CashFlow Database

The `docker-compose.yml` file includes a service named `cash-flow-db`, which represents the PostgreSQL database used by the CashFlow project. During container initialization, the database structure is created by executing an SQL script.

## Customizing the Environment

The `docker-compose.yml` file can be customized according to your specific needs. You can modify environment variables, exposed ports, volumes, and other configuration options as required. Refer to the Docker Compose documentation for more information on available configuration options.

## Stopping the Services

To stop the CashFlow services and remove the associated containers, execute the following command in the directory where the `docker-compose.yml` file is located:

```bash
docker-compose