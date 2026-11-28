# COOS-LR — Multi-Tenant Online Ordering for Local Restaurants

COOS-LR is a multi-tenant online ordering platform for independent restaurants, built with JavaScript, Node.js, Express, and PostgreSQL. It features restaurant-specific storefronts, customer ordering, staff dashboards, and centralized tenant management.

## 1. Project overview

One shared application serves multiple independent restaurants. Each restaurant operates its own storefront — its own menu, customers, and orders — while the platform, database, and deployment are shared. A new restaurant is onboarded by configuration, not by deploying a new copy of the system.

## 2. Business problem

Independent restaurants generally have two options for online ordering: pay a marketplace a commission on every order, or pay for a separate one-shop ordering system. COOS-LR is a third option — one shared, multi-tenant system that gives each restaurant its own storefront without per-order marketplace commissions or a separate deployment per shop.

## 3. Screenshots and demo

Live demo: working demonstration configured with three restaurant storefronts, using synthetic sample data only.

- Luigi's Pizzeria — /order/pizzeria-luigi
- Sakura Sushi — /order/sakura-sushi
- Brew & Bean Coffee — /order/brew-and-bean

*[Demo credentials are being rotated before the new README is published — no demo password is published here.]*

*[Add screenshots here: customer storefront, cart and checkout, staff dashboard, and order tracking — one image per view, with a one-line caption each.]*

## 4. Key features

- Multi-tenant data model — every menu, order, and account belongs to a tenant.
- Tenant resolution through restaurant-specific subdomain slugs.
- Three-role authentication — customers, restaurant staff, and platform admins — with bcrypt password hashing and session-based auth.
- Full ordering flow end to end: menu browsing, cart, checkout, and order tracking.
- Order tracking across four fulfillment statuses: Received, In-Progress, Ready, and Completed.
- Staff dashboards for menu and order management, with live order updates.
- Administrative functionality for platform-wide tenant oversight.
- Automatic deployment: Render rebuilds and redeploys on every push to GitHub.

## 5. Architecture

A single Node.js and Express application serves all tenants. Incoming requests are resolved to a tenant first; that tenant context then flows through the API layer into every database query, so menus, accounts, and orders are always read and written in the scope of one restaurant.

```
Customer request
      |
      v
Subdomain slug  -->  Tenant resolution  -->  Tenant context
      |
      v
Express REST API (routes scoped by tenant)
      |
      v
PostgreSQL (tenant-associated menus,
accounts, and orders)
```

This slug-to-tenant diagram is the core architectural idea of the project: tenant context is established once, at the edge of the request, and carried through to the database.
![Architecture — slug to tenant flow](docs/architecture.svg)


## 6. Technology stack

| Layer | Technology |
|---|---|
| Language | JavaScript |
| Runtime | Node.js 24.x |
| Backend | Node.js 24.x, Express |
| Database | PostgreSQL, SQL |
| Frontend | HTML, CSS, JavaScript |
| Authentication | Session-based auth, bcrypt |
| API testing | Postman |
| Version control | Git, GitHub |
| Deployment | Render |

## 7. Database schema

The PostgreSQL schema is relational and tenant-first: tenant-associated tables carry the tenant relationship, so a restaurant's menus, customer accounts, and orders can be queried in isolation from every other restaurant on the platform.

Note: No schema or migration file exists in the repo — the tables are provisioned in the Render-managed PostgreSQL database, and the columns below are inferred from seed.js and the route queries. Column types, primary keys, defaults and foreign keys are not stated in the repo and are not listed here.

| Table | Columns |
|---|---|
| tenants | tenant_id, name, subdomain, owner_name, phone, address, is_active |
| tenant_branding | tenant_id, primary_color, secondary_color, logo_text |
| users | user_id, tenant_id, email, password, full_name, role |
| menu_items | item_id, tenant_id, name, description, price, category, badge, is_available |
| orders | order_id, tenant_id, customer_name, customer_phone, delivery_address, special_notes, payment_method, status, total_amount, created_at, cancelled_reason |
| order_line_items | order_id, item_id, item_name, unit_price, quantity, subtotal |

![Database schema — six tables](docs/schema.svg)

## 8. API documentation

The REST API covers authentication, platform administration, the customer ordering flow, staff operations, order lookups, and tenant resolution — 29 endpoints, plus GET /health. Endpoints are grouped below by route file.

