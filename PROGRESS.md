# Task Board: Progress

A multi-user task board (workspaces, boards, columns, cards, comments, activity log, notifications). A learning and portfolio project.

## Stack
- Frontend: React, TypeScript, Vite, TanStack Query, React Router, React Hook Form + Zod, Tailwind, dnd-kit
- Backend: Node, TypeScript, Express, Zod, Pino
- Database: PostgreSQL with Drizzle; Redis and BullMQ later
- Auth: 15-minute JWT access tokens plus rotating refresh sessions in Postgres; signed JWTs for invite and reset links
- Tooling: Docker, GitHub Actions, Vitest, Supertest, Playwright, Sentry
- Repo: monorepo with `apps/web`, `apps/api`, `packages/shared`

## Decisions
- ADRs: Express (001), Drizzle (002), auth (003), fractional card ordering (004)
- UUID primary keys
- Soft delete on cards and comments; hard delete elsewhere
- Labels are per workspace; the activity log is per workspace with an optional board reference
- Notifications point at the activity that caused them
- The `version` column on cards is deferred to Phase 4

## Docs
- [Project Plan](https://claude.ai/artifact/8ab8a14ZG9trpt8QvwACYr)
- [Design Doc](https://claude.ai/artifact/7dm6mcyRhBy7JGAGvuDW9U)
- [ER Diagram](https://claude.ai/artifact/GRioV3YiZTaNkYjM2jQB16)
- [Reading the ER Diagram](https://claude.ai/artifact/BAiuEnugbsgutJ6PGC9q5c)
- [Database Schema](https://claude.ai/artifact/3cj31XoFzErhVsH59G4PpZ)
- [ADRs](https://claude.ai/artifact/H97kNZVzUX3hKLh9tQfJjp)
- [Version 2 Plan](https://claude.ai/artifact/FEPmay6w2dWDRq4JModi7b)

## Status
- [x] Environment: WSL2, Ubuntu, Git, Node, Cursor, GitHub SSH
- [x] Design doc, ER diagram, schema, ADRs
- [ ] Docker Desktop
- [ ] Repo structure and this file (in progress)
- [ ] Week 0a: Git beyond commits, TypeScript, React hooks
- [ ] Week 0b: HTTP, SQL in psql, throwaway Express + Postgres API
- [ ] Phase 2: Backend and database

## Next
Finish repo setup, then Week 0.