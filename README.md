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
<img width="1512" height="982" alt="Ekran Resmi 2026-06-30 16 05 38" src="https://github.com/user-attachments/assets/3e1650c7-d619-453e-85d4-2574ad018968" />


### Cloud Deployment (GCP)
<img width="1512" height="982" alt="Ekran Resmi 2026-06-30 16 20 55" src="https://github.com/user-attachments/assets/cd159a48-1346-4467-a96c-10d318a67875" />

<img width="1512" height="982" alt="Ekran Resmi 2026-06-30 16 21 17" src="https://github.com/user-attachments/assets/ccc3875e-b6ce-40c1-8a94-6d9625793dc0" />

