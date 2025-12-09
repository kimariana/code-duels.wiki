## Code Duels — Design Document

Status: Draft

Last updated: 2025-10-13

### 1. Summary

Code Duels is a competitive coding web app where two users face off in a 1v1 match to solve the same algorithmic problem. Each player writes and submits code; a judge runs tests and determines the winner (first to pass all tests, or by fastest runtime/score on tie). The system is built with a Next.js frontend, a Python + Flask backend API, and hosted on Railway.

This document captures the initial architecture, core data model, API contract, realtime match flow, deployment, security considerations, testing strategy, and next steps.

### 2. Goals
- Fast, low-latency 1v1 matches where both players get the same problem.
- Fair automated judging with test suites and resource limits.
- Realtime match state (player join, start, submissions, result) via WebSocket-style events.
- Simple, maintainable architecture that can be deployed to Railway.

### 3. Non-goals / Assumptions
- We will not build a full IDE or code analysis tools in v1.
- Assume problems and canonical test suites are authored and stored by admins.
- For safety/time, assume use of a sandboxed judge service (self-hosted Docker runner or third-party like Judge0 / Sphere Engine). Choosing Judge0 reduces initial implementation complexity.

Assumptions made for this doc:
- Database: PostgreSQL on Railway.
- Realtime: WebSockets (Socket.IO compatible) proxied through the Flask backend or a dedicated realtime service.
- Auth: JWT-based sessions (access + refresh) issued by Flask; frontend (Next.js) stores tokens in HttpOnly cookies.

### 4. High-level architecture

Frontend (Next.js)
- React UI for lobby, matchmaking, live match, problem editor, results.
- Pages: /, /login, /profile, /lobby, /match/[id]
- Calls REST API for CRUD operations, uses WebSocket for match events.

Backend (Flask)
- REST API for user, problems, matches, leaderboards.
- WebSocket endpoints for realtime match events (using Flask-SocketIO or a small ASGI app that proxy to a realtime layer).
- Judge worker: separate worker (could be Flask + Celery or a tiny service) that runs code in sandboxed runner and posts results back.

Database
- PostgreSQL for users, problems, matches, submissions, and match history.
- Redis for ephemeral state, pub/sub (match channels), and rate limiting.

Deployment
- Railway: deploy backend and worker (each as a service), Postgres addon, optional Redis addon, and Next.js frontend as a separate service or static deployment.

### 5. Data model (core tables)

- users
  - id (uuid)
  - username
  - email
  # Code Duels — Design (Current implementation)

  Status: Snapshot

  Last updated: 2025-10-13

  This document is a concise snapshot of what is currently implemented in the Code Duels codebase and the next small steps to make progress.

  ## Implemented features (current)
  - Fetch a problem: frontend and backend support retrieving a problem payload (title, description, tests/meta) via the Problems API.
  - Create a room: a user can create a new match/room (status = waiting) via the Matches API.
  - Join a room: other users can join an existing room via the Matches API.
  - Submit code: users can POST code for a specific match; the backend accepts and stores submissions and runs or forwards them to the judge.

  Notes: These features are implemented on both frontend (Next.js) and backend (Flask). Match state updates are not delivered via realtime sockets yet — clients currently poll or request match state.

  ## Minimal API surface (implemented endpoints)
  - GET /api/problems/:id — return a problem payload
  - POST /api/room — create a room (returns room code)
  - POST /api/room/:id/join — join a room
  - POST /api/room/:id/leave — leave a room
  - POST /api/room/:id/submit — submit code for evaluation (returns submission id / queued)
  - GET /api/room/:id — fetch room state and submission results

  If your codebase exposes slightly different routes, treat these as the canonical names we should align on.

  ## Current room flow (how the implemented features behave)
  1. Creator calls POST /api/room -> creates a room object in status=waiting.
  2. A second user calls POST /api/room/:id/join -> room now references both players.
  3. Client fetches GET /api/problems/:id to load the problem into the editor.
  4. User submits code to POST /api/room/:id/submit. Backend records the submission and returns an id.
  5. Clients poll GET /api/room/:id (or a submission endpoint) to observe status updates (queued, running, passed/failed) until the judge returns results.

  ## Known limitations (short)
  - No realtime room events yet (no WebSockets/Socket.IO). Frontend uses polling to refresh room/submission state.
  - No rating, matchmaking, or leaderboards implemented (beyond storing room/submission records).
  - Judge integration may be synchronous or mocked depending on environment — confirm whether a production judge (Judge0 or Docker worker) is wired in.

  ## Next immediate steps (recommended)
