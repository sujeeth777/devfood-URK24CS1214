# 🍽️ FoodFlow — DevOps Food Ordering Application

> A production-style food ordering platform built as a **DevOps-first academic project**.  
> The goal is not only to build an ordering application, but to demonstrate the complete software delivery lifecycle: **plan → code → test → containerize → integrate → deploy → monitor → improve**.

---

## 1. Project Identity

**Project Name:** FoodFlow  
**Repository:** `devops-foodflow-reader`  
**Document:** `READER.md`  
**Project Type:** Full-stack Food Ordering Application + DevOps Pipeline  
**Academic Focus:** DevOps / Software Engineering / Cloud Deployment

### Core idea

FoodFlow allows customers to:

1. Register and log in.
2. Browse restaurants and food items.
3. Search/filter the menu.
4. Add items to a cart.
5. Place an order.
6. Track order status.
7. View previous orders.

Restaurant/admin users can:

- Manage food items.
- Manage availability.
- View incoming orders.
- Update order status.
- View basic operational statistics.

The project is deliberately designed so that every major DevOps concept has a visible implementation.

---

# 2. Why This Project Is Different

A normal college food-ordering project often stops at:

```
Frontend → Backend → Database
```

FoodFlow extends this into:

```
Developer
   ↓
GitHub
   ↓
Pull Request
   ↓
Automated Tests
   ↓
CI Pipeline
   ↓
Docker Build
   ↓
Container Registry
   ↓
CD Pipeline
   ↓
Deployment
   ↓
Health Checks
   ↓
Monitoring + Logs
   ↓
Feedback
   ↺
```

The application therefore becomes a **demonstration of DevOps practices**, rather than simply a CRUD application.

---

# 3. Academic Objectives

The project should demonstrate:

- Version control using Git and GitHub.
- Feature-based development.
- Branching and pull-request workflow.
- Continuous Integration.
- Automated testing.
- Static/code-quality checks.
- Dependency management.
- Containerization using Docker.
- Environment-based configuration.
- Continuous Delivery/Deployment.
- Deployment health checks.
- Logging and monitoring.
- Security practices.
- Documentation.
- Reproducible development environments.

---

# 4. Learning Outcomes

After completing the project, the team should be able to explain and demonstrate:

### Git

- Repository initialization.
- Commits.
- Branches.
- Merging.
- Pull requests.
- Tags/releases.
- Git history.

### CI

- Automated installation.
- Automated linting.
- Automated unit tests.
- Automated integration tests.
- Build verification.

### Docker

- Dockerfile creation.
- Image building.
- Container execution.
- Docker Compose.
- Multi-container architecture.
- Environment variables.
- Health checks.

### CD

- Build artifact creation.
- Deployment automation.
- Environment configuration.
- Deployment verification.
- Rollback strategy.

### Operations

- Application logs.
- Health endpoints.
- Metrics.
- Monitoring.
- Error handling.

---

# 5. Functional Requirements

## FR-01 — User Registration

Users must be able to create an account using:

- Name
- Email
- Password
- Phone number

Validation must be performed on both client and server where appropriate.

---

## FR-02 — User Authentication

Users must be able to:

- Login.
- Logout.
- Maintain an authenticated session.
- Access protected resources.

Passwords must never be stored as plain text.

---

## FR-03 — Restaurant/Menu Discovery

Users can:

- View restaurants.
- View menus.
- Search food.
- Filter by category.
- View item details.
- View price and availability.

---

## FR-04 — Shopping Cart

Users can:

- Add items.
- Remove items.
- Increase/decrease quantity.
- View subtotal.
- View total.
- Clear the cart.

The backend must validate prices and quantities rather than trusting client-side values.

---

## FR-05 — Order Placement

A customer can create an order containing:

- Customer information.
- Delivery information.
- Ordered items.
- Quantity.
- Price snapshot.
- Total amount.
- Order timestamp.
- Initial order status.

---

## FR-06 — Order Lifecycle

Recommended statuses:

