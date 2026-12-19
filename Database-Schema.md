## Database Schema

PostgreSQL 16, managed with Sequelize migrations (`backend/db/migrations`) and seeded with the demo user, 55 videos, 6 genres, profile pictures and sample reviews (`backend/db/seeders`).

```mermaid
erDiagram
    ProfilePictures ||--o{ Users : "chosen by"
    Users ||--o{ Reviews : writes
    Videos ||--o{ Reviews : has
    Genres ||--o{ Videos : groups
    Users ||--o{ UserLists : "(unused)"
    Videos ||--o{ UserLists : "(unused)"

    Users {
        int id PK
        string username "4-30 chars, unique (any case)"
        string email "unique (any case)"
        string hashedPassword "bcrypt"
        int profilePictureId FK
    }
    ProfilePictures {
        int id PK
        string imageLink
    }
    Genres {
        int id PK
        string type
    }
    Videos {
        int id PK
        text embedURL "YouTube link"
        string title
        text about
        int genreId FK
        string developer
        string publisher
        string releaseDate
    }
    Reviews {
        int id PK
        int score "1 recommended, 0 not"
        boolean recommended
        text body
        int userId FK
        int videoId FK
    }
    UserLists {
        int id PK
        int userId FK
        int videoId FK
    }
```

Notes:
* Every table also has `createdAt` and `updatedAt`.
* A video's thumbnail isn't stored: it's worked out from its YouTube link.
* Indexes cover reviews by video and by user, videos by genre, and lower-case usernames and emails for case-insensitive lookups.
* `UserLists` was created for a future watch list and isn't used by the app yet.
