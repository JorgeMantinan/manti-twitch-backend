# manti-twitch-backend

> 🇬🇧 English · 🇪🇸 [Español](README.md)

[![Node.js >=20](https://img.shields.io/badge/Node.js-%3E%3D20-339933)](https://nodejs.org)
[![Vitest](https://img.shields.io/badge/Vitest-4-729517)](https://vitest.dev)
[![Render](https://img.shields.io/badge/Render-desplegado-46E3B7)](https://manti-twitch-backend.onrender.com)

Backend of the Twitch bot "manti-twitch": HTTP + real-time (Socket.IO) API that
serves the web/mobile frontend (Expo) and connects to Twitch chat via IRC
(tmi.js). Manages Twitch OAuth authentication with JWT, raffles with chat
participants and the live games (prize roulette, battleship, bingo and
hangman), plus channel data utilities (subscribers, chatters, followers,
avatars) and a small public karaoke service for OBS.

## Features

- **Twitch OAuth authentication** with 30-day HS256 JWT: `GET /auth/twitch`
  redirects to Twitch, the callback signs the JWT and delivers it through a
  **one-time code** (`POST /auth/exchange`, 60 s TTL), never in the query
  string. `POST /auth/refresh` renews the token with a sliding expiry. The
  OAuth `state` travels in an HttpOnly `SameSite=Lax` cookie.
- **Chat raffle (`/api/raffle`)**: the streamer starts a raffle with a
  keyword; tmi.js listens to the channel, tracks participants and emits events
  over the socket. Supports subscription and gift multipliers, a subs cache
  (with token refresh) and winner announcement in the chat
  (`roulette:announce`).
- **Real-time games via Socket.IO** (`src/sockets/gameHandler.js`):
  roulette (`bingo:start`/`bingo:draw`), battleship (`ships:action`), bingo
  with line/bingo scoreboard and hangman (`ahorcado:start`/`ahorcado:draw`)
  with channel-specific phrases, per-player misses, subs-only mode and phrase
  guessing from the chat with `!ahorcado <frase>`.
- **Twitch API** (`/api/twitch`): current and historical subscribers, chatters,
  followers by date range, avatars, and the user's own followings/followers
  with `unfollow` (with cache and rate limit).
- **Public karaoke for OBS**: the local karaoke server publishes its
  Cloudflare tunnel URL (`POST /api/public/karaoke` with a secret) and the
  streamer always uses `GET /karaoke/overlay`, which redirects to the current
  tunnel.
- **Security**: helmet, CORS restricted to the Vercel frontend, `trust proxy`,
  a rate limit of 30 requests/minute on `/auth`, JWT verification (HS256 only)
  on routes and on the socket handshake; write rooms require an authenticated
  user and channel names are validated with a regex.
- **In-memory state**: raffles, game rooms and the karaoke URL live in memory
  (no database); they are lost when the process restarts.

## Stack

- Node.js (CommonJS) + Express 5
- Socket.IO 4 (real-time with the frontend)
- tmi.js (Twitch chat over IRC)
- jsonwebtoken (JWT HS256), helmet, express-rate-limit, cors, axios, dotenv
- Vitest + supertest (tests)

## Structure

```
manti-twitch-backend/
├── src/
│   ├── server.js              startup: HTTP + Socket.IO + tmi + game sockets
│   ├── app.js                 createApp(io): Express, helmet, CORS, rate limit, routes
│   ├── config/index.js        environment variables and URLs
│   ├── middleware/verifyToken.js  JWT middleware for routes
│   ├── routes/
│   │   ├── auth.js            Twitch OAuth, JWT exchange and refresh
│   │   ├── raffle.js          start / stop / pick-winner of the raffle
│   │   ├── twitch.js          subs, chatters, followers, avatars
│   │   ├── ahorcado.js        hangman phrases and channel
│   │   └── publicKaraoke.js   public karaoke URL for OBS
│   ├── controllers/           logic for each route
│   ├── services/
│   │   ├── tmiClient.js       chat connection, participants and `!ahorcado`
│   │   ├── raffleManager.js   raffle state (in-memory singleton)
│   │   ├── shipsManager.js    battleship game rooms and state (in memory)
│   │   └── twitchAPI.js       Twitch API client + pagination
│   ├── sockets/gameHandler.js Socket.IO events for the games and socket auth
│   └── utils/                 battleship, bingo and hangman engines (phrases, letters)
├── tests/
│   ├── unit/                  raffleManager, bingoEngine, ahorcadoEngine, shipsEngine
│   └── integration/routes/    raffle, ahorcado, auth and twitch with supertest
├── vitest.config.js
└── package.json
```

## Requirements

- Node.js with npm.
- A registered Twitch application (Client ID, Client Secret and a bot access
  token, for example with `chat:read` / `channel:moderation` depending on usage).
- A public base URL for the OAuth callback (in production, Render).

## Getting started

```bat
npm install
```

Required variables in a `.env` file (see next section). The process **does not
start without `JWT_SECRET`** (it exits with a fatal error).

```bat
:: Development (nodemon)
npm run dev

:: Production
npm start
```

The server listens on the `PORT` port (3000 by default). The root responds
with a simple OK; the real API starts at `/auth` and `/api/*`.

### HTTP endpoints

| Method and route | Auth | Description |
|---|---|---|
| `GET /auth/twitch` | — | Redirects to Twitch OAuth (chatters, subs and followers scopes). |
| `GET /auth/twitch/callback` | — | Exchanges the code, signs the JWT and redirects to the frontend with a one-time code. |
| `POST /auth/exchange` | — | Redeems that code for the JWT. |
| `POST /auth/refresh` | body with token | Renews the JWT (sliding refresh). |
| `POST /api/raffle/start` | JWT | Starts the raffle (keyword, game, channel, multipliers). |
| `POST /api/raffle/stop` | JWT | Stops the raffle. |
| `POST /api/raffle/pick-winner` | JWT | Picks a winner with the points system. |
| `POST /api/twitch/subs` | JWT | Current subscribers of the channel. |
| `GET /api/twitch/subs-history` | JWT | Historical subs by dates and type. |
| `GET /api/twitch/chatters` | JWT | List of chatters of the channel. |
| `POST /api/twitch/followers-between-dates` | JWT | Followers between two dates. |
| `GET /api/twitch/avatars` | JWT | Avatars (with cache and rate limit). |
| `GET /api/twitch/followings` | JWT | Channels the user follows (up to 50). |
| `GET /api/twitch/followers` | JWT | Followers of the user (up to 100). |
| `POST /api/twitch/unfollow` | JWT | Unfollow a channel (`body.login`; requires the `user:edit:follows` scope). |
| `GET /api/ahorcado/phrases` | JWT | Hangman phrases. |
| `GET /api/ahorcado/channel` | JWT | Active hangman channel. |
| `GET/POST /api/public/karaoke` | secret in the POST | Query / publish the karaoke tunnel URL. |
| `GET /karaoke/overlay` | — | 302 to the current tunnel's overlay (for OBS). |

### Socket.IO events

The handshake accepts `auth: { token }`; without a token you enter read-only
mode (public rooms). Write events (`bingo:start`, `bingo:draw`, `ships:action`,
`ahorcado:start`, `ahorcado:draw`, `roulette:announce`) require a user.

- Inbound: `joinRoom` (validates `game` and `streamer`).
- Outbound: `bingo:number`, `bingo:line`, `bingo:bingo`, `ships:update`,
  `newParticipant`, `ahorcado:started`, `ahorcado:letter`, `ahorcado:win`,
  `ahorcado:playerMiss`, `ahorcado:guessed`.
- The chat feeds the raffle (keyword) and the hangman (`!ahorcado <frase>`).

## Tests

```bat
npm test          :: vitest run (116 tests passing)
npm run test:watch
```

Suites: `raffleManager` and the `bingoEngine`/`ahorcadoEngine`/`shipsEngine`
engines (unit) and the `raffle`, `ahorcado`, `auth` and `twitch` routes
(integration with supertest) — **116 tests in 8 suites**. `src/app.js` exports
`createApp(io?)` for testing without starting the real server;
the tmi client is avoided/mocked in tests.

## Environment variables

There is no `.env.example` in the repo; these are the variables read by the
code (real names, no values):

| Variable | Usage |
|---|---|
| `PORT` | HTTP port (default 3000). |
| `JWT_SECRET` | JWT signing secret (required; the process does not start without it). |
| `TWITCH_CLIENT_ID` | Client ID of the Twitch application. |
| `TWITCH_CLIENT_SECRET` | Client Secret of the Twitch application. |
| `TWITCH_ACCESS_TOKEN` | Bot access token (chat identity `manti_tiri_ri_ti`). |
| `TWITCH_REDIRECT_URI` | Callback URI registered with Twitch (required). |
| `FRONTEND_URL` | Destination of the post-login redirect (by default the frontend on Vercel). |
| `KARAOKE_PUBLISH_SECRET` | Secret that the `POST /api/public/karaoke` must carry. |

CORS is fixed in code to `https://manti-twitch.vercel.app`
(`src/config/index.js`).

## Deployment

- Production on **Render**: `https://manti-twitch-backend.onrender.com` (this is
  how the frontend references it in `constants/api.ts`). The variables above
  must be defined on Render, including `TWITCH_REDIRECT_URI` pointing at the
  service's own callback.
- The frontend is deployed separately on Vercel; this backend does not serve
  static files.
- No Docker or CI/CD pipelines in the repo.

## Status

- Active and deployed; v1.3.0. The 116 Vitest tests (8 suites) pass.
- Raffle state, game rooms and karaoke URL are in memory: a process restart
  (e.g. a redeploy on Render) wipes everything; the karaoke republishes its URL
  as soon as it restarts.
- No CI/CD, no configured formatter and no Docker. Pending items and risks
  documented in `../MEJORAS.md`.
