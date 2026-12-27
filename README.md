# 🏏 Krikbuzz Live

### Every Ball. Every Moment. Live.

**A Full-Stack Real-Time Cricket Scoring, Statistics, AI Insights & Fan Engagement Platform.**

Krikbuzz Live is a full-stack cricket platform designed to deliver real-time match experiences, ball-by-ball scoring, player and team statistics, AI-powered commentary, match predictions, fan engagement, and live match discussions.

Built using a modern monorepo architecture, the platform combines a Next.js frontend, Express.js backend, PostgreSQL database, Prisma ORM, Redis, Socket.IO, and AI integrations through Groq.

The application is designed around modular backend architecture, real-time communication, structured data management, secure authentication, and an extensible feature-based design.

---

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Key Features](#2-key-features)
- [3. Technology Stack](#3-technology-stack)
- [4. System Architecture](#4-system-architecture)
- [5. Monorepo Structure](#5-monorepo-structure)
- [6. Application Architecture](#6-application-architecture)
- [7. Database Architecture](#7-database-architecture)
- [8. Authentication and Security](#8-authentication-and-security)
- [9. Cricket Scoring Engine](#9-cricket-scoring-engine)
- [10. Real-Time Communication](#10-real-time-communication)
- [11. AI Integration](#11-ai-integration)
- [12. Application Modules](#12-application-modules)
- [13. REST API Architecture](#13-rest-api-architecture)
- [14. Frontend Architecture](#14-frontend-architecture)
- [15. Application Workflows](#15-application-workflows)
- [16. Engineering Challenges and Solutions](#16-engineering-challenges-and-solutions)
- [17. Technical Decisions and Trade-offs](#17-technical-decisions-and-trade-offs)
- [18. Installation and Local Development](#18-installation-and-local-development)
- [19. Environment Configuration](#19-environment-configuration)
- [20. Testing and Code Quality](#20-testing-and-code-quality)
- [21. Vercel Deployment](#21-vercel-deployment)
- [22. Deployment Architecture](#22-deployment-architecture)
- [23. Performance and Scalability](#23-performance-and-scalability)
- [24. Development Roadmap](#24-development-roadmap)
- [25. Future Improvements](#25-future-improvements)
- [26. Contribution Guidelines](#26-contribution-guidelines)
- [27. Author](#27-author)

---

# 1. Project Overview

Krikbuzz Live is a real-time cricket platform that brings together cricket match management, live scoring, statistics, AI-powered insights, and fan engagement.

Traditional score applications primarily focus on displaying match scores. Krikbuzz Live extends this experience by combining several interconnected systems:

- Real-time cricket scoring.
- Match and innings management.
- Team and player directories.
- Batting, bowling, and fielding statistics.
- Match winner predictions.
- Live fan chat.
- Match reactions and engagement.
- User notifications.
- AI-generated cricket commentary.
- AI innings summaries.
- AI match insights.
- AI-powered conversations.

The platform follows a modular full-stack architecture in which the frontend, backend, shared package, database, and real-time infrastructure have separate responsibilities.

### Core Objectives

1. Deliver live cricket scoring and match updates.
2. Maintain structured match, innings, player, and team information.
3. Provide secure user authentication and role-based access.
4. Support real-time fan communication.
5. Generate AI-assisted cricket commentary and insights.
6. Provide statistics and match-related analytics.
7. Maintain a modular architecture that can be extended.

## Project at a Glance

| Property          | Details                             |
| ----------------- | ----------------------------------- |
| Project           | Krikbuzz Live                       |
| Category          | Sports Technology / Cricket         |
| Architecture      | Full-stack monorepo                 |
| Runtime           | Bun                                 |
| Frontend          | Next.js 16                          |
| Backend           | Express.js 5                        |
| Database          | PostgreSQL 17                       |
| ORM               | Prisma 7                            |
| Cache and Pub/Sub | Redis 7                             |
| Real-Time         | Socket.IO                           |
| Authentication    | JWT, jose, Argon2                   |
| AI Providers | Groq |
| Frontend Hosting  | Vercel                              |
| API Hosting       | Persistent Node/Bun-compatible host |

---

# 2. Key Features

## 2.1 Authentication and User Management

- User registration.
- User login and logout.
- JWT-based authentication.
- HTTP-only cookie authentication.
- Bearer token authentication.
- Token refresh.
- Password hashing using Argon2.
- Role-based access using FAN and ADMIN roles.
- User profile and dashboard.

## 2.2 Match Management

- Create and manage cricket matches.
- Schedule matches.
- Manage match status.
- Retrieve match information.
- Calculate match results.
- Manage player of the match.

## 2.3 Team and Player Management

- Team directory.
- Player directory.
- Team information.
- Player roles.
- Player statistics.

## 2.4 Live Cricket Scoring

- Innings management.
- Ball-by-ball scoring.
- Runs and extras.
- Wickets.
- Match state tracking.
- Scorecards.
- Live match subscriptions.

## 2.5 Statistics and Analytics

- Batting statistics.
- Bowling statistics.
- Fielding statistics.
- Player leaderboards.
- Match-related statistics.

## 2.6 Fan Engagement

- Match chat.
- Chat reporting.
- Chat moderation.
- Match reactions.
- Reaction aggregates.
- User engagement.

## 2.7 Predictions

- Match winner predictions.
- User predictions.
- Prediction-related notifications.

## 2.8 Notifications

- Match started.
- Match completed.
- Innings started.
- Wicket fallen.
- Match result.
- Prediction result.
- Player of the match.

## 2.9 AI Features

- AI-generated ball-by-ball commentary.
- AI innings summaries.
- AI match insights.
- AI chat conversations.
- AI usage tracking.
- Token and latency logging.
- Groq provider support.

---

# 3. Technology Stack

Krikbuzz Live uses a modern TypeScript-oriented technology stack.

## 3.1 Complete Stack

| Layer            | Technology     | Version                  |
| ---------------- | -------------- | ------------------------ |
| Runtime          | Bun            | 1.3.14                   |
| Monorepo         | Bun Workspaces | Native                   |
| Backend          | Express.js     | 5.3.0                    |
| Frontend         | Next.js        | 16.5.3                   |
| UI               | React          | 19.3.1                   |
| Language         | TypeScript     | Repository configuration |
| Database         | PostgreSQL     | 17                       |
| ORM              | Prisma         | 7                        |
| Cache            | Redis          | 7                        |
| Redis Client     | ioredis        | Repository dependency    |
| Real-Time        | Socket.IO      | 4.8.4                    |
| Authentication   | jose           | Repository dependency    |
| Password Hashing | Argon2         | Repository dependency    |
| Styling          | Tailwind CSS   | 4.3.3                    |
| UI Primitives    | @base-ui/react | 1.10.0                   |
| Validation       | Zod            | 4.6.7                    |
| Logging          | Pino           | 10.4.0                   |
| AI Providers | Groq | Configurable |
| Testing          | Vitest         | Repository dependency    |
| Infrastructure   | Neon + Upstash | Managed cloud services   |
| Frontend Hosting | Vercel         | —                        |

## 3.2 Why These Technologies Are Used

### Bun

Bun is the JavaScript runtime and package manager used by the monorepo.

Responsibilities:

- Dependency installation.
- Workspace management.
- Running development scripts.
- Executing project commands.
- Managing multiple applications.

### Bun Workspaces

The project uses a monorepo structure with:

- `apps/api`
- `apps/web`
- `packages/shared`

This makes it possible to maintain multiple applications and reusable code within one repository.

### Express.js

Express.js powers the backend API.

Responsibilities:

- HTTP request handling.
- Middleware execution.
- API routing.
- Authentication integration.
- Business module integration.
- Error handling.

### Next.js

Next.js powers the frontend using the App Router.

Responsibilities:

- Page routing.
- React rendering.
- User interfaces.
- Application navigation.
- Frontend integration with backend services.

### PostgreSQL

PostgreSQL is the primary relational database.

It stores structured application information, including:

- Users.
- Teams.
- Players.
- Matches.
- Innings.
- Balls.
- Predictions.
- Chat messages.
- Notifications.
- AI conversations and outputs.

### Prisma ORM

Prisma provides structured database access.

Responsibilities:

- Database models.
- Type-safe queries.
- Relational data access.
- Database client generation.
- Database operations.

### Redis

Redis supports:

- Caching and shared infrastructure.
- Rate limiting.
- Socket.IO cross-instance communication through its Redis adapter.

### Socket.IO

Socket.IO enables bidirectional real-time communication between connected clients and the backend.

### Zod

Zod is used for validation, including environment configuration validation.

### Pino

Pino provides structured logging for backend operations.

### jose and Argon2

- `jose` supports JWT-related authentication.
- `argon2` provides password hashing.

### Groq

Groq powers the application's AI functionality through configurable provider integration.

---

4. System Architecture

Krikbuzz Live uses a modular monorepo architecture with separately deployed frontend and backend applications.

## 4.1 High-Level Architecture

```mermaid
flowchart TB
    USER["User / Browser"]

    subgraph FRONTEND["Frontend Layer"]
        NEXT["Next.js 16"]
        REACT["React 19"]
        AUTHUI["Authentication Provider"]
        SOCKETCLIENT["Socket.IO Client"]
        APICLIENT["Typed API Client"]
    end

    subgraph BACKEND["Backend Layer"]
        EXPRESS["Express.js 5"]
        MIDDLEWARE["Middleware"]
        ROUTES["API Routes"]
        MODULES["Feature Modules"]
        SOCKET["Socket.IO Server"]
        EMITTERS["Socket Emitters"]
    end

    subgraph DATA["Data Layer"]
        PRISMA["Prisma ORM"]
        POSTGRES[("PostgreSQL 17")]
        REDIS[("Redis 7")]
    end

    subgraph AI["AI Layer"]
        AISERVICE["AI Service"]
        GROQ["Groq"]
    end

    SHARED["@krikbuzz/shared"]

    USER --> NEXT
    NEXT --> REACT
    REACT --> AUTHUI
    REACT --> APICLIENT
    REACT --> SOCKETCLIENT

    APICLIENT -->|"HTTP / JSON"| EXPRESS
    SOCKETCLIENT <-->|"WebSocket / Polling"| SOCKET

    EXPRESS --> MIDDLEWARE
    MIDDLEWARE --> ROUTES
    ROUTES --> MODULES
    MODULES --> PRISMA
    PRISMA --> POSTGRES

    MODULES --> REDIS
    SOCKET --> REDIS
    SOCKET --> EMITTERS

    MODULES --> AISERVICE
    AISERVICE --> GROQ

    NEXT -.-> SHARED
    EXPRESS -.-> SHARED
```

The frontend communicates with the backend using HTTP APIs and Socket.IO.

The backend handles application business logic and database operations. Redis provides shared infrastructure, while AI services communicate with configured external providers.

The shared package provides reusable types and utilities across applications.

## 4.2 Monorepo Architecture

```mermaid
flowchart TB
    ROOT["Krikbuzz Live Repository"]
    ROOT --> WORKSPACE["Bun Workspaces"]

    WORKSPACE --> API["apps/api"]
    WORKSPACE --> WEB["apps/web"]
    WORKSPACE --> SHARED["packages/shared"]

    API --> APISRC["src"]
    APISRC --> MODULES["modules"]
    APISRC --> REALTIME["realtime"]
    APISRC --> LIB["lib"]
    APISRC --> CONFIG["config"]

    API --> SCHEMA["prisma/schema.prisma"]

    WEB --> WEBAPP["src/app"]
    WEB --> COMPONENTS["src/components"]
    WEB --> WEBLIB["src/lib"]

    ROOT --> SEED["prisma/seed.ts"]
    ROOT --> DEPLOY["deployment"]
```

## 4.3 Request Lifecycle

```mermaid
flowchart TD
    A["User Action"] --> B["Next.js Frontend"]
    B --> C["API Client"]
    C --> D["HTTP Request"]
    D --> E["Express Application"]
    E --> F["Middleware"]
    F --> G["API Route"]
    G --> H["Feature Module"]
    H --> I["Business Logic"]
    I --> J["Prisma ORM"]
    J --> K[("PostgreSQL")]
    K --> L["API Response"]
    L --> M["Frontend State Update"]
    M --> N["Updated UI"]
```

---

# 5. Monorepo Structure

The repository is organized into independent applications and shared packages.

```text
krikbuzz-live/
│
├── apps/
│   │
│   ├── api/
│   │   ├── src/
│   │   │   ├── modules/
│   │   │   │   ├── auth/
│   │   │   │   ├── matches/
│   │   │   │   ├── teams/
│   │   │   │   ├── players/
│   │   │   │   ├── innings/
│   │   │   │   ├── scoring/
│   │   │   │   ├── statistics/
│   │   │   │   ├── predictions/
│   │   │   │   ├── chat/
│   │   │   │   ├── notifications/
│   │   │   │   ├── engagement/
│   │   │   │   └── ai/
│   │   │   │
│   │   │   ├── realtime/
│   │   │   │   ├── socket.ts
│   │   │   │   ├── emitters.ts
│   │   │   │   ├── chat.socket.ts
│   │   │   │   ├── engagement.socket.ts
│   │   │   │   └── notification.socket.ts
│   │   │   │
│   │   │   ├── lib/
│   │   │   │   ├── prisma.ts
│   │   │   │   ├── redis.ts
│   │   │   │   ├── rate-limit.ts
│   │   │   │   └── logger.ts
│   │   │   │
│   │   │   ├── config/
│   │   │   │   └── env.ts
│   │   │   │
│   │   │   ├── app.ts
│   │   │   └── server.ts
│   │   │
│   │   └── prisma/
│   │       └── schema.prisma
│   │
│   └── web/
│       ├── src/
│       │   ├── app/
│       │   ├── components/
│       │   └── lib/
│       │       ├── api.ts
│       │       ├── types.ts
│       │       ├── format.ts
│       │       └── utils.ts
│       │
│       └── vercel.json
│
├── packages/
│   └── shared/
│
├── prisma/
│   └── seed.ts
│
├── deployment/

├── package.json
├── bun.lock
└── README.md
```

_This tree highlights the documented structure; inspect the repository for additional files and nested modules._
## 5.1 Backend Directory Responsibilities

| Directory   | Responsibility                      |
| ----------- | ----------------------------------- |
| `modules/`  | Feature-specific backend logic      |
| `realtime/` | Socket.IO server and event handlers |
| `lib/`      | Shared backend infrastructure       |
| `config/`   | Environment validation              |
| `prisma/`   | Database schema                     |

### Important Backend Files

| File                   | Responsibility                           |
| ---------------------- | ---------------------------------------- |
| `app.ts`               | Express application and middleware setup |
| `server.ts`            | Server bootstrap and graceful shutdown   |
| `config/env.ts`        | Zod environment validation               |
| `lib/prisma.ts`        | Prisma client                            |
| `lib/redis.ts`         | Redis connection                         |
| `lib/rate-limit.ts`    | Redis-based rate limiting                |
| `lib/logger.ts`        | Pino logging                             |
| `realtime/socket.ts`   | Socket.IO initialization                 |
| `realtime/emitters.ts` | Reusable event emitters                  |

## 5.2 Frontend Directory Responsibilities

| Directory     | Responsibility                    |
| ------------- | --------------------------------- |
| `app/`        | Next.js routes and pages          |
| `components/` | Reusable React components         |
| `lib/`        | API, types, formatting, utilities |

### Important Frontend Files

- `api.ts`: Typed API communication through `apiFetch()`.
- `types.ts`: TypeScript application types.
- `format.ts`: Formatting helpers.
- `utils.ts`: General-purpose utilities.
- `socket-provider`: Socket.IO client connection.
- `auth-provider`: Authentication state.
- `providers`: Combined provider wrapper.

---

# 6. Application Architecture

## 6.1 Backend Architecture

The Express backend uses feature-oriented modular organization.

```mermaid
flowchart TD
    CLIENT["Frontend Client"]
    APP["Express app.ts"]

    CLIENT --> APP

    APP --> SECURITY["Security Middleware"]
    SECURITY --> VALIDATION["Request / Environment Validation"]
    VALIDATION --> ROUTES["API Routes"]

    ROUTES --> AUTH["Auth Module"]
    ROUTES --> MATCHES["Matches Module"]
    ROUTES --> SCORING["Scoring Module"]
    ROUTES --> STATISTICS["Statistics Module"]
    ROUTES --> CHAT["Chat Module"]
    ROUTES --> AI["AI Module"]

    AUTH --> DB["Prisma"]
    MATCHES --> DB
    SCORING --> DB
    STATISTICS --> DB
    CHAT --> DB
    AI --> DB

    DB --> PG[("PostgreSQL")]
```

## 6.2 Frontend Architecture

```mermaid
flowchart TB
    USER["Browser"]
    APP["Next.js App Router"]

    USER --> APP

    APP --> PAGES["Application Pages"]
    APP --> PROVIDERS["Provider Layer"]

    PROVIDERS --> AUTH["Auth Provider"]
    PROVIDERS --> SOCKET["Socket Provider"]

    PAGES --> COMPONENTS["Reusable Components"]
    COMPONENTS --> API["Typed API Client"]
    COMPONENTS --> TYPES["Shared Types"]
    COMPONENTS --> FORMAT["Formatting Utilities"]

    API --> BACKEND["Express API"]
    SOCKET <-->|"Real-Time Events"| SERVER["Socket.IO Server"]
```

