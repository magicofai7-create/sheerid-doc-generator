# Project memory

## Product intent & audience

- Specific product intent not yet stated by the user; project is a Vite + React app whose dependencies are already installed.

## Brand personality & voice

- No brand/voice signals yet.

## Visual design & UX direction

- No design or UX direction established yet.

## Decisions, constraints & rationale

- Dependency installs use `npm install --legacy-peer-deps` (per user request), suggesting peer-dependency conflicts exist in the dependency tree.
- Dependency tree has 12 known npm audit security warnings; non-blocking, flagged to user, pending whether to remediate.

## Open questions & assumptions

- What the app is meant to be/do — no feature request given yet.
- Whether the security warnings should be addressed or left as-is.