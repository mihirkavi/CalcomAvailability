# Agent guide: calcom-availability

TypeScript library and MCP server: reads busy times through Cal.com and publishes an agent's plans as a calendar feed. See [`README.md`](README.md).

## Commands

- Install: `npm ci`
- Check: `npm run typecheck` and `npm test`
- MCP server (stdio): `npm run mcp`

## Rules

- Public repository: never commit secrets, tokens or personal data.
- Never add calendar write access.

## Folders

- `src/`: Library, ICS feed and MCP server. This folder ships in the npm package.
- `test/`: Node tests.

Each has its own `AGENTS.md`, as do their subfolders.