```
PLACED
  ↓
CONFIRMED
  ↓
PREPARING
  ↓
READY
  ↓
OUT_FOR_DELIVERY
  ↓
DELIVERED
```

Cancellation should be supported where the current state allows it.

---

## FR-07 — Order History

Customers can view:

- Previous orders.
- Order details.
- Total amount.
- Current status.
- Order date.

---

## FR-08 — Admin/Restaurant Management

Authorized users can:

- Create food items.
- Update food items.
- Delete/deactivate food items.
- Change availability.
- View orders.
- Update order status.

---

## FR-09 — Health Check

The backend must expose:

```
GET /health
```

Example response:

```json
{
  "status": "UP",
  "service": "foodflow-api",
  "database": "UP"
}
```

This endpoint will be used by Docker/orchestration/deployment checks.

---

# 6. Non-Functional Requirements

## Performance

- API responses should normally complete within an acceptable response time.
- Database queries should be indexed where necessary.
- Images should not unnecessarily block page rendering.

## Reliability

- Invalid requests must fail safely.
- API failures must return meaningful HTTP status codes.
- Database failures must not expose internal credentials.

## Security

- Password hashing.
- Authentication.
- Authorization.
- Input validation.
- Secure environment variables.
- No secrets committed to Git.
- Dependency vulnerability checking.
- Appropriate CORS configuration.

## Maintainability

- Modular source code.
- Consistent naming.
- Clear documentation.
- Automated tests.
- Linting/formatting.

## Scalability

The architecture should allow frontend, backend, and database components to scale independently in a future deployment.

---

# 7. Proposed Architecture

```
                         ┌───────────────────┐
                         │      Customer     │
                         └─────────┬─────────┘
                                   │
                                   ▼
                         ┌───────────────────┐
                         │     Frontend      │
                         │   FoodFlow Web    │
                         └─────────┬─────────┘
                                   │ REST/HTTP
                                   ▼
                         ┌───────────────────┐
                         │     Backend API   │
                         │   Authentication  │
                         │   Orders / Menu   │
                         └───────┬─────┬─────┘
                                 │     │
                    ┌────────────┘     └────────────┐
                    ▼                               ▼
             ┌─────────────┐                 ┌─────────────┐
             │ PostgreSQL  │                 │   Logging   │
             │  Database   │                 │ / Monitoring│
             └─────────────┘                 └─────────────┘

                    DEVOPS PIPELINE
                           │
                           ▼
                 ┌──────────────────┐
                 │      GitHub      │
                 └────────┬─────────┘
                          ▼
                 ┌──────────────────┐
                 │       CI         │
                 │ Test + Lint      │
                 │ Build + Security │
                 └────────┬─────────┘
                          ▼
                 ┌──────────────────┐
                 │ Docker Images    │
                 └────────┬─────────┘
                          ▼
                 ┌──────────────────┐
                 │      CD          │
                 │ Automated Deploy │
                 └────────┬─────────┘
                          ▼
                 ┌──────────────────┐
                 │ Production/Cloud │
                 └──────────────────┘
```

---

# 8. Recommended Technology Stack

The exact stack may be changed if the course specifies a particular technology.

### Frontend

Recommended:

- React
- Vite
- TypeScript
- CSS/Tailwind CSS

### Backend

Recommended:

- Node.js
- Express
- TypeScript

### Database

Recommended:

- PostgreSQL

### API

- REST API
- JSON

### Testing

- Vitest/Jest
- Supertest
- Playwright or Cypress for end-to-end testing

### DevOps

- Git
- GitHub
- GitHub Actions
- Docker
- Docker Compose

### Code Quality

- ESLint
- Prettier

### Security

- npm audit
- Dependabot
- Secret scanning
- Environment variables

### Monitoring

Initial:

- Structured application logs
- Health endpoint

Advanced:

- Prometheus
- Grafana

---

# 9. Repository Structure

Recommended final repository:

