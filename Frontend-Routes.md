## Frontend Routes

The app has two pages. Everything else (login, sign-up, videos, profile, search results) opens as a dialog or panel over the current page.

| Path | Page | Who sees it |
|---|---|---|
| `/` | **Front page**: headline, email sign-up bar, links to log in or try the demo account | Logged-out visitors. Logged-in users are sent to `/home`. |
| `/home` | **Home**: featured trailer, Trending row and a row per genre | Logged-in users. Logged-out visitors are sent to `/`. |
| anything else | Redirects to `/` | Everyone |

### Dialogs and panels

| Dialog | Opened from |
|---|---|
| Login | The front page's **Log in** link, or the sign-up dialog |
| Sign up | The front page's **Get started** bar, or the login dialog |
| Video details | Any thumbnail, a search result, or **Show more** on the featured trailer |
| Profile | The account menu (profile picture in the header) |
| Search results | Typing in the header's search box |
| About menu | **About** in the header: links to the developer's profiles |
