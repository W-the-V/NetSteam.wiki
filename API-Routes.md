## API Routes

All endpoints are under `/api` and return JSON. Requests that change data (`POST`, `PUT`, `PATCH`, `DELETE`) need the CSRF token: the server sets it in the `XSRF-TOKEN` cookie, and the client sends it back in the `XSRF-Token` header.

### Session and users

| Method | Path | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/session` | | The logged-in user, or `null` |
| `POST` | `/api/session` | | Log in with `credential` (username or email) and `password`. Rate-limited. |
| `DELETE` | `/api/session` | | Log out |
| `POST` | `/api/session/edit` | Required | Change your username and profile picture |
| `POST` | `/api/users` | | Sign up with `email`, `username` and `password`. Rate-limited. |
| `GET` | `/api/users/profile` | | The profile pictures to choose from |

### Videos and reviews

| Method | Path | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/home` | | Every video with its genre and review totals, plus the list of genres |
| `GET` | `/api/reviews/video/:videoId` | | A video's reviews, with each author's name and picture |
| `POST` | `/api/reviews/video/:videoId` | Required | Write a review: `score` (1 recommended, 0 not) and optional text |
| `POST` | `/api/reviews/:reviewId` | Required, author only | Edit your review |
| `DELETE` | `/api/reviews/:reviewId` | Required, author only | Delete your review |

### Other

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/csrf/restore` | Issue a fresh CSRF cookie (development only; in production the page load sets it) |

Validation errors come back as `{ "errors": [...] }`. Too many login or sign-up attempts return `429` with a message saying when to try again.
