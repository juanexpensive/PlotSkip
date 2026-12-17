<p align="center">
  <img src="mobile/assets/icon.png" width="96" alt="Plotea logo">
</p>

<h1 align="center">Plotea</h1>

<p align="center">
  A social mobile app for film and TV fans: log what you watch, review it, build shared lists and follow people with similar taste.
</p>

<p align="center">
  React Native · Expo · TypeScript · FastAPI · PostgreSQL · SQLAlchemy · pytest
</p>

---

Plotea is my final project for the Higher National Diploma in Multiplatform Application Development (DAM). I designed and built it on my own, from the database to the mobile app, between March and June 2026.

## At a glance

| | |
| --- | --- |
| **API** | 65 REST endpoints in FastAPI, fully async |
| **Tests** | 114 automated API tests with pytest, run on every push with GitHub Actions |
| **Database** | PostgreSQL with 16 SQLAlchemy models and 12 Alembic migrations |
| **Architecture** | Clean Architecture in both the backend and the mobile app |
| **Integrations** | TMDB (film data), Expo push notifications, Resend (password-reset email) |

## Features

- **Discover** films and series from TMDB, with search, a home feed and localized titles.
- **Track** what you watch: a watch diary plus a status per title (watchlist, watched...).
- **Review** titles, vote on reviews and comment on them.
- **Lists**: create, reorder and share lists, and invite other users to edit them with you.
- **Social**: follow people, see their activity feed, profiles, stats and favourite titles.
- **Account**: sign-up, login, password reset by email, profile picture upload and push notifications.

## Architecture

```mermaid
flowchart LR
    App["Mobile app<br/>React Native + Expo"] -->|"REST + JWT"| API["FastAPI backend"]
    API --> DB[("PostgreSQL")]
    API --> TMDB["TMDB API"]
    API --> Mail["Resend<br/>(email)"]
    API --> Push["Expo Push<br/>(notifications)"]
```

The backend follows Clean Architecture. Each feature is a use case that depends on interfaces, not on FastAPI or SQLAlchemy, so the business rules can be tested and changed in isolation:

```text
backend/app/
├── domain/          # entities, repository interfaces and use cases (auth, lists, media, reviews, social, watchlog)
├── data/            # SQLAlchemy models and repository implementations
├── infrastructure/  # config, database, auth, TMDB client, email, rate limiting
└── presentation/    # FastAPI routers, schemas and error handlers

mobile/
├── app/             # screens with Expo Router (tabs: home, diary, lists, social, profile)
└── src/             # domain, data, infrastructure (HTTP, secure storage, notifications) and presentation layers
```

## Engineering decisions

- **Secure sessions.** 15-minute JWT access tokens plus refresh tokens that rotate on every use. Refresh and password-reset tokens are stored only as SHA-256 hashes; passwords are hashed with bcrypt. On the phone, tokens live in the device's secure storage.
- **Abuse protection.** Rate limits on login, sign-up and password reset.
- **Fast, isolated tests.** The suite runs the real FastAPI app through an ASGI client against an in-memory SQLite database, so it needs no external services.
- **Versioned schema.** Every database change goes through an Alembic migration.
- **Reproducible delivery.** The backend ships as a Docker image, and a GitHub Actions workflow runs the tests and builds that image on every push and pull request.

## Run the API with Docker

No Python or database setup needed. The compose file starts PostgreSQL and the API, and applies the Alembic migrations on startup:

```bash
docker compose up --build
```

The API is then on `http://localhost:8000` (interactive docs at `/docs`, health check at `/health`). Set `TMDB_API_KEY` in your shell to enable film search.

## Run it locally

Requirements: Python 3.12, Node.js 20 and a [TMDB API key](https://developer.themoviedb.org/).

```bash
# Backend
cd backend
python -m venv .venv
.venv\Scripts\activate            # Windows (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
cp .env.example .env              # fill in DATABASE_URL, SECRET_KEY and TMDB_API_KEY
alembic upgrade head
uvicorn app.main:app --reload

# Mobile app (in another terminal)
cd mobile
npm install
npx expo start
```

Step-by-step setup (in Spanish): [SETUP.md](SETUP.md). Deployment notes: [DEPLOY.md](DEPLOY.md).

## Tests

```bash
cd backend
python -m pytest ../tests -q
```

The suite covers sign-up, login, token refresh and logout, password reset, search, localization, watch statuses, the watch diary, reviews, lists, the social features and notifications.

## Author

Juan Caro Vaquero · [LinkedIn](https://www.linkedin.com/in/dev-juan-caro-vaquero) · [Portfolio](https://juanexpensive.github.io/)
