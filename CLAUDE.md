# CLAUDE.md — <Project Name> project rules

> Every AI session reads this file first. Keep it SHORT — it is loaded into every prompt (tokens!).

## Stack
- backend/: Node 22 · Express 5 · TypeScript (ESM, `.js` import suffix) · Zod · Prisma · PostgreSQL · JWT · Redis/BullMQ (optional)
- frontend/: Next.js App Router · TypeScript · Tailwind 4 · shadcn-style UI in `components/ui` · react-hook-form + Zod

## Rules
1. Backend layers: routes → controllers → services. Services never use `req`/`res`. Only services call Prisma.
2. Validate every body with a Zod schema in `*.schema.ts`. Never trust client input.
3. Throw `AppError` for expected errors; never send stack traces in production.
4. Never commit `.env` or secrets. No secret ever starts with `NEXT_PUBLIC_`.
5. Frontend: Server Components by default; add `"use client"` only for state/effects/events.
6. All API calls go through `frontend/lib/api.ts` — never call `fetch` directly in components.
7. Never change `*.test.ts` or `e2e/` to make a test pass. Fix the code, or ask.
8. Conventional Commits: `feat(scope): ...`, `fix(scope): ...`, one logical change per commit.
9. Work only inside your own module folder; touching another member's folder = ask in the PR.

## Token-saving rules (do not remove)
- Do NOT read `node_modules`, `.next`, `dist`, `package-lock.json`, `prisma/migrations`.
- Ask for a diff, not a full file rewrite. One feature per session, then `/clear`.
- Point to exact files: "edit `backend/src/modules/<resource>/<resource>.service.ts`", not "fix the backend".

## Commands
- backend: `npm run dev` · `npm test` · `npm run db:migrate` · `npm run db:seed`
- frontend: `npm run dev` · `npm test` · `npm run test:e2e` · `npm run build`
