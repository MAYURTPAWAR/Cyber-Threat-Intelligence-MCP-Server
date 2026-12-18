# Cyber Threat Intelligence MCP Server

A Java Spring Boot application for analyzing IP addresses and domains using multiple threat intelligence services. It integrates Jira issue ingestion, AbuseIPDB, VirusTotal, Google Safe Browsing, MySQL persistence, scheduled checks, and email notifications.

> **Protocol note:** The project uses MCP in its naming, but support for the standard Model Context Protocol has not been independently verified.

## Stack
Java 17 · Spring Boot 3.5.5 · Maven · MySQL · Docker · Spring Mail

## Configuration
1. Copy `.env.example` to `.env` and fill in your own credentials.
2. Copy `src/main/resources/application.properties.example` to `src/main/resources/application.properties`.
3. Start the services with `docker compose up --build`. The application is exposed on local port **8081**, mapped to container port 8080. MySQL is exposed on local port **3307**.
4. For local development, make sure MySQL is available and run `./mvnw spring-boot:run` (or `mvnw.cmd spring-boot:run` on Windows). Use environment variables to supply credentials.

**Security:** Keep `.env`, `application.properties`, API keys, email passwords, and database passwords out of version control. The included examples contain placeholders, not usable credentials.

## Main capabilities
- Scheduled Jira issue retrieval
- IP reputation checks with AbuseIPDB
- IP/domain analysis via VirusTotal
- Google Safe Browsing lookups
- Results storage using Spring Data JPA and MySQL
- Email notifications for flagged entities

## Project origin
Uploaded project archive: `MCP-Server-Multi-API-Threat-Detection-Alert-System-main.zip`.
Original public source: https://github.com/mr-kamlesh-pawar/MCP-Server-Multi-API-Threat-Detection-Alert-System

## Notes
This repository is a source-code upload. Running builds and validating API credentials are separate steps.
