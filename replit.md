# Workspace

## Overview

Tutoring non-profit website built as a pnpm workspace monorepo. Frontend (React + Vite) at `/`, shared API server at `/api`, PostgreSQL via Drizzle.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite, Tailwind, shadcn/ui, wouter, react-hook-form, framer-motion, react-helmet-async
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)

## Artifacts

- `artifacts/web` (`/`) — public website for the tutoring non-profit
- `artifacts/api-server` (`/api`) — shared Express API
- `artifacts/mockup-sandbox` — design canvas

## Domain model

- `programs` — four core programs: english, mathematics, science, public-speaking
- `team_members` — executives, tutors, volunteers (filterable by category)
- `achievements` — milestone timeline
- `impact_stats` — singleton row with public counters
- `tutor_applications`, `student_applications` — application form submissions
- `partnership_inquiries`, `contact_messages`, `donation_intents` — other form submissions

## Email

Form submissions are sent via **EmailJS** (`@emailjs/browser`) directly from the browser to `globalbridge.learning.ca@gmail.com`. No backend route is used for these forms. EmailJS credentials (Service ID, Template ID, Public Key) are hardcoded in each form file — Public Keys are safe for client-side use per EmailJS design.

| Form | Page file | Template ID |
|---|---|---|
| Find a Free Tutor (student) | `artifacts/web/src/pages/apply-student.tsx` | `template_dx6xzkq` |
| Become a Tutor (volunteer) | `artifacts/web/src/pages/apply-tutor.tsx` | `template_6w99epr` |

## Design system

Trustworthy nonprofit palette — light backgrounds only, gold used sparingly as an accent (borders, decorative lines, NOT solid fills).

| Token | Hex | Use |
|---|---|---|
| `--background` | `#ffffff` | Main content |
| `section-soft` / `section-cream` / `section-deep` | `#f5f8fc` | Alternating section bg (all three classes are light ice blue — no dark backgrounds) |
| `--primary` (navy) | `#1a3a5c` | Navbar, primary buttons |
| `--heading` | `#0d2640` | All `h1`–`h6` (set in base layer) |
| `--foreground` (body) | `#2d3e50` | Body text |
| `--muted-foreground` | `#4a6480` | Secondary/muted text |
| `--accent` (gold) | `#D4A94A` | Borders, card top stripes, decorative lines only |
| `--muted` | `#e8f0f8` | Tag/badge backgrounds, hover states |
| `--secondary` | `#2563eb` | Interactive links |

Custom utilities in `artifacts/web/src/index.css`:
- `.btn-gold` / `.btn-gold-outline` (Button `variant="gold"`) — navy fill with thin gold border
- `.card-premium` — plain white card surface
- `.text-gold-gradient` — currently maps to deep navy heading (kept for backward compat)
- `.gold-divider` — thin horizontal gold accent line

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/scripts run seed` — seed programs, team, achievements, and impact stats
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