Order status flow: Received → In-Progress → Ready → Completed.

### auth

| Method | Endpoint |
|---|---|
| POST | /api/auth/login |
| POST | /api/auth/logout |

### admin

| Method | Endpoint |
|---|---|
| GET | /api/admin/dashboard |
| POST | /api/admin/onboard |
| GET | /api/admin/branding/:tenantId |
| PUT | /api/admin/branding/:tenantId |
| POST | /api/admin/tenant/:tenantId/toggle |
| GET | /api/admin/users |
| POST | /api/admin/users |
| GET | /api/admin/analytics |

### customer

| Method | Endpoint |
|---|---|
| GET | /api/customer/restaurants |
| GET | /api/customer/menu/:subdomain |
| POST | /api/customer/checkout |
| GET | /api/customer/order/:orderId/confirmation |
| GET | /api/customer/order/:orderId/status |

### staff

| Method | Endpoint |
|---|---|
| GET | /api/staff/dashboard |
| GET | /api/staff/order/:orderId |
| POST | /api/staff/order/:orderId/advance |
| POST | /api/staff/order/:orderId/cancel |
| GET | /api/staff/history |
| GET | /api/staff/menu |
| POST | /api/staff/menu |
| PUT | /api/staff/menu/:itemId |
| POST | /api/staff/menu/:itemId/toggle |
| DELETE | /api/staff/menu/:itemId |
| GET | /api/staff/analytics |

### orders

| Method | Endpoint |
|---|---|
| GET | /api/orders/:orderId/status |
| GET | /api/orders/:orderId |

### tenant

| Method | Endpoint |
|---|---|
| GET | /api/tenant/:subdomain |

### health

| Method | Endpoint |
|---|---|
| GET | /health |

## 9. Authentication and authorization

Authentication is session-based, with passwords hashed using bcrypt. Three roles are supported — customer, restaurant staff, and admin — and each role is intended to reach only its own surface: customers order and track, staff manage their own restaurant, and admins oversee tenants platform-wide.

## 10. Multi-tenant architecture

Tenant isolation lives in the application layer: there are no separate schemas per restaurant and no row-level security in the database, so every query must be scoped to the correct tenant. That design keeps onboarding simple — a new restaurant is a new tenant record, not a new deployment — and it makes disciplined query scoping the most important correctness and security rule in the codebase.

## 11. Installation and setup

Prerequisite: Node.js 24.x is required.

The repo has no .env.example file. Create a .env file in the project root with the following variables:

```
DATABASE_URL=<your PostgreSQL connection string>
JWT_SECRET=<your session secret>
PORT=3000
```

DATABASE_URL is the PostgreSQL connection string. JWT_SECRET is the express-session secret. PORT is optional and defaults to 3000.

**Warning: If JWT_SECRET is unset, the code falls back to 'dev-secret'. Do not run the application publicly with that fallback — always set a real JWT_SECRET.**

```
git clone https://github.com/Elihernandez1/COOS-LR-node.git
cd COOS-LR-node
npm install
npm run seed
npm start
```

- `npm start` — runs node server/index.js.
- `npm run dev` — runs the server with nodemon for development.
- `npm run seed` — runs node server/seed.js; seeds 3 tenants, 4 users, 24 menu items, and 2 demo orders, and skips if the database is already seeded.

Once the server is running, open http://localhost:3000.

## 12. Testing

API behavior is tested through Postman collections covering the ordering flow. Automated backend and integration tests — including automated tests that attempt cross-tenant data access — are a current milestone; see the roadmap below.

## 13. Security considerations

An honest status, stated plainly: a security audit of this project identified gaps that are being remediated before the demo is presented as production-ready — administrative endpoints that require enforced authentication and authorization, and order lookups that require enforced tenant scoping. Security remediation and automated tenant-isolation testing are in progress. The demo uses synthetic data only. Strengths already in place include bcrypt password hashing, parameterized SQL, and generic error responses.

## 14. Future development roadmap

- Complete security remediation: protected administrative endpoints and verified tenant isolation, with automated cross-tenant access tests.
- Expand automated backend and integration test coverage for critical functionality.
- Publish the database schema diagram.
- Improve analytics and reporting for restaurant staff.
- Record a short product demonstration video and link it in section 3.
