## Features

### Accounts
* **Sign up** with an email, username and password from the front page. The email typed into the front page's bar carries into the sign-up dialog.
* **Log in** with a username or email. Sessions survive a page reload.
* **Demo account**: one click logs in as a seeded demo user, no sign-up needed.
* **Profile**: change your username and pick a profile picture from a preset set. The demo account's username can't be changed.
* Rules: usernames are 4 to 30 characters, can't contain "@", and are unique regardless of letter case. Passwords are at least 8 characters.

### Home page
* **Featured trailer** at the top, with the game's artwork, description, review score, release date, developer, publisher and genre. **Show more** opens the full video dialog.
* **Trending** row: games with at least 10 reviews. Hovering a Trending thumbnail features that game at the top.
* **A row per genre**: Survival, Open World, Action, Multiplayer, RPG and Strategy, as scrolling carousels.
* The catalog is seeded with 55 game trailers. Videos are added through the seed data, not by users.

### Video dialog
* Opens over the page when a thumbnail is clicked. It plays the YouTube trailer and shows the game's details and reviews.
* The page title changes to the game while the dialog is open.

### Reviews
* Logged-in users can **write a review**: recommend the game or not, plus optional text.
* Authors can **edit** (including switching the recommendation) or **delete** their own reviews. No one can edit or delete someone else's.
* Each game shows an overall **review score** in the style of game stores, from "Overwhelmingly Negative" to "Overwhelmingly Positive", with the number of reviews. It updates as soon as a review is added, changed or removed.

### Search
* The search box in the header finds games by **title or genre**, ignoring letter case. Clicking a genre on a game's details also searches for it.
* Results open over the page. Escape closes them.

### Accessibility
* Keyboard support throughout: a skip link, visible focus, menus that open with Enter or Space and close with Escape, and dialogs that keep focus inside.
* Screen reader labels on icon-only buttons, form errors announced as alerts, and color contrast checked against WCAG AA.
* Layouts work down to 320px wide, and animations respect the reduced-motion setting.
* Automated accessibility checks (axe-core) run on every screen and dialog in CI.
