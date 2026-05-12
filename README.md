# UEFA Champions League Player Tracker ⚽

> A production-ready, full-stack web application tracking **886 players** across **36 UEFA Champions League teams** for the 2024–25 season. Spring Boot REST API, React SPA, automated Python data pipeline, and OAuth2-protected admin dashboard.

![Java](https://img.shields.io/badge/Java-17-orange.svg)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen.svg)
![React](https://img.shields.io/badge/React-18-blue.svg)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-blue.svg)
![Python](https://img.shields.io/badge/Python-3.9%2B-yellow.svg)
![Tailwind](https://img.shields.io/badge/Tailwind-3-38bdf8.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## Highlights

- **886 players, 36 teams, 86 nationality mappings** — full UCL 2024–25 league-phase coverage scraped from FBref
- **15 REST endpoints** across 4 controllers (10 public read endpoints + 5 protected admin CRUD endpoints)
- **9 page components, 4 reusable React components**, multi-parameter filtering (sort by Goals / Assists / xG / xAG; filter by nationality, position, team, minimum goals)
- **Enterprise OAuth2/OIDC** via Google with JWT validation and email-allowlist role-based access control
- **Automated Python ETL** with BeautifulSoup scraping → CSV → PostgreSQL bulk loading via `psycopg2`
- **~996 standardized image assets** managed by the data pipeline (878 player photos organized by team, 76 country flags, 38 team logos, 4 position icons)

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        FRONTEND (React + Vite)              │
│  9 pages: Home, Teams, TeamPlayers, Nations, NationPlayers, │
│           Positions, PositionPlayers, Leaderboard, Admin    │
│  4 components: Navbar, PlayerCard, Login, ProtectedRoute    │
│  Axios HTTP client, React Router 6, Tailwind CSS 3          │
└──────────────────────────────┬──────────────────────────────┘
                               │  REST / JSON
┌──────────────────────────────▼──────────────────────────────┐
│                BACKEND (Spring Boot 3 + Spring Security)    │
│  4 controllers: Player, AdminPlayer, Auth, Home             │
│  2 services: PlayerService (filtering), AdminPlayerService  │
│  1 repository: PlayerRepository (9 JPQL queries)            │
│  Security: OAuth2/OIDC (Google) + JWT + email allowlist     │
└──────────────────────────────┬──────────────────────────────┘
                               │  JDBC / JPA
┌──────────────────────────────▼──────────────────────────────┐
│                  POSTGRESQL  (players table)                │
└─────────────────────────────────────────────────────────────┘
                               ▲
                               │  bulk insert via psycopg2
┌──────────────────────────────┴──────────────────────────────┐
│                  DATA PIPELINE  (Python 3.9+)               │
│  FBref scraper (BeautifulSoup + cURL)                       │
│  Asset downloaders: ESPN team logos, FlagCDN flags          │
│  PostgreSQL import (psycopg2)                               │
└─────────────────────────────────────────────────────────────┘
```

## Tech Stack

| Layer | Stack |
|---|---|
| **Frontend** | React 18, Vite 5, React Router 6, Tailwind CSS 3, Axios |
| **Backend** | Java 17, Spring Boot 3, Spring Security 6 (OAuth2/JWT), Spring Data JPA, Hibernate 6, Lombok, Jakarta Validation |
| **Database** | PostgreSQL 15 |
| **Data Pipeline** | Python 3.9+, BeautifulSoup4, pandas, psycopg2, requests |
| **Build & Deploy** | Maven, Vite, Docker-ready |

## REST API (15 endpoints)

### Public — `PlayerController` (10 endpoints)
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/players` | All players with full stats |
| GET | `/api/players/teams` | Unique teams |
| GET | `/api/players/teams/{team}` | Roster for one team |
| GET | `/api/players/nationalities` | Distinct nationalities (86 mapped) |
| GET | `/api/players/nationalities/{country}` | Players from one nation |
| GET | `/api/players/positions` | Position categories (GK/DF/MF/FW) |
| GET | `/api/players/positions/{position}` | Players in a position (multi-position aware) |
| GET | `/api/players/leaderboard` | Sortable rankings (Goals / Assists / xG / xAG) |
| GET | `/api/players/filter` | Multi-parameter filter |
| GET | `/api/players/search` | Name search |

### Protected — `AdminPlayerController` (5 endpoints, admin-only)
| Method | Endpoint | Operation |
|---|---|---|
| GET | `/api/players/{id}` | Read one (authenticated) |
| POST | `/api/players` | Create |
| PUT | `/api/players/{id}` | Full replace |
| PATCH | `/api/players/{id}` | Partial update |
| DELETE | `/api/players/{id}` | Delete with confirmation |

### Auth — `AuthController` (1 endpoint)
- `GET /auth/me` — current user identity + admin status

## Security Model

`AdminGuard` accepts three authentication principal types and resolves the user's email against a configured allowlist:

1. `OidcUser` — Google sign-in (OpenID Connect)
2. `DefaultOAuth2User` — generic OAuth2
3. `JwtAuthenticationToken` — API-issued JWT

```java
@Value("${app.admin.emails:}")
private Set<String> allowedEmails;  // case-insensitive matching
```

## Data Pipeline

```
FBref HTML  →  BeautifulSoup parse  →  13 stat columns × 886 rows  →  CSV  →  psycopg2 bulk insert  →  PostgreSQL
                                                                                   ↓
                                  Asset downloaders → 38 team logos + 76 flags + 878 player photos
```

The scraper handles dynamic HTML by extracting embedded comments (FBref's anti-bot tactic), normalizes UTF-8 for diacritical characters in player names, and standardizes asset filenames via slugification (lowercase-dashed).

## Getting Started

### Prerequisites
- Java 17+, Maven 3.8+
- Node.js 18+, npm
- Python 3.9+
- PostgreSQL 15

### Backend

```bash
cd ucl-tracker-backend
./mvnw spring-boot:run
# API on http://localhost:8080
```

### Frontend

```bash
cd ucl-tracker-frontend
npm install
npm run dev
# UI on http://localhost:5173
```

### Data Pipeline (one-time setup)

```bash
cd ucl-tracker-data
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

python uefachampionsleague_data_scraper.py     # FBref → CSV
python download_team_logos.py                   # ESPN → /public/team-logos
python download_country_flags.py                # FlagCDN → /public/flags
python download_player_photos.py                # → /public/player-photos
python import_to_postgres.py                    # CSV → PostgreSQL
```

## Project Structure

```
ucl-tracker-project/
├── ucl-tracker-backend/        # Spring Boot REST API
│   └── src/main/java/com/ucltracker/ucl_tracker_backend/
│       ├── controller/         # 4 controllers
│       ├── service/            # 2 services
│       ├── repository/         # PlayerRepository (9 JPQL queries)
│       ├── model/              # Player entity
│       ├── security/           # AdminGuard, OAuth2/JWT config
│       └── exception/          # GlobalExceptionHandler
├── ucl-tracker-frontend/       # React + Vite SPA
│   └── src/
│       ├── pages/              # 9 pages
│       ├── components/         # 4 components
│       ├── context/            # AuthContext
│       └── api.js              # Axios + interceptors
└── ucl-tracker-data/           # Python ETL
    ├── uefachampionsleague_data_scraper.py
    ├── download_team_logos.py
    ├── download_country_flags.py
    ├── download_player_photos.py
    ├── import_to_postgres.py
    └── ucl_player_stats_2024.csv
```

## License

MIT
