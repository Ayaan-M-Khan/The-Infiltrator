# The Infiltrator

A browser-based word game for friends. Players submit clues, study a shared word grid, and vote on who has been bluffing. The game supports online rooms and pass-and-play.

[Source release v0.1.1](https://github.com/Ayaan-M-Khan/The-Infiltrator/releases/tag/v0.1.1) · [Package metadata](package.json)

## Run locally

Use a current Node.js LTS release and Bun.

```sh
bun install --frozen-lockfile
bun run dev
```

Open `http://localhost:3000`. Share a room code with someone connected to the same server.

Run `bun run lint` for the TypeScript check or `bun run build` to bundle the client and server.

## Production

```sh
bun run build
bun run start
```

Set `PORT` to use a port other than 3000.
