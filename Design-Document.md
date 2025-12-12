## Code Duels — Design Document

### 1. Summary

Code Duels is a competitive coding web app where two users face off in a 1v1 match to solve the same algorithmic problem. Each player writes and submits code; a judge runs tests and determines the winner (first to pass solutions for three questions out of five). The system is built with a Next.js frontend, a Python + Flask backend API, and hosted on Railway.

This document captures the architecture and core data model.

### 2. Goals
- Fast, low-latency 1v1 matches where both players get the same problem.
- Fair automated judging with test suites and resource limits.
- Real-time match state (player join, start, submissions, result) via WebSocket-style events.
- Simple, maintainable architecture that can be deployed to Railway.

### 3. High-level architecture

Frontend (Next.js)
- React UI for lobby, matchmaking, live match, problem editor, results.
- Pages: /, /login, /profile, /lobby, /match/[id]
- Calls REST API for CRUD operations, uses WebSocket for match events.

Backend (Flask)
- REST API for user, problems, matches, powerups.
- WebSocket endpoints for real-time match events.
- Judge worker: separate worker that runs code in sandboxed runner and posts results back.

Database
- PostgreSQL for profiles, problems, and game states.
- Redis for ephemeral state, pub/sub (match channels), and rate limiting.

Deployment
- Railway: deploy backend and worker (each as a service), Postgres addon, optional Redis addon, and Next.js frontend as a separate service or static deployment.

### 4. Data model (core tables)
- problems
  - id (integer)
  - title (text)
  - difficulty (text)
  - likes (integer)
  - dislikes (integer)
  - json_data (jsonb)
  - created_at (timestamp with time zone)
  - boilerplate (text)
  - test_cases (jsonb)
  - hint (text)

- profiles
  - id (uuid)
  - username (text)
  - display_name (text)
  - avatar_url (text)
  - wins (integer)
  - losses (integer)
  - elo (integer)
  - created_at (timestamp with time zone)
  - updated_at (timestamp with time zone)

  ## Implemented features
  - Fetch a problem: frontend and backend support retrieving a problem payload (questionId, title, content) via the Problems API.
  - Create a room: a user can create a new match/room (status = waiting) via the Matches API.
  - Join a room: other users can join an existing room via the Matches API.
  - Submit code: users can POST code for a specific match; the backend accepts and stores submissions and runs or forwards them to the judge.

  ## Minimal API surface (implemented endpoints)
  - GET /api/problems - return the list of all problems as a JSON
  - GET /api/problems/:id — return a specific problem by ID as a JSON
  - POST /api/room — create a room (returns room code)
  - POST /api/room/:id/join — join a room
  - POST /api/room/:id/leave — leave a room
  - POST /api/room/:id/submit — submit code for evaluation (returns submission id / queued)
  - GET /api/room/:id — fetch room state and submission results

  ## Current room flow (how the implemented features behave)
  1. Creator calls POST /api/room -> creates a room object in status=waiting.
  2. A second user calls POST /api/room/:id/join -> room now references both players.
  3. Client fetches GET /api/problems/:id to load the problem into the editor.
  4. User submits code to POST /api/room/:id/submit. Backend records the submission and returns an id.
  5. Clients poll GET /api/room/:id (or a submission endpoint) to observe status updates (queued, running, passed/failed) until the judge returns results.