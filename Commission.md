# Commission Engine

## Objective
Build the commission calculation engine supporting tiered rates, product-specific rules, and conversion tracking.

## Requirements
- Commission rule model (flat/percentage/tiered)
- Conversion event handler that calculates and records commission
- Commission approval/reversal logic (refunds)

## Tech Stack
Next.js 14 (App Router), TypeScript, Tailwind CSS, Prisma, PostgreSQL, Express.js (if separate backend), Node.js

## Deliverables
- commission.service.ts
- commission.controller.ts

## Notes
Follow the conventions defined in MASTER_PROMPT.md and CLAUDE_INSTRUCTIONS.md. Keep code production-ready, typed, and modular.
