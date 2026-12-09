# Testing Strategy

## Automated

Backend smoke tests validate order-total calculation and the required order lifecycle.

CI runs:
- backend dependency installation
- backend tests
- backend TypeScript build
- frontend dependency installation
- frontend production build
- Docker Compose build

## Manual E2E

Register → login → browse restaurant → search → add food → checkout → view order.

Admin flow:
authenticate an admin user → open Admin → update order status → verify customer order state.

## Security

Test invalid credentials, unauthorized admin endpoints, malformed JSON, invalid quantities, SQL-injection payloads, dependency vulnerabilities and accidental secret exposure.