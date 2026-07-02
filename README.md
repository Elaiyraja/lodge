# Affiliate Platform — AI Prompt Library

This repository contains a structured set of prompt/spec files used to build an **Affiliate Marketing Platform** with Next.js, Express, Prisma, and PostgreSQL, using Claude (or another AI coding assistant) module by module.

## How to use
1. Open this folder in VS Code.
2. Read `MASTER_PROMPT.md` and `CLAUDE_INSTRUCTIONS.md` first — they set the global context and rules for every other file.
3. Feed each `.md` file (in order: UI/UX → Frontend → Backend → Database → API → Security → Testing → Deployment → AI Features → Docs) to Claude/your AI assistant as a prompt to generate the corresponding code.
4. Commit generated code alongside these prompts, or in a separate `src/` folder, so the prompts stay as living documentation.

## Folder structure
```
affiliate-prompts/
├── README.md
├── MASTER_PROMPT.md
├── 01_UI_UX/
├── 02_FRONTEND/
├── 03_BACKEND/
├── 04_DATABASE/
├── 05_API/
├── 06_SECURITY/
├── 07_TESTING/
├── 08_DEPLOYMENT/
├── 09_AI_FEATURES/
├── 10_DOCS/
└── CLAUDE_INSTRUCTIONS.md
```

## Recommended build order
1. `10_DOCS/PRD.md`, `SRS.md`, `Architecture.md`
2. `04_DATABASE/Prisma.md`, `ERD.md`
3. `03_BACKEND/*`
4. `05_API/*`
5. `02_FRONTEND/*`
6. `01_UI_UX/*`
7. `06_SECURITY`, `07_TESTING`, `08_DEPLOYMENT`
8. `09_AI_FEATURES`
