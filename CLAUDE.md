# The Infiltrator

A browser word game about bluffing, with online rooms and pass-and-play. React client, Express and `ws` server, TypeScript.

## Commands

Run from the root unless noted. These worked when this file was written, except where it says "not run" or "fails".

| What | Command | Notes |
|---|---|---|
| Install | `bun install --no-save` | See the lock file rule below |
| Run | `bun run dev` | `http://localhost:3000`, or set `PORT` |
| Type check | `bun run lint` |  |
| Build | `bun run build` | Bundles client and server into `dist` |
| Run the build | `bun run start` | Build first |

## Where things are

| Path | What it is |
|---|---|
| `server.ts` | The whole server: rooms, rounds and messages |
| `src/App.tsx` | Main client state, about 3,000 lines. Search it instead of reading it all |
| `src/components/` | Screens and dialogs |
| `src/data/` | Word categories and potions |
| `src/utils/` | Bots, socket client, invites and sound |

## Rules

- Online play and pass-and-play are separate paths. Check both after a rule change.
- `bun install --frozen-lockfile`, which the README gives, fails: `bun.lock` is older than `package.json` (`esbuild`). Use `--no-save` until the lock file is updated in a change of its own.
- There are no automated tests. After a change, run it and try the part you changed.
- `.env.example` lists `GEMINI_API_KEY`, but no code reads it. The game runs without any keys.
- The version is in `package.json`, and the README links to that release. Change both together, and only for a release.
