# TutorSpace

## Overview

A full-stack online tutor platform built as a pnpm monorepo. Tutors can manage students, schedule sessions, assign homework, track progress, and share downloadable materials. Students have a dedicated login area to see their own assignments, schedule, materials, and progress.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite + TailwindCSS + shadcn/ui + wouter routing + TanStack Query
- **API framework**: Express 5 (cookie-based session auth)
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec → generates React hooks in `@workspace/api-client-react`)
- **Build**: esbuild (for API server)

## Artifacts

- `artifacts/tutor-platform` — React+Vite frontend (port assigned via `PORT` env, base path `/`)
- `artifacts/api-server` — Express API server (port 8080); Vite proxies `/api` → `localhost:8080`

## Demo Accounts (password: 123456)

- **Tutor**: tutor@example.com
- **Students**: emma@example.com, lucas@example.com, sofia@example.com

## Architecture

- Auth: cookie-based sessions with in-memory Map. SHA-256 password hashing.
- Routes: `/api/auth`, `/api/students`, `/api/sessions`, `/api/homework`, `/api/materials`, `/api/progress`, `/api/dashboard`
- Frontend routing (wouter): Tutor routes at `/dashboard`, `/students`, `/schedule`, `/homework`, `/materials`, `/progress`; Student routes at `/student/dashboard`, `/student/homework`, `/student/schedule`, `/student/materials`, `/student/progress`

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run typecheck:libs` — build lib type declarations
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)

## API Client Pattern

- List hooks (with params): `useListHomework(params?, options?)` — pass params as first arg, `{ query: {...} }` as second
- List hooks (no params): `useListStudents(options?)` — only one options arg
- Mutations: `mutateAsync({ data: Body })` — always wrap body in `{ data: ... }`
