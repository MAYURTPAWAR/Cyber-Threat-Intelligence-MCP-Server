# Cyber Threat Intelligence MCP Server

A Java 17 / Spring Boot service for automated cybersecurity indicator checks, Jira issue monitoring, threat intelligence lookups, and email alerts.

## Features
- Polls Jira for issues on a schedule
- Checks IP addresses with AbuseIPDB and VirusTotal
- Checks domains with VirusTotal and URLs with Google Safe Browsing
- Stores checked entities and issues in MySQL
- Sends email notifications for detected threats
- Includes Docker and Maven build configuration

## Technology
Java 17, Spring Boot, Spring Data JPA, MySQL, Maven, Docker, Jira REST API, AbuseIPDB, VirusTotal, Google Safe Browsing, Spring Mail.

## Setup
1. Install Java 17 and Maven (or use the included Maven wrapper).
2. Create `src/main/resources/application.properties` based on `src/main/resources/application.properties.example`, substituting your own environment values.
3. Configure the Jira and threat intelligence API credentials, database access, and SMTP email settings through environment variables.
4. Start MySQL, then run `./mvnw spring-boot:run` (Windows: `mvnw.cmd spring-boot:run`).
5. For Docker Compose, set `MYSQL_ROOT_PASSWORD` in your environment or a local untracked `.env`, then run `docker compose up --build`.

**Security:** Never commit real API keys, application configuration with credentials, or `.env` files. The provided configuration example uses environment-variable placeholders. Change default passwords in any existing environments.

## Provenance
Imported from the project archive supplied by the repository owner. Matching source files are also available at [mr-kamlesh-pawar/MCP-Server-Multi-API-Threat-Detection-Alert-System](https://github.com/mr-kamlesh-pawar/MCP-Server-Multi-API-Threat-Detection-Alert-System). Review the original project's license and permissions before redistributing.

## Notes
The project has not been run or integration-tested as part of this import. The name MCP is used by the source project; standard Model Context Protocol interoperability has not been independently verified.
