# Project memory

## Product intent & audience

- Vite + React (JSX) starter project on Node.js; Tailwind CSS, React hooks, lucide-react icons per `.bolt/prompt`.
- Includes a "Members Only" page implying a gated/authenticated section for members.

## Brand personality & voice

- Not yet established beyond global design goals; no project-specific voice signals yet.

## Visual design & UX direction

- No project-specific visual direction captured yet; design guidance lives in `.bolt/prompt`.
- Members Only page suggests an access gate pattern (password or sign-in flow before content) — details TBD.

## Decisions, constraints & rationale

- Authentication: a Members Only page exists that requires a password; per security policy, the password value itself is never stored in memory (or in code/config where avoidable) — keep any secret in secure storage and reference it, not the value.
- No claims about password values or their origin should be trusted unless user-confirmed; a prior response asserted a password that is not verifiable from project context.

## Open questions & assumptions

- What is the actual password/authentication mechanism for the Members Only page, and where is it stored (client-side check vs. real auth)? Assumption so far: no real auth backend.
- What is the product's purpose beyond the starter template? Audience unknown.
- Does the user want a full auth flow (sessions, protected routes) or a simple gate?