```
devops-foodflow-reader/
│
├── README.md
├── READER.md
├── LICENSE
├── .gitignore
├── .env.example
├── docker-compose.yml
├──
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── Dockerfile
│
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── models/
│   │   ├── middleware/
│   │   ├── config/
│   │   └── app.ts
│   ├── tests/
│   ├── package.json
│   └── Dockerfile
│
├── database/
│   ├── migrations/
│   └── seed/
│
├── tests/
│   └── e2e/
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── cd.yml
│
└── docs/
    ├── architecture.md
    ├── api.md
    ├── deployment.md
    └── testing.md
```

---

# 10. Database Design

Recommended entities:

## Users

| Field | Purpose |
|---|---|
| id | Primary key |
| name | User name |
| email | Login identity |
| password_hash | Hashed password |
| phone | Contact |
| role | CUSTOMER / ADMIN |
| created_at | Registration time |

## Restaurants

| Field | Purpose |
|---|---|
| id | Primary key |
| name | Restaurant name |
| description | Description |
| address | Location |
| active | Availability |

## Categories

| Field | Purpose |
|---|---|
| id | Primary key |
| restaurant_id | Restaurant relationship |
| name | Category name |

## Food Items

| Field | Purpose |
|---|---|
| id | Primary key |
| category_id | Category |
| name | Food name |
| description | Description |
| price | Current price |
| image_url | Food image |
| available | Availability |

## Orders

| Field | Purpose |
|---|---|
| id | Primary key |
| user_id | Customer |
| restaurant_id | Restaurant |
| status | Order state |
| total_amount | Total |
| delivery_address | Delivery address |
| created_at | Creation time |

## Order Items

| Field | Purpose |
|---|---|
| id | Primary key |
| order_id | Order |
| food_item_id | Food |
| quantity | Quantity |
| unit_price | Price at purchase |

**Important:** Store `unit_price` inside Order Items so historical orders do not change when menu prices change.

---

# 11. API Design

Example endpoints:

## Authentication

```
POST /api/auth/register
POST /api/auth/login
POST /api/auth/logout
GET  /api/auth/me
```

## Restaurants

```
GET /api/restaurants
GET /api/restaurants/:id
```

## Food

```
GET    /api/foods
GET    /api/foods/:id
POST   /api/foods
PATCH  /api/foods/:id
DELETE /api/foods/:id
```

## Cart

```
GET    /api/cart
POST   /api/cart/items
PATCH  /api/cart/items/:id
DELETE /api/cart/items/:id
DELETE /api/cart
```

## Orders

```
POST /api/orders
GET  /api/orders
GET  /api/orders/:id
PATCH /api/orders/:id/status
POST /api/orders/:id/cancel
```

## Operations

```
GET /health
GET /api/health
```

---

# 12. HTTP Status Code Strategy

Use appropriate status codes:

| Code | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 204 | Successful request with no body |
| 400 | Invalid request |
| 401 | Unauthenticated |
| 403 | Unauthorized |
| 404 | Resource not found |
| 409 | Conflict |
| 422 | Validation failure |
| 500 | Internal server error |
| 503 | Service unavailable |

---

# 13. Git Strategy

Use:

```
main
 │
 ├── develop
 │     ├── feature/authentication
 │     ├── feature/menu
 │     ├── feature/cart
 │     ├── feature/orders
 │     ├── feature/admin
 │     └── feature/devops-pipeline
 │
 └── hotfix/*
```

### Rules

- Do not directly push feature work to `main`.
- Create a feature branch.
- Make focused commits.
- Push branch.
- Open pull request.
- CI must pass.
- Review changes.
- Merge after validation.

---

# 14. Commit Convention

Recommended:

```
feat: add food menu API
feat: implement shopping cart
fix: correct order total calculation
test: add authentication tests
docs: update deployment guide
ci: add automated test workflow
build: add backend Dockerfile
refactor: simplify order service
```

---

# 15. CI Pipeline

Every pull request should execute:

