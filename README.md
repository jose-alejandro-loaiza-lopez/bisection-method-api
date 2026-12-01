# Bisection Method API

[**English**](README.md) | [Español](README.es.md)

> Root finding as a REST service.

[![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

## Overview

A Spring Boot REST API that finds the root of a mathematical function using the **bisection method**. The endpoint validates the function expression, interval, tolerance and maximum number of iterations, and returns the computed root.

## Features

- `POST /api/bisection` endpoint.
- Validation of lower and upper bounds, tolerance and iteration count.
- Support for expressions using `x` and `pow(x, n)`.
- Detailed response with the calculated root.
- Docker Compose support.
- Request examples for Java and native clients.

## Tech Stack

- Java
- Spring Boot
- REST API
- Maven
- Docker

## Getting Started

### Requirements

- Java 21
- Maven

### Run locally

```bash
./mvnw spring-boot:run
```

The API runs at `http://localhost:8080`.

### Run with Docker

```bash
docker compose up --build
```

### Tests

```bash
./mvnw test
```

## Example Request

```bash
curl -X POST http://localhost:8080/api/bisection \
  -H "Content-Type: application/json" \
  -d '{"function":"x^2 - 4","lower":0,"upper":3,"tolerance":0.0001,"maxIterations":100}'
```

Field names may vary; see [`README.es.md`](README.es.md) for the exact request contract.

## Author

**José Alejandro Loaiza López**

- GitHub: [@jose-alejandro-loaiza-lopez](https://github.com/jose-alejandro-loaiza-lopez)
- University: Universidad Central del Valle del Cauca (UCEVA)

## License

This project is shared for academic and portfolio purposes. No license file is currently included.
