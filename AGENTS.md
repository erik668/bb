# Codebase Guidelines

Lints, tests and CI enforce most conventions; their failure messages say what to do. This file holds only what they cannot check.

## Code And Contracts

- When renaming a domain concept, search project-wide for stale names in variables, files, query keys, constants, tests, and docs; TypeScript only catches type references.
- Parse and validate data at system boundaries, then pass typed values internally. Restrict `unknown` and `as X` casts to genuinely unknowable boundaries and narrow immediately.
- Keep one-off types local; share types only for real cross-package contracts.
- Optional or nullable fields must represent meaningful absence. Fill defaults once at the server boundary and pass explicit values through internal routes, commands, and persisted events.
- Delete accepted-but-ignored route or command fields, or implement them end to end.

## Server And Daemon

- The server owns product policy: defaults, instructions, manager behavior, tool lists, and thread behavior. The host daemon owns host-local primitives, provider translation, runtime/session management, and workspace execution. Return raw host-local data from the daemon and assemble product behavior on the server.

## CLI And Plugin API

- Every end-user feature must also be usable through the SDK and `bb` CLI; ship them with the UI and document them in the in-CLI guide (`packages/templates/src/templates/bb-guide-*.md`) or the owning plugin's skill.
- A plugin API that performs a core action must be the path core uses for that action: extract core's implementation and route core's controls, shortcuts, and the API through it. If core cannot use the API, it is not ready to ship.

## Data Access

- Use targeted `WHERE`/`JOIN` queries instead of loading all rows and filtering in JavaScript. Add indexes only when a query needs them.

## Build And Test

- Run builds, typechecks, and tests through Turbo so dependencies build first: `pnpm exec turbo run <task> --filter=<package name>` (add `-- <paths>` for specific test files). Lint with `pnpm exec oxlint <paths>`, format with `pnpm exec oxfmt <paths>`, and run `node scripts/check-repo-rules.mjs`.
- Test plausible failure modes; skip trivial getters/setters and framework wiring.

## Local Packaged App Replacement

- Never create a launchd job, watcher, detached helper, or retry loop to install or relaunch a local BB build.
- The supported macOS replacement command is `pnpm --filter @bb/desktop run install:packaged:macos -- ...`. Run it once in the foreground only after the user has explicitly approved replacing the installed app.
- The installer does not stop or start BB. The user must quit before installation and launch after inspecting the result. If installation fails, inspect its recovery artifacts; do not retry automatically.

## Issues, Pull Requests, And Operations

- End every agent-created issue and PR body with `> AGENT GENERATED`; use `.github/PULL_REQUEST_TEMPLATE.md` for PRs.
- Never tail the production bb connect gate (`bb-connect`) with `wrangler tail` or live logs: attaching resets its Durable Objects and drops every tunnel. Query stored Workers Logs or the GraphQL Analytics API, or reproduce against `bb-connect-staging`.
