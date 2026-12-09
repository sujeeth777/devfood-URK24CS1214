# FoodFlow Architecture

FoodFlow is a three-service DevOps application.

~~~text
Browser
  ↓
Nginx + React frontend :3000
  ↓ /api
Express + TypeScript backend :5000
  ↓
PostgreSQL :5432
~~~

The frontend provides discovery, search, cart, authentication and order views. The backend owns validation, authentication, order transactions and admin authorization. PostgreSQL stores users, restaurants, foods, orders and order items.

The database is initialized automatically by Docker Compose.