# UzMarket Germany Real MVP

UzMarket Germany is a marketplace for Uzbeks in Germany. It supports two account types, four interface languages, listings, admin approval flow, and the first backend APIs for conversations.

## Structure

- `apps/api`: Java Spring Boot API
- `apps/web`: Next.js frontend

## Local Development

Run the backend:

```bash
cd apps/api
mvn spring-boot:run
```

Run the frontend:

```bash
cd apps/web
npm install
npm run dev
```

Open:

```text
http://localhost:3000
```

The frontend expects the API at:

```text
http://localhost:8080
```

Run full stack with Docker Compose:

```bash
# build and run all services (Postgres, MailHog, API, frontend)
APP_JWT_SECRET=replace-with-strong-secret docker-compose up --build
```

MailHog web UI: http://localhost:8025 (SMTP on 1025)

## Test Account

Seeded host account:

```text
aziza@example.com
password
```

## First Production Steps

1. Replace local H2 with PostgreSQL using `application-postgres.yml`.
2. Add JWT tokens instead of local browser user storage.
3. Add real image upload with Cloudinary.
4. Add admin login and approval screen.
5. Add Telegram bot for approved listing reposts.
6. Add Stripe or manual payment flow for featured listings.

## Business MVP Scope

Build only these categories first:

- Housing
- Goods
- Services
- Jobs
- Vehicles

First paid feature:

- Featured listing / boost for hosts and sellers.
# UzMarket
