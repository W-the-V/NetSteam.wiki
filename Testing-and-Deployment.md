## Testing and Deployment

### Test suites

| Suite | Tool | What it covers |
|---|---|---|
| Backend | Vitest and Supertest, against a real PostgreSQL database | API routes, validation, auth, CSRF, rate limiting, security headers |
| Frontend | Vitest, Testing Library, MSW and axe-core | Components, Redux store, keyboard behavior, and automated accessibility checks on every screen and dialog |
| End-to-end | Playwright, against the production Docker image | Sign-up, login, search and the full review lifecycle in a real browser, on desktop and mobile sizes |

Both unit suites must stay above a minimum code coverage, or CI fails.

Run them locally:

```
npm test               # backend and frontend unit tests
npm run test:coverage  # the same, with coverage minimums
npm run test:e2e       # Playwright, against a running server (E2E_BASE_URL)
```

### CI/CD pipeline

```
push to main ──► CI ──────────────────────────► Deploy to Azure
                 • backend: lint, tests,         • build the Docker image
                   coverage, audit                • boot it against PostgreSQL and smoke-test it
                 • frontend: tests, coverage,    • push it to Azure Container Registry
                   build, audit, lint             • roll the Container App onto it
                 • end-to-end: Playwright on     • run the read-only Playwright smoke tests
                   the production image             on the live site, and roll back to the
                 • infrastructure: Bicep and        previous image if they fail
                   setup script checks
```

Pull requests run CI only. A deploy starts only after every CI job passes on `main`.

### Hosting

* **Azure Container Apps** runs the Docker image (Node 24, Express serving the API and the built React app). One replica stays running, so pages load without a cold start.
* **Azure Database for PostgreSQL** holds the data. The app runs its migrations and seeders when it starts.
* GitHub Actions signs in to Azure with OIDC, so no passwords or keys are stored in GitHub.
* The infrastructure is described in Bicep (`infra/main.bicep`) and set up with `infra/setup.ps1`. See `infra/README.md` in the repository.
