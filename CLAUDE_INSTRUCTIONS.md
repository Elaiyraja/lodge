# Instructions for Claude / AI Assistant

When generating code from any prompt file in this repo:

1. Always assume the stack defined in `MASTER_PROMPT.md` unless told otherwise.
2. Generate complete, runnable code — no placeholders like "// TODO: implement" for core logic.
3. Include TypeScript types/interfaces for all data structures.
4. Include basic error handling and input validation.
5. Prefer small, composable files over large monolithic files.
6. When a prompt depends on earlier modules (e.g., Backend depends on Database), reuse the same field/model names for consistency.
7. Add brief comments explaining non-obvious logic only — avoid noisy comments.
8. When unsure of a business rule (e.g., commission percentage), make a clearly-labeled reasonable assumption rather than stalling.
