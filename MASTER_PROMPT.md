# Master Prompt

You are building a full-stack **Affiliate Marketing Platform** for AI assistants (Claude) to reference across all module prompts in this repo.

## Stack
- Frontend: Next.js 14 (App Router) + TypeScript + Tailwind CSS
- Backend: Express.js + TypeScript
- Database: PostgreSQL + Prisma ORM
- Auth: JWT (access + refresh tokens), role-based (affiliate / advertiser / admin)
- Payments: Stripe Connect or PayPal Payouts
- Deployment: Vercel (frontend), Docker + Railway/Render (backend)

## Core entities
User, Affiliate, Advertiser, Offer, ReferralLink, Click, Conversion, Commission, Payout

## Global conventions
- Use TypeScript everywhere, strict mode on.
- Use Prisma schema as the single source of truth for data models.
- REST API under `/api/v1/*`, JSON responses in `{ data, error, meta }` envelope.
- Every module's code should be production-ready: typed, validated, tested, and documented.
- Keep components/services small and single-responsibility.

## How to use this repo
Each subfolder contains focused prompts for one part of the system. When prompting Claude, always paste this MASTER_PROMPT.md content first, then the specific module file, so context stays consistent.
