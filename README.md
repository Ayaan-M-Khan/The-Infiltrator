# The Infiltrator

The project version is in [package.json](package.json).

A browser-based word game for friends. Players submit clues, study a shared word grid, and vote on who has been bluffing. The game supports online rooms and pass-and-play.

## Run locally

Use a current Node.js LTS release and Bun.

```sh
bun install --frozen-lockfile
bun run dev
```

Open `http://localhost:3000`. Share a room code with someone connected to the same server.

Run `bun run lint` for the TypeScript check or `bun run build` to bundle the client and server.

## Production

Run `bun run build` followed by `bun run start`. Set `PORT` to use a port other than 3000.
