# QualiTrack Platform

REST API of **QualiTrack**, the IoT platform by IoTech for quality management in laboratories. The web front is hosted on Firebase Hosting and this backend is deployed on Azure Container Apps.

## Team

**IoTech**

## Tech stack

- Java 26
- Spring Boot 4.0.5 (Web MVC, Data JPA, Security, Validation, Mail)
- MySQL (production and development), H2 (tests)
- JWT authentication (jjwt)
- Stripe for subscription payments
- PDFBox for PDF generation
- springdoc-openapi (Swagger UI) for API documentation
- Docker

## Architecture

The code is organized by bounded context under `com.iotech.qualitrack.platform`. Each context follows a layered DDD structure: `domain`, `application`, `infrastructure` and `interfaces`.

| Bounded context | Description |
|-----------------|-------------|
| `iam` | Identity and access management: sign-in, JWT, roles and Edge Gateway API keys |
| `profile` | User and staff profiles |
| `subscription` | Subscription plans and Stripe billing |
| `laboratory` | Laboratories |
| `equipment` | Laboratory equipment, IoT devices and Edge Gateways |
| `inventory` | Inventory |
| `batch` | Batches |
| `tracking` | Tracking: environmental profiles and telemetry, also synchronized by Edge Gateways |
| `ca` | Compliance alerts: deviation alerts and notifications |
| `ra` | Reports and audit: KPI dashboard, audit log and exports |
| `shared` | Common infrastructure shared by all contexts |

Diagrams of each context are in [`docs/diagrams`](docs/diagrams).

## Getting started

### Requirements

- JDK 26
- Maven
- MySQL running locally

### Run in development

The `dev` profile is active by default.

```bash
export DATABASE_USER=root
export DATABASE_PASSWORD=your_password
mvn spring-boot:run
```

The API starts on `http://localhost:8080`. With springdoc, the Swagger UI is available at `http://localhost:8080/swagger-ui/index.html`.

### Tests

```bash
mvn test
```

The suite has 294 tests: unit tests, integration tests over HTTP with H2 and BDD scenarios with Cucumber.

### Docker

```bash
docker build -t qualitrack-platform .
docker run -p 8080:8080 --env-file .env qualitrack-platform
```

The image runs with `SPRING_PROFILES_ACTIVE=prod`.

## Configuration

Profiles live in `src/main/resources`: `application.properties` (shared), `application-dev.properties` and `application-prod.properties`. [`.env.example`](.env.example) lists the variables below with example values.

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | Database host | `localhost` (dev) |
| `DATABASE_PORT` | Database port | `3306` |
| `DATABASE_NAME` | Database name | `qualitrack` (dev) |
| `DATABASE_USER` | Database user | |
| `DATABASE_PASSWORD` | Database password | |
| `PORT` | HTTP port | `8080` |
| `JWT_SECRET` | JWT signing secret | |
| `STRIPE_SECRET_KEY` | Stripe secret key | |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook secret | |
| `STRIPE_PRICE_*` | Stripe price ids of the plans (`BASIC_MONTHLY`, `BASIC_YEARLY`, `ENTERPRISE_MONTHLY`, `ENTERPRISE_YEARLY`) | Stripe test prices |
| `APPLICATION_FRONTEND_URL` | Web front URL, used in e-mail links and Stripe return URLs | `https://qualitrack-iotech.web.app` (prod) |
| `APPLICATION_CORS_ALLOWED_ORIGINS` | Comma-separated CORS allowed origins | `https://qualitrack-iotech.web.app`, `https://qualitrack-iotech.firebaseapp.com` (prod) |
| `RESEND_API_KEY` | Resend API key for transactional e-mails | |
| `SPRING_MAIL_HOST`, `SPRING_MAIL_PORT`, `SPRING_MAIL_USERNAME`, `SPRING_MAIL_PASSWORD` | SMTP fallback when there is no Resend key | |
| `QUALITRACK_MAIL_FROM` | E-mail sender | |

### CORS

CORS is applied by `WebSecurityConfiguration` and reads its origins from `application.cors.allowed-origins`. In production, set `APPLICATION_CORS_ALLOWED_ORIGINS` to allow another domain.

## Deployment

The API runs on Azure Container Apps with an Azure Database for MySQL flexible server. The workflow [`deploy-azure.yml`](.github/workflows/deploy-azure.yml) runs on every `v*` tag and can also be started manually: it builds the Docker image, pushes it to Azure Container Registry and updates the Container App with it. It signs in to Azure with OpenID Connect through a user-assigned managed identity, so the repository stores no Azure password.

| Type (environment `production`) | Name | Value |
|---|---|---|
| Secret | `AZURE_CLIENT_ID` | Client id of the managed identity |
| Secret | `AZURE_TENANT_ID` | Microsoft Entra tenant id |
| Secret | `AZURE_SUBSCRIPTION_ID` | Azure subscription id |
| Variable | `ACR_NAME` | Name of the Azure Container Registry |
| Variable | `AZURE_RESOURCE_GROUP` | Resource group of the Container App |
| Variable | `CONTAINER_APP_NAME` | Name of the Container App |

The variables of the [Configuration](#configuration) are set on the Container App. `DATABASE_PASSWORD`, `JWT_SECRET`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` and `RESEND_API_KEY` reference Container App secrets.

The production profile keeps `ddl-auto=none`. On an empty database, start one revision with `SPRING_JPA_HIBERNATE_DDL_AUTO=update` to create the schema, then remove that variable. Before deploying version 1.1.0 on an existing database, create the table `iam_edge_gateway_api_keys` and the indexes `idx_deviation_alerts_open_incident` and `idx_deviation_alerts_environment`.

## Branching

- `main`: production
- `develop`: integration
- `feature/*`, `hotfix/*`, `release/*`: short-lived branches merged by pull request
