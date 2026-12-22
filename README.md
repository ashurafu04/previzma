# Previzma

**B2B sales intelligence | Project hub**

Previzma turns commercial and ERP sales history into forecasts, what-if simulations, operational alerts, and management KPIs. This repository is the entry point to the project; the components are maintained in separate repositories.

> **Status:** Actively developed MVP. Production hardening is ongoing.
>
## Repositories

| Component | Purpose | Technology |
| --- | --- | --- |
| [Frontend](https://github.com/ashurafu04/previzma-frontend) | User interface for the application | Angular |
| [Backend](https://github.com/ashurafu04/previzma-backend) | Business API, security, persistence, and orchestration | Java, Spring Boot, PostgreSQL |
| [ML service](https://github.com/ashurafu04/previzma-ml-service) | Forecasting and what-if calculations | Python, FastAPI |

Each component repository is the source of truth for its code, setup, tests, and current development work.

## Architecture

The Angular application calls the Spring Boot business API. The backend handles JWT authentication, role-based access, tenant-scoped services, and persistence in PostgreSQL. It orchestrates calculations through the FastAPI service over HTTP.

## Forecasting and simulation

Forecasts use a statistical baseline; an offline LightGBM artifact is used only if it passes the ML service's promotion gate. What-if simulations are deterministic, not a trained causal model. See the ML service README for model, validation, and deployment details.

## Getting started

Clone the components you need and follow their READMEs for prerequisites, configuration, startup, and tests. For a full setup, configure the database and backend, the ML service, and the frontend according to their respective instructions. The ML service is intended for private backend-to-backend use.
