# ChessHub UI - Architecture Overview

This document provides a comprehensive architectural overview of the **ChessHub UI** project. It details the technology stack, specific architectural patterns applied, folder structures, and the deployment strategy.

## 1. High-Level Architecture

The ChessHub UI is a single-page application (SPA) built with React. It functions as the frontend client in a larger microservice-oriented architecture, communicating primarily with the backend application (`chesshub-core`) using a RESTful API.

### Key Architectural Concepts

*   **Contract-First API Integration:** The UI does not manually define all backend models and endpoints. Instead, it relies on a generated API client (`@benaurel/chesshub-core-client`). This ensures strict type safety and consistency between the frontend and backend.
*   **BFF (Backend-For-Frontend) Pattern Mapping:** The application utilizes a dedicated layer (located in `bff/` and `src/utils/mapper.ts`) to translate raw Data Transfer Objects (DTOs) and models from the API into ViewModels (`*.vm.ts`) tailored for the frontend rendering.
*   **Component-Based Design:** The UI is strictly segmented into reusable atomic components (`src/components/`) and complex route-level views (`src/pages/`).
*   **Global Layout & Routing:** Managed centrally via `React Router v7`. Routes are enumerated in a centralized configuration (`src/routes.ts`) avoiding magic strings across navigation links.

---

## 2. Technology Stack

*   **Framework:** React 19
*   **Language:** TypeScript
*   **Build Tool & Dev Server:** Vite 6
*   **Styling:** TailwindCSS 4, augmented with Material-UI (MUI) for complex data grids, icons, and date pickers.
*   **State Management:** React Context API (e.g., `AuthContext`, `LookupContext`).
*   **API Client:** Axios combined with OpenAPI generated SDKs (`@benaurel/chesshub-core-client`).
*   **Routing:** React Router DOM (v7).
*   **Chess Logic & Board:** `chess.js` for game rules validation and `@lichess-org/chessground` for the interactive chessboard UI.
*   **Testing:** Vitest for unit/integration testing, configured with `jsdom` testing environments.

---

## 3. Project Structure

The repository is modularly structured to enforce separation of concerns:

```text
chesshub-ui/
├── bff/                        # Backend-for-frontend layer; API mappers and ViewModels creation
│   ├── src/clients/            # Mapped API clients extending the core SDK
│   ├── src/mapper/             # Translation logic from API Models to ViewModels (e.g., user.mapper.ts)
│   └── src/utils/              # Helpers for PGN parsing and game states 
├── src/                        # Core React source code
│   ├── api/                    # Centralized axios configuration and API singleton exports (chesshub.ts)
│   ├── components/             # Reusable UI components (Headers, Tables, ChessBoard, etc.)
│   ├── context/                # Global State definitions (AuthContext.tsx, LookupContext.ts)
│   ├── pages/                  # Page-level components matched directly to Routes
│   ├── types/                  # Typescript interfaces separated by role
│   │   ├── dtos/               # Data Transfer Objects
│   │   ├── models/             # API Core Models
│   │   └── viewmodels/         # UI tailored view objects
│   ├── utils/                  # Broad utility functions
│   ├── App.tsx                 # Root application wrapper binding Providers and Routes
│   ├── index.tsx               # Entry point for React DOM
│   └── routes.ts               # Object mapping of all application URLs
├── tests/                      # Testing directory (Vitest)
├── Dockerfile                  # Multi-stage build definition for containerization
├── docker-compose.yml          # Local container composition definition
├── package.json                # Project dependencies and script definitions
└── vite.config.ts              # Vite bounding configurations (proxy, plugins, aliases)
```

---

## 4. State Management and Data Flow

1.  **Authentication State:** The `AuthContext` tracks the current user's login status via JWT cookies (enforced through `withCredentials: true` in the global Axios setup).
2.  **Domain Lookup State:** The `LookupContext` caches frequently accessed but rarely changed data (e.g., list of a system's Clubs and simple User structures) to avoid continuous network round trips when listing games or assigning teams.
3.  **Data Fetching:** Is predominantly executed on component mount (`useEffect`) through the initialized singletons exported from `src/api/chesshub.ts`. Responses are generally piped through `bff/mapper` functions before being set into local component state.

---

## 5. Deployment and Containerization

The application is heavily containerized for predictable staging and production deployments.

*   **Dockerization:** The project contains a `Dockerfile` that executes a multi-stage build. It first installs dependencies and creates a production-ready static bundle via Vite. The final stage serves those assets using a lightweight HTTP server (likely Nginx, as suggested by `etc/nginx/nginx.conf`). 
*   **Docker Compose:** `docker-compose.yml` mounts the container image across both `linux/amd64` and `linux/arm64` platform target architectures, securely binding the service over port 80.
*   **Environment Configuration:** Vite relies on environment variables (e.g., `VITE_CHESSHUB_CORE_BASEURL`) injected at build time or runtime to dynamically target the appropriate backend service (`http://129.212.164.241:8080/api/chesshub-core/v1` locally).