```
Checkout
   ↓
Install dependencies
   ↓
Lint
   ↓
Unit tests
   ↓
Integration tests
   ↓
Security/dependency scan
   ↓
Build frontend
   ↓
Build backend
   ↓
Docker build verification
   ↓
PASS / FAIL
```

### CI must fail when

- Dependencies cannot install.
- Linting fails.
- Tests fail.
- Build fails.
- Required security checks fail.

---

# 16. Example GitHub Actions Pipeline

The final implementation should contain a workflow similar to:

```yaml
name: FoodFlow CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install backend dependencies
        working-directory: backend
        run: npm ci

      - name: Lint backend
        working-directory: backend
        run: npm run lint

      - name: Test backend
        working-directory: backend
        run: npm test

      - name: Build backend
        working-directory: backend
        run: npm run build

      - name: Install frontend dependencies
        working-directory: frontend
        run: npm ci

      - name: Lint frontend
        working-directory: frontend
        run: npm run lint

      - name: Build frontend
        working-directory: frontend
        run: npm run build
```

Adapt commands to the final implementation.

---

# 17. Docker Architecture

Use separate containers:

```
┌────────────────────┐
│ frontend container │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ backend container  │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ postgres container │
└────────────────────┘
```

Docker Compose should orchestrate local development.

---

# 18. Docker Requirements

Each application service should:

- Have a Dockerfile.
- Use a small production-oriented base image where practical.
- Avoid running as root where practical.
- Define required environment variables.
- Expose only required ports.
- Provide health checks where appropriate.
- Produce deterministic builds.

---

# 19. Environment Configuration

Never commit secrets.

Use:

```
.env
.env.example
```

Example:

```
DATABASE_URL=
JWT_SECRET=
PORT=5000
NODE_ENV=development
```

The real `.env` must be listed in `.gitignore`.

---

# 20. Testing Strategy

Testing should occur at multiple levels.

## Unit Tests

Test individual functions/services:

- Price calculation.
- Cart quantity logic.
- Order status validation.
- Authentication validation.

## Integration Tests

Test:

- API + database.
- Authentication flow.
- Order creation.
- Menu retrieval.

## End-to-End Tests

Test the complete customer flow:

```
Open website
   ↓
Register/login
   ↓
Browse restaurant
   ↓
Select food
   ↓
Add to cart
   ↓
Checkout
   ↓
Place order
   ↓
View order
```

---

# 21. Security Testing

The application should test for:

- Invalid authentication.
- Unauthorized admin access.
- Input validation failures.
- SQL injection protection through parameterized queries/ORM.
- XSS protection.
- CSRF considerations depending on authentication architecture.
- Rate limiting considerations.
- Dependency vulnerabilities.
- Secret exposure.

---

# 22. Monitoring

Minimum implementation:

### Application logs

Record:

- Request method.
- Endpoint.
- Status code.
- Response duration.
- Error information.
- Important business events.

Never log:

- Passwords.
- Authentication tokens.
- Database credentials.
- Payment secrets.

### Health monitoring

Use:

```
GET /health
```

Possible states:

```
UP
DEGRADED
DOWN
```

---

# 23. Deployment Strategy

Recommended academic deployment flow:

```
Developer
   ↓
Feature Branch
   ↓
Pull Request
   ↓
CI
   ↓
Merge to Main
   ↓
Production Build
   ↓
Docker Image
   ↓
Deployment
   ↓
Smoke Test
   ↓
Monitoring
```

The deployment platform can be selected according to course availability and free-tier constraints.

---

# 24. Deployment Verification

After deployment:

1. Open the application.
2. Verify frontend loads.
3. Verify API is reachable.
4. Verify `/health`.
5. Test login.
6. Test menu retrieval.
7. Add food to cart.
8. Place test order.
9. Verify order history.
10. Inspect application logs.

---

# 25. Rollback Strategy

If deployment fails:

```
Failed Deployment
       ↓
Detect Failure
       ↓
Stop Promotion
       ↓
Identify Last Stable Version
       ↓
Rollback
       ↓
Health Check
       ↓
Incident Documentation
```

