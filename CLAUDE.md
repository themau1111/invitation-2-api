# Invitation 2 API — Claude Code

@AGENTS.md

`AGENTS.md` is the shared guide for every coding agent. This file only adds what
is specific to Claude Code; do not duplicate content between them.

## Commands

- `npm ci`: install (Node 20 to 24).
- `npm test`: unit tests. They need no environment variables.
- `npm run check`: syntax check. It lists each route file by name in
  `package.json`, so add new routes there.

## Working notes

- Plain JavaScript Vercel functions: routes in `api/v1/`, shared code in `lib/`.
- The frontend and the Supabase migrations live in the sibling `invitation-2`
  repository. If it is not available in the session, ask before assuming its
  schema or contract.
- The skills named in `.agents/skills/README.md` are Codex skills. In Claude
  Code, use `/security-review` before merging a change to authorization,
  validation, or secrets, and check current Supabase documentation before
  database work.
- Having a Supabase or Vercel connector available is not authorization to use it:
  rule 3 of `AGENTS.md` still applies. Never read or print `.env` files.
