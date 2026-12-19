## Welcome to the NetSteam wiki

NetSteam is a review site for video game trailers. Visitors watch trailers, read each game's details, and recommend or pass on it, with an overall review score that updates live across the site. The layout borrows from streaming sites (rows of trailers by genre) and game stores (the details and review score for each game).

**Live site:** https://www.netsteam-demo.com. Use **Try the demo account** on the front page to look around without signing up.

### Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 19, Redux 5 (with redux-thunk), React Router 8, Vite, react-modal, react-player |
| Backend | Node.js 24, Express 5, Sequelize 6, express-validator |
| Database | PostgreSQL 16 |
| Security | bcrypt password hashing, JWT session cookie, CSRF tokens, rate-limited login and sign-up, Helmet with a strict Content Security Policy |
| Testing | Vitest (API, component and accessibility tests), Playwright (end-to-end) |
| Hosting | Docker image on Azure Container Apps, Azure Database for PostgreSQL, deployed by GitHub Actions |

### Pages in this wiki

* **[Features](./MVP-Feature-List)**: what the app does today.
* **[Frontend Routes](./Frontend-Routes)**: pages and dialogs.
* **[API Routes](./API-Routes)**: the backend's JSON endpoints.
* **[Database Schema](./Database-Schema)**: tables, columns and relationships.
* **[Testing and Deployment](./Testing-and-Deployment)**: the test suites and the CI/CD pipeline to Azure.
