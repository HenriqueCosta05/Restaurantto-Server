<h1 align="center">Restaurantto Server</h1>
<h3 align="center">Spring Boot back end for a restaurant management and point-of-sale system</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
</p>

REST API for Restaurantto, a management system for restaurants and snack bars: staff, suppliers, ingredients, data sheets (recipes), and financials. The web client is [Restaurantto-Web](https://github.com/HenriqueCosta05/Restaurantto-Web). Demo of the front end: [restaurantto-pdv.vercel.app](https://restaurantto-pdv.vercel.app/).

**Status:** in development.

## How it works

![Sequence: login returns a JWT, later requests pass the security filter to controller, service and repository](.github/assets/request-flow.svg)

## What it covers

| Base path | Area |
| --- | --- |
| `/api/users` | Login, staff accounts, roles, prospective customers |
| `/api/products` | Suppliers and ingredients |
| `/api/financials` | Expenses, revenues, cash flow |

There are also controllers for data sheets and for grouping data sheets and financial entries. Roles are `GERENTE` (manager), `CHEF` and `ADMIN`.

## Running locally

Requires JDK 21 and a PostgreSQL database. The server listens on port 8081.

```bash
./mvnw spring-boot:run
```

Set these environment variables first:

| Variable | Purpose |
| --- | --- |
| `POSTGRES_URL`, `POSTGRES_USERNAME`, `POSTGRES_PASSWORD` | Database connection |
| `SECRET_KEY`, `ISSUER_REST` | JWT signing key and issuer |
| `ADMIN_USER`, `ADMIN_PASSWORD` | Initial administrator |

## Not implemented yet

This is not ready for production: authorization on the account endpoints is incomplete.

- Multi-tenant support for more than one restaurant
- iFood integration
- A container image (there is no Dockerfile)