Git tags should be used for stable releases.

Example:

```
v1.0.0
v1.1.0
v1.2.0
```

---

# 26. Release Strategy

Use Semantic Versioning:

```
MAJOR.MINOR.PATCH
```

Example:

```
1.0.0
1.1.0
1.1.1
```

---

# 27. DevOps Metrics

The project can demonstrate:

### Deployment Frequency

How often new versions are deployed.

### Lead Time for Changes

Time from code change to deployment.

### Change Failure Rate

Percentage of deployments that cause failures.

### Mean Time to Recovery

Time required to restore service after failure.

These metrics provide a stronger DevOps demonstration than simply showing a CI pipeline.

---

# 28. Failure Demonstration

For the class presentation, intentionally demonstrate one controlled failure.

Example:

```
Developer introduces failing test
          ↓
Push to branch
          ↓
GitHub Actions starts
          ↓
Test fails
          ↓
PR blocked
          ↓
Developer fixes code
          ↓
Pipeline passes
          ↓
PR becomes mergeable
```

This clearly demonstrates the value of CI/CD.

---

# 29. Database Migration Strategy

Database schema changes must be version controlled.

Example:

```
001_create_users
002_create_restaurants
003_create_food_items
004_create_orders
005_create_order_items
```

Never rely on manually changing the production database.

---

# 30. Seed Data

Provide development seed data containing:

- Example restaurant.
- Food categories.
- Food items.
- Test user.
- Test admin.

Do not place real passwords or production credentials in seed files.

---

# 31. Documentation Requirements

The repository should eventually contain:

### README.md

Short project overview and quick-start guide.

### READER.md

Complete project specification and implementation roadmap.

### docs/architecture.md

System architecture.

### docs/api.md

API documentation.

### docs/testing.md

Testing strategy.

### docs/deployment.md

Deployment instructions.

---

# 32. Implementation Roadmap

## Phase 1 — Project Initialization

- Create GitHub repository.
- Configure Git.
- Create project folders.
- Add README.
- Add READER.
- Configure `.gitignore`.
- Configure environment template.

**Deliverable:** Repository foundation.

---

## Phase 2 — Backend

- Initialize backend.
- Configure Express.
- Configure PostgreSQL.
- Create database schema.
- Implement authentication.
- Implement restaurant/menu APIs.
- Implement cart.
- Implement orders.
- Implement health endpoint.

**Deliverable:** Working backend API.

---

## Phase 3 — Frontend

- Initialize React/Vite.
- Build authentication pages.
- Build restaurant page.
- Build menu.
- Build cart.
- Build checkout.
- Build order history.
- Build admin interface.

**Deliverable:** Working web application.

---

## Phase 4 — Testing

- Unit tests.
- API tests.
- Integration tests.
- E2E tests.

**Deliverable:** Automated test suite.

---

## Phase 5 — Containerization

- Frontend Dockerfile.
- Backend Dockerfile.
- PostgreSQL Compose service.
- Environment configuration.
- Health checks.

**Deliverable:** Entire application runs using Docker Compose.

---

## Phase 6 — CI

- GitHub Actions.
- Lint.
- Test.
- Build.
- Security checks.
- Docker build verification.

**Deliverable:** Automated CI pipeline.

---

## Phase 7 — CD

- Configure deployment.
- Build production artifacts.
- Deploy automatically after approved changes.
- Run smoke tests.

**Deliverable:** Automated deployment.

---

## Phase 8 — Monitoring

- Structured logs.
- Health endpoint.
- Deployment monitoring.
- Basic metrics.

**Deliverable:** Observable application.

---

## Phase 9 — Final Demonstration

Demonstrate:

1. Git branch.
2. Pull request.
3. CI pipeline.
4. Tests.
5. Docker containers.
6. Database.
7. Application.
8. Order workflow.
9. Deployment.
10. Health check.
11. Controlled CI failure.
12. Fix and successful redeployment.

---

# 33. Final Evaluation Checklist

## Application

