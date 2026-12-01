# <Project Name> 🚀

> جملة واحدة: المشروع بيحل أنهي مشكلة، ولمين.

[![CI](https://github.com/<org>/<repo>/actions/workflows/ci.yml/badge.svg)](https://github.com/<org>/<repo>/actions)
[![Netlify Status](https://api.netlify.com/api/v1/badges/<site-id>/deploy-status)](https://app.netlify.com/sites/<site>/deploys)

| | Link |
|---|---|
| 🌐 Frontend (Netlify) | https://<site>.netlify.app |
| ⚙️ API (Render, or Netlify Functions) | https://<api>.onrender.com/api/health |
| 🎞️ Slides | <link> |
| 📮 Postman | `backend/postman/<project>.postman_collection.json` |

---

## ✨ Features
- 🔐 Auth: register / login, JWT access token + rotating refresh token (httpOnly cookie)
- 👥 Roles: `USER` · `ADMIN` (+ ownership checks)
- 📋 Full CRUD for `<Resource>` with filtering, search and pagination
- ⚡ Redis cache + BullMQ background jobs (optional)
- 📱 Responsive, accessible UI (Lighthouse 90+)

## 🧱 Tech Stack
| Layer | Tools |
|---|---|
| Frontend | Next.js (App Router) · TypeScript · Tailwind CSS 4 · shadcn/ui · react-hook-form + Zod |
| Backend | Node 22 · Express 5 · TypeScript (ESM) · Zod · Prisma ORM |
| Database | PostgreSQL (Neon) · Redis (Upstash, optional) · BullMQ |
| Security | bcrypt · JWT · Helmet · CORS · express-rate-limit |
| Testing | Vitest · Supertest · Testing Library · Playwright · Postman · Lighthouse |
| DevOps | Git/GitHub · GitHub Actions · Docker · Netlify · Render |
| AI workflow | Claude Code · CLAUDE.md · Spec Kit |

## 🏗️ Architecture
```
Browser ──► Netlify (Next.js frontend)
               │  NEXT_PUBLIC_API_URL
               ▼
          API: Express (Render  ─or─  Netlify Functions)
               │                 │
        Neon PostgreSQL     Upstash Redis ──► BullMQ worker
```
Backend layers: **routes → middlewares (auth, Zod validate) → controllers → services → Prisma**.

## 📁 Project Structure
```
backend/   prisma/ · src/{config,lib,middlewares,modules,utils} · tests/ · postman/
frontend/  app/ · components/ui/ · lib/ · tests/ · e2e/
specs/     Spec Kit specifications
.github/   workflows/ci.yml · pull_request_template.md
```

## 🚀 Getting Started
**Prerequisites:** Node 22, Git, a free Neon account. Docker is optional (skip it on 8 GB RAM laptops).

```bash
git clone https://github.com/<org>/<repo>.git && cd <repo>

# Backend
cd backend
cp .env.example .env          # put your Neon DATABASE_URL + JWT secrets
npm install
npm run db:migrate && npm run db:seed
npm run dev                   # http://localhost:4000/api/health

# Frontend (new terminal)
cd ../frontend
cp .env.example .env.local    # NEXT_PUBLIC_API_URL=http://localhost:4000
npm install
npm run dev                   # http://localhost:3000
```

## 🔑 Environment Variables
| Name | Where | Example |
|---|---|---|
| `DATABASE_URL` | backend | `postgresql://...neon.tech/db?sslmode=require` |
| `JWT_ACCESS_SECRET` / `JWT_REFRESH_SECRET` | backend | 64 random hex chars |
| `CORS_ORIGINS` | backend | `https://<site>.netlify.app` |
| `REDIS_URL` | backend (optional) | `rediss://...upstash.io:6379` |
| `NEXT_PUBLIC_API_URL` | frontend | `https://<api>.onrender.com` |

> ⚠️ Never commit `.env`. No secret may start with `NEXT_PUBLIC_`.

## 📡 API Reference
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/api/health` | – | Health check |
| POST | `/api/auth/register` | – | Create account |
| POST | `/api/auth/login` | – | Login (rate-limited) |
| POST | `/api/auth/refresh` | cookie | Rotate tokens |
| POST | `/api/auth/logout` | cookie | Revoke refresh token |
| GET | `/api/auth/me` | Bearer | Current user |
| GET | `/api/<resources>?page&limit&search` | Bearer | List (own / all for admin) |
| POST | `/api/<resources>` | Bearer | Create |
| GET | `/api/<resources>/:id` | Bearer | Details |
| PATCH | `/api/<resources>/:id` | Bearer | Update |
| DELETE | `/api/<resources>/:id` | Bearer (owner/admin) | Delete |

## 🧪 Testing
```bash
cd backend  && npm test            # Vitest + Supertest
cd frontend && npm test            # Vitest + Testing Library
cd frontend && npm run test:e2e    # Playwright
```

## ☁️ Deployment
| Part | Platform | Settings |
|---|---|---|
| Frontend | **Netlify** | Base dir `frontend` · build `npm run build` · plugin `@netlify/plugin-nextjs` |
| API | **Render** (recommended) | Root `backend` · build `npm ci && npm run build && npx prisma migrate deploy` · start `npm start` |
| API (alt.) | **Netlify Functions** | Express wrapped with `serverless-http` in `netlify/functions/api.ts` (no BullMQ worker) |
| DB | **Neon** | Copy connection string → `DATABASE_URL` |
| Cache | **Upstash** | Copy `rediss://` URL → `REDIS_URL` |

Push to `main` → GitHub Actions (CI) → Netlify + Render auto-deploy.

## 🌿 Git Workflow
`main` (deployed) ← `develop` ← `<name>/<area>` feature branches · Conventional Commits · PR + green CI + 1 review.

## 👥 Team
| Member | Role | Branch |
|---|---|---|
| Abdullah Ramzy | Team Lead · DevOps | `abdullah/devops-setup` |
| Mohamed Al-Hafidi | Backend: Data & Core API | `mohamed/backend-core` |
| Basel | Backend: Security & Performance | `basel/backend-auth-security` |
| Ayman | Frontend: UI & Design System | `ayman/frontend-ui` |
| Younes | Frontend: Integration & QA | `younes/frontend-integration` |

## 🤖 AI Usage
We used Claude Code with a shared `CLAUDE.md` and Spec Kit specs. **AI generates; we review, test and take responsibility.** Every PR states which parts were AI-generated.
