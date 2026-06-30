# Spring Boot Demo

A simple REST API built with Spring Boot, deployed on a Google Cloud Platform VM.

## Tech Stack

- Java 21
- Spring Boot 4.1.0
- Apache Maven

## Endpoint

| Method | URL | Response |
|--------|-----|----------|
| GET | `/` | `Welcome to i2i Academy` |

## Local Setup

```bash
./mvnw clean package -DskipTests
java -jar target/springboot-demo-0.0.1-SNAPSHOT.jar
```

Visit `http://localhost:8080`

## Screenshots

### Local

![Local Run](screenshots/local.png)

### Cloud Deployment (GCP)

![Cloud Run](screenshots/cloud.png)
