# OlaMart

OlaMart is a server-rendered online-shop learning project built with Node.js, Express, EJS and MongoDB. It explores the MVC separation of routing, business logic, persistence and presentation.

**Status:** Historical learning project (last source milestone: May 2023). Current runtime compatibility, security and checkout completion have not been verified. Do not use this version for real customers or payments, or deploy it publicly.

## What the project explores
- Catalog: product listing and detail pages, MongoDB-backed records.
- Accounts: signup, login, logout, bcrypt password hashing and session-backed authentication.
- Cart: add/update quantities, calculate totals, refresh prices.
- Administration: product CRUD, image uploads and order status management.
- Orders: records and account history; initial Stripe Checkout integration.

Payment reconciliation, robust validation, modern dependency security and authorization tests remain incomplete. A checkout redirect is not confirmation of payment.

## Follow a request
- `app.js`: Express, EJS, sessions, middleware and database startup.
- `routes/`: endpoints and controller delegation.
- `controllers/`: handles requests, selects views or returns JSON.
- `models/`: Product, Cart, User and Order logic.
- `views/` and `public/`: EJS screens and static assets.
- `data/database.js` and `config/session.js`: database and session store.

**Learning exercise:** Trace `GET /products` through the product controller and `Product.findAll()` to EJS; then trace `POST /cart/items` to the session-backed cart.

## Local setup notes
The repository includes `package.json`, lockfile and `.env.example`. The original start script is `npm start` (Nodemon); default local MongoDB is `online-shop` at port 27017, app port 3000. A safe, repeatable demo is the next milestone, not a verified installation guide. Review dependencies and session configuration first; use only synthetic test data and isolated/mock test payments. Never commit credentials or customer data. No automated test script currently exists.

## Learning roadmap
1. Modernize dependencies and safe configuration.
2. Add synthetic catalog fixtures and catalog/cart smoke tests.
3. Test authorization, input validation, sessions and uploads.
4. Validate order transitions and verified test-only payment reconciliation.
5. Document each milestone and its reproducible test results.

## History
- [May 12, 2023 — environment configuration](https://github.com/mhaephor/olamart/commit/fda444aeabfe88b430bb189c7ccd0f7780d095ad)
- [May 18, 2023 — documentation folder](https://github.com/mhaephor/olamart/commit/aa039de1fd46229c649536b45005b19df60d4d7c)

This repository preserves an earlier learning journey. The roadmap records future work, not completed features or production experience.
