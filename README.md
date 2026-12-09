# 🍽️ FoodFlow — DEVFOOD-URK24CS1214

A complete DevOps-oriented food ordering application built for the academic project.

## What is implemented

- React + Vite + TypeScript customer interface
- Express + TypeScript REST API
- PostgreSQL relational database
- JWT authentication and bcrypt password hashing
- Restaurant and menu browsing
- Search/filter
- Cart and checkout
- Order creation and order history
- Admin order control/status workflow
- Dockerfiles for frontend and backend
- Docker Compose for the complete local stack
- PostgreSQL initialization and seed data
- GitHub Actions CI pipeline
- Health endpoint at /health
- Automated backend smoke tests
- Responsive dark UI

## Architecture

~~~text
Browser
   ↓
Nginx + React :3000
   ↓ /api
Express API :5000
   ↓
PostgreSQL :5432
~~~

## Run the complete application

Prerequisite: Docker Desktop.

~~~bash
git clone https://github.com/sujeeth777/devfood-URK24CS1214.git
cd devfood-URK24CS1214
docker compose up --build
~~~

Open **http://localhost:3000**.

API health check: **http://localhost:5000/health**

Stop:

~~~bash
docker compose down
~~~

Reset the database completely:

~~~bash
docker compose down -v
docker compose up --build
~~~

## Development validation

~~~bash
cd backend
npm install
npm test
npm run build
~~~

Then:

~~~bash
cd ../frontend
npm install
npm run build
~~~

## Project documents

- READER.md — complete academic requirements and DevOps specification
- docs/architecture.md — architecture
- docs/deployment.md — deployment procedure
- docs/testing.md — validation strategy
- database/ — schema and seed data
- .github/workflows/ci.yml — CI pipeline

## Order lifecycle

PLACED → CONFIRMED → PREPARING → READY → OUT_FOR_DELIVERY → DELIVERED

Cancellation is also supported.

## Important security note

The Docker Compose credentials are development-only. Before any public deployment, replace database credentials and JWT_SECRET, enable HTTPS, use managed secrets, configure backups, and do not commit real credentials.

## Academic demonstration flow

1. Create/login as a customer.
2. Browse restaurants.
3. Search for a food item.
4. Add items to the cart.
5. Checkout with a delivery address.
6. Open Orders and show the created order.
7. Demonstrate the API health endpoint.
8. Show GitHub Actions running tests/builds.
9. Show Docker Compose running the three-service stack.
10. Demonstrate order status changes using an admin account/DB role.

## Status

**Implementation stage: functional MVP + DevOps foundation.**

The next production-hardening layer is automated E2E testing, stronger security controls, observability, deployment to a cloud environment, and rollback automation.