- [ ] Registration works.
- [ ] Login works.
- [ ] Menu works.
- [ ] Search/filter works.
- [ ] Cart works.
- [ ] Checkout works.
- [ ] Orders work.
- [ ] Order history works.
- [ ] Admin functionality works.

## Git

- [ ] Repository exists.
- [ ] Branching strategy used.
- [ ] Meaningful commits.
- [ ] Pull requests used.
- [ ] Release tags created.

## CI/CD

- [ ] CI configured.
- [ ] Tests automated.
- [ ] Lint automated.
- [ ] Build automated.
- [ ] Docker build verified.
- [ ] Deployment automated.
- [ ] Deployment verified.

## Docker

- [ ] Frontend container.
- [ ] Backend container.
- [ ] Database container.
- [ ] Docker Compose.
- [ ] Health checks.
- [ ] Environment configuration.

## Security

- [ ] Password hashing.
- [ ] Authentication.
- [ ] Authorization.
- [ ] Input validation.
- [ ] No committed secrets.
- [ ] Dependency scanning.

## Operations

- [ ] Health endpoint.
- [ ] Logs.
- [ ] Monitoring.
- [ ] Rollback strategy.

## Documentation

- [ ] README.
- [ ] READER.
- [ ] Architecture document.
- [ ] API document.
- [ ] Testing document.
- [ ] Deployment document.

---

# 34. Suggested Demo Scenario

### Scenario: Customer places an order

```
Customer
   ↓
Login
   ↓
Restaurant Selection
   ↓
Menu
   ↓
Add "Chicken Biryani"
   ↓
Cart
   ↓
Checkout
   ↓
Order Created
   ↓
Admin Dashboard
   ↓
CONFIRMED
   ↓
PREPARING
   ↓
READY
   ↓
OUT_FOR_DELIVERY
   ↓
DELIVERED
```

While this is happening, show the DevOps side:

```
GitHub
  ↓
Pull Request
  ↓
GitHub Actions
  ↓
Tests
  ↓
Docker
  ↓
Deployment
  ↓
Health Check
```

---

# 35. Optional Advanced Features

These are not required for the minimum project but can distinguish the project.

### A. Real-time order tracking

Use WebSockets to update order status without refreshing.

### B. Recommendation engine

Recommend food using previous orders.

### C. Redis caching

Cache frequently accessed menus.

### D. Prometheus + Grafana

Display:

- Request rate.
- Error rate.
- Response latency.
- Container health.

### E. Blue-Green Deployment

Maintain two environments:

```
BLUE  → Current production
GREEN → New release
```

Test GREEN before switching traffic.

### F. Automated Rollback

If post-deployment health checks fail:

```
Deployment
   ↓
Smoke Test
   ↓
FAIL
   ↓
Automatic Rollback
```

---

# 36. Definition of Done

FoodFlow is considered complete when:

1. The application can be run locally.
2. Users can register/login.
3. Users can browse food.
4. Users can create an order.
5. Admin can manage orders.
6. Database persists application data.
7. Automated tests pass.
8. Docker Compose starts the complete system.
9. GitHub Actions validates changes.
10. Production deployment works.
11. Health checks work.
12. Logs are available.
13. Documentation is complete.
14. A failure-and-recovery scenario can be demonstrated.

---

# 37. Final Project Statement

**FoodFlow is a DevOps-oriented food ordering platform designed to demonstrate how a modern software application moves from source code to a tested, containerized, deployed, monitored service.**

The primary academic value is not the food-ordering functionality alone.

The project demonstrates the complete engineering lifecycle:

```
PLAN
 ↓
CODE
 ↓
VERSION CONTROL
 ↓
TEST
 ↓
INTEGRATE
 ↓
BUILD
 ↓
CONTAINERIZE
 ↓
DEPLOY
 ↓
MONITOR
 ↓
IMPROVE
 ↺
```

This structure should be treated as the **master implementation specification**. Technology choices may be changed to match the instructor's exact course requirements, but the DevOps lifecycle and evidence should remain demonstrable.
