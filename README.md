# manti-twitch-backend

> 🇬🇧 [English](README.en.md) · 🇪🇸 Español

[![Node.js >=20](https://img.shields.io/badge/Node.js-%3E%3D20-339933)](https://nodejs.org)
[![Vitest](https://img.shields.io/badge/Vitest-4-729517)](https://vitest.dev)
[![Render](https://img.shields.io/badge/Render-desplegado-46E3B7)](https://manti-twitch-backend.onrender.com)

Backend del bot de Twitch "manti-twitch": API HTTP + tiempo real (Socket.IO) que
sirve al frontend web/mobile (Expo) y se conecta al chat de Twitch vía IRC
(tmi.js). Gestiona la autenticación OAuth de Twitch con JWT, sorteos con
participantes del chat y los juegos en vivo (ruleta, barcos, bingo y ahorcado),
además de utilidades de datos de canal (suscriptores, chatters, seguidores,
avatares) y de un pequeño servicio público de karaoke para OBS.

## Características

- **Autenticación Twitch OAuth** con JWT HS256 de 30 días: `GET /auth/twitch`
  redirige a Twitch, el callback firma el JWT y lo entrega mediante un **código
  de un solo uso** (`POST /auth/exchange`, TTL 60 s), nunca en la query string.
  `POST /auth/refresh` renueva el token de forma deslizante. El `state` del OAuth
  viaja en cookie HttpOnly `SameSite=Lax`.
- **Sorteo con el chat (`/api/raffle`)**: el streamer inicia un sorteo con
  palabra clave; tmi.js escucha el canal, apunta participantes y envía eventos
  por socket. Soporta multiplicadores de suscripciones y regalos, caché de subs
  (con refresco de token) y anuncio del ganador en el chat
  (`roulette:announce`).
- **Juegos en tiempo real vía Socket.IO** (`src/sockets/gameHandler.js`):
  ruleta (`bingo:start`/`bingo:draw`), barcos (`ships:action`), bingo con
  marcador línea/bingo y ahorcado (`ahorcado:start`/`ahorcado:draw`) con frases
  propias del canal, fallos por jugador, modo solo subs y adivinar la frase
  desde el chat con `!ahorcado <frase>`.
- **Twitch API** (`/api/twitch`): suscriptores actuales e históricos, chatters,
  seguidores por rango de fechas, avatares, y followings/followers del propio
  usuario con `unfollow` (con caché y rate limit).
- **Karaoke público para OBS**: el servidor de karaoke local publica su URL de
  túnel Cloudflare (`POST /api/public/karaoke` con secreto) y el streamer usa
  siempre `GET /karaoke/overlay`, que redirige al túnel vigente.
- **Seguridad**: helmet, CORS restringido al frontend de Vercel, `trust proxy`,
  rate limit de 30 peticiones/minuto en `/auth`, verificación de JWT (solo
  HS256) en rutas y en el handshake de socket; las salas de escritura exigen
  usuario autenticado y los nombres de canal se validan con regex.
- **Estado en memoria**: sorteos, salas de juego y la URL de karaoke viven en
  memoria (sin base de datos); se pierden al reiniciar el proceso.

## Stack

- Node.js (CommonJS) + Express 5
- Socket.IO 4 (tiempo real con el frontend)
- tmi.js (chat de Twitch por IRC)
- jsonwebtoken (JWT HS256), helmet, express-rate-limit, cors, axios, dotenv
- Vitest + supertest (pruebas)

## Estructura

```
manti-twitch-backend/
├── src/
│   ├── server.js              arranque: HTTP + Socket.IO + tmi + sockets de juego
│   ├── app.js                 createApp(io): Express, helmet, CORS, rate limit, rutas
│   ├── config/index.js        variables de entorno y URLs
│   ├── middleware/verifyToken.js  middleware JWT para rutas
│   ├── routes/
│   │   ├── auth.js            OAuth Twitch, exchange y refresh de JWT
│   │   ├── raffle.js          start / stop / pick-winner del sorteo
│   │   ├── twitch.js          subs, chatters, followers, avatars
│   │   ├── ahorcado.js        frases y canal del ahorcado
│   │   └── publicKaraoke.js   URL pública de karaoke para OBS
│   ├── controllers/           lógica de cada ruta
│   ├── services/
│   │   ├── tmiClient.js       conexión al chat, participantes y `!ahorcado`
│   │   ├── raffleManager.js   estado del sorteo (singleton en memoria)
│   │   ├── shipsManager.js    salas y estado del juego de barcos (en memoria)
│   │   └── twitchAPI.js       cliente de la API de Twitch + paginación
│   ├── sockets/gameHandler.js eventos Socket.IO de los juegos y auth de socket
│   └── utils/                 motores de barcos, bingo y ahorcado (frases, letras)
├── tests/
│   ├── unit/                  raffleManager, bingoEngine, ahorcadoEngine, shipsEngine
│   └── integration/routes/    raffle, ahorcado, auth y twitch con supertest
├── vitest.config.js
└── package.json
```

## Requisitos

- Node.js con npm.
- Aplicación de Twitch registrada (Client ID, Client Secret y un token de acceso
  del bot, por ejemplo con `chat:read` / `channel:moderation` según uso).
- Una base URL pública para el callback de OAuth (en producción, Render).

## Puesta en marcha

```bat
npm install
```

Variables necesarias en un fichero `.env` (ver sección siguiente). El proceso
**no arranca sin `JWT_SECRET`** (sale con error fatal).

```bat
:: Desarrollo (nodemon)
npm run dev

:: Producción
npm start
```

El servidor escucha en el puerto `PORT` (3000 por defecto). La raíz responde con
un OK simple; la API real empieza en `/auth` y `/api/*`.

### Endpoints HTTP

| Método y ruta | Auth | Descripción |
|---|---|---|
| `GET /auth/twitch` | — | Redirige al OAuth de Twitch (scopes de chatters, subs y seguidores). |
| `GET /auth/twitch/callback` | — | Intercambia el code, firma el JWT y redirige al frontend con un código de un solo uso. |
| `POST /auth/exchange` | — | Canjea ese código por el JWT. |
| `POST /auth/refresh` | body con token | Renueva el JWT (refresh deslizante). |
| `POST /api/raffle/start` | JWT | Arranca el sorteo (keyword, juego, canal, multiplicadores). |
| `POST /api/raffle/stop` | JWT | Detiene el sorteo. |
| `POST /api/raffle/pick-winner` | JWT | Elige ganador con el sistema de puntos. |
| `POST /api/twitch/subs` | JWT | Suscriptores actuales del canal. |
| `GET /api/twitch/subs-history` | JWT | Histórico de subs por fechas y tipo. |
| `GET /api/twitch/chatters` | JWT | Lista de chatters del canal. |
| `POST /api/twitch/followers-between-dates` | JWT | Seguidores entre dos fechas. |
| `GET /api/twitch/avatars` | JWT | Avatares (con caché y rate limit). |
| `GET /api/twitch/followings` | JWT | Canales que sigue el usuario (hasta 50). |
| `GET /api/twitch/followers` | JWT | Seguidores del usuario (hasta 100). |
| `POST /api/twitch/unfollow` | JWT | Deja de seguir un canal (`body.login`; exige scope `user:edit:follows`). |
| `GET /api/ahorcado/phrases` | JWT | Frases del ahorcado. |
| `GET /api/ahorcado/channel` | JWT | Canal activo del ahorcado. |
| `GET/POST /api/public/karaoke` | secreto en el POST | Consulta / publica la URL del túnel de karaoke. |
| `GET /karaoke/overlay` | — | 302 al overlay del túnel vigente (para OBS). |

### Eventos Socket.IO

El handshake admite `auth: { token }`; sin token se entra en modo lectura (salas
públicas). Los eventos de escritura (`bingo:start`, `bingo:draw`, `ships:action`,
`ahorcado:start`, `ahorcado:draw`, `roulette:announce`) requieren usuario.

- Entrada: `joinRoom` (valida `game` y `streamer`).
- Salida: `bingo:number`, `bingo:line`, `bingo:bingo`, `ships:update`,
  `newParticipant`, `ahorcado:started`, `ahorcado:letter`, `ahorcado:win`,
  `ahorcado:playerMiss`, `ahorcado:guessed`.
- El chat alimenta el sorteo (palabra clave) y el ahorcado (`!ahorcado <frase>`).

## Tests

```bat
npm test          :: vitest run (116 pruebas en marcha)
npm run test:watch
```

Suites: `raffleManager` y motores `bingoEngine`/`ahorcadoEngine`/`shipsEngine`
(unit) y rutas `raffle`, `ahorcado`, `auth` y `twitch` (integración con
supertest) — **116 pruebas en 8 suites**. `src/app.js` exporta
`createApp(io?)` para testificar sin levantar el servidor
real; el cliente tmi se evita/mokea en pruebas.

## Variables de entorno

No hay `.env.example` en el repo; estas son las variables que lee el código
(nombres reales, sin valores):

| Variable | Uso |
|---|---|
| `PORT` | Puerto HTTP (por defecto 3000). |
| `JWT_SECRET` | Secreto de firma del JWT (obligatoria; el proceso no arranca sin ella). |
| `TWITCH_CLIENT_ID` | Client ID de la aplicación de Twitch. |
| `TWITCH_CLIENT_SECRET` | Client Secret de la aplicación de Twitch. |
| `TWITCH_ACCESS_TOKEN` | Token de acceso del bot (identidad de chat `manti_tiri_ri_ti`). |
| `TWITCH_REDIRECT_URI` | URI de callback registrada en Twitch (obligatoria). |
| `FRONTEND_URL` | Destino del redirect post-login (por defecto el frontend en Vercel). |
| `KARAOKE_PUBLISH_SECRET` | Secreto que debe llevar el `POST /api/public/karaoke`. |

CORS está fijado en código a `https://manti-twitch.vercel.app`
(`src/config/index.js`).

## Despliegue

- Producción en **Render**: `https://manti-twitch-backend.onrender.com` (así lo
  referencia el frontend en `constants/api.ts`). En Render deben estar definidas
  las variables anteriores, incluida `TWITCH_REDIRECT_URI` apuntando al callback
  del propio servicio.
- El frontend se despliega aparte en Vercel; este backend no sirve estáticos.
- Sin Docker ni pipelines de CI/CD en el repo.

## Estado

- Activo y desplegado; v1.3.0. Las 116 pruebas de Vitest (8 suites) pasan.
- Estado de sorteos, salas de juego y URL de karaoke en memoria: un reinicio del
  proceso (p. ej. redeploy en Render) lo borra todo; el karaoke vuelve a
  publicar su URL en cuanto se reinicia.
- Sin CI/CD, sin formateador configurado ni Docker. Pendientes y riesgos
  documentados en `../MEJORAS.md`.
