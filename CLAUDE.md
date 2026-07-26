# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project

Arcade Vault — an online gaming platform where users play retro arcade games (canvas-based) and compete on per-game leaderboards. Estética retro CRT/neón, UI en español. Uses **Spec Driven Design** via the `/spec` and `/spec-impl` skills from `npx skills@latest add Klerith/fernando-skills`.

## Stack

- **Next.js 16.2.6** with App Router (`app/` directory) — read `node_modules/next/dist/docs/` before writing Next.js code; APIs differ from training data
- **React 19.2.4**
- **Tailwind CSS v4** (PostCSS plugin via `@tailwindcss/postcss`)
- **TypeScript**
- **Supabase** (`@supabase/ssr`, `@supabase/supabase-js`) — persistencia de `games` y `scores`
- **Resend** (`resend`) — envío del formulario de contacto
- **Prettier + ESLint** (`eslint-config-next`) — formateo y lint automáticos

No test runner is configured yet. Scripts: `npm run dev | build | start | lint | format | format:check`.

## Skills & automation

- **`/frontend-design`** — úsalo **siempre** para diseñar o rediseñar la interfaz de usuario.
- **`/spec`** — redacta un spec sección por sección en `specs/NN-<slug>.md` (estado `Borrador` por defecto).
- **`/spec-impl <NN>`** — implementa un spec **solo si su estado es `Aprobado`**; crea la rama `spec-NN-slug`, muestra el resumen y ejecuta el plan paso a paso con pausas para revisar diffs.
- **`/add-game`** (`.claude/skills/add-game/`) — genera un spec para añadir un nuevo juego canvas (componente React, play-page, fila en la tabla `games` y wiring del leaderboard). **No escribe código**, solo el `.md` del spec. Acepta una carpeta de `references/started-games/` o una descripción libre.
- **Hook `PostToolUse` (Write|Edit|MultiEdit)** → `.claude/hooks/format-and-lint.sh`: al escribir/editar cualquier archivo del proyecto, ejecuta Prettier (`--write`) y, en JS/TS, ESLint (`--fix`). No hace falta formatear a mano.
- **MCP `supabase`** (`.mcp.json`, HTTP) — inspección/consulta del proyecto Supabase remoto. Antes de cambios de esquema usa `list_tables`; para depurar, `get_logs` / `get_advisors`.

## Architecture

Uses Next.js **App Router** exclusively — no `pages/` directory.

### Rutas (`app/`)

- `layout.tsx` — root layout: fuentes Geist, `UserProvider`, `Nav`, fondo CRT/neón y footer global
- `page.tsx` — home / landing
- `about/page.tsx` — página About con formulario de contacto
- `api/contact/route.ts` — `POST` que envía el mensaje de contacto vía Resend
- `auth/page.tsx` — pantalla de autenticación
- `games/page.tsx` — biblioteca de juegos (Server Component; lee `games` de Supabase → `GamesGrid`)
- `games/[id]/page.tsx` — detalle del juego + leaderboard top 10 (Server Component)
- `games/[id]/play/page.tsx` — reproductor genérico placeholder (simulación, sin canvas real)
- `games/{asteroids,tetris,arkanoid,snake}/play/page.tsx` — reproductores reales por juego
- `hall-of-fame/` — salón de la fama con tabs por juego (`page.tsx` server + `HallOfFameClient.tsx`)

### Componentes y librerías

- `components/Nav.tsx` — navegación global
- `components/games/{Asteroids,Tetris,Arkanoid,Snake}Game.tsx` — juegos canvas (`"use client"`), cargados con `next/dynamic` (`ssr: false`) desde su play-page
- `app/context/UserContext.tsx` — `UserProvider` / `useUser` (nombre de jugador persistido en `localStorage`)
- `lib/supabase/client.ts` — `createBrowserClient` para Client Components
- `lib/supabase/server.ts` — `createServerClient` (async, usa `cookies()`) para Server Components / rutas
- `lib/supabase/types.ts` — interfaces `GameRow` y `ScoreRow`

### Patrón de un juego canvas

El componente canvas es autónomo y expone al HUD de React vía props: `paused: boolean` (el game loop lo respeta) y callbacks `onScoreChange`, `onLevelChange`, `onLivesChange`, `onGameOver(finalScore)`. El overlay GAME OVER del canvas original se elimina para que el modal de React lo reemplace; al guardar, la play-page inserta en `scores` con `createClient()` del cliente. Sigue este patrón (ver `SnakeGame` + `app/games/snake/play/page.tsx`) al añadir juegos vía `/add-game`.

### Modelo de datos (Supabase)

- **`games`** — `id` (PK, slug), `title`, `short`, `long`, `cat` (`ARCADE|PUZZLE|SHOOTER`), `cover` (clase CSS), `color` (`cyan|magenta|yellow|green`), `created_at`
- **`scores`** — `id`, `game_id` (FK), `player_name`, `score`, `user_id` (nullable), `created_at`

Las rutas `/games`, `/games/[id]` y `/hall-of-fame` consumen estas tablas dinámicamente. Un juego nuevo aparece automáticamente en todas ellas con solo insertar su fila en `games`.

### Convenciones

- Server Components por defecto; marca `"use client"` solo cuando haga falta (estado, efectos, canvas).
- Variables de entorno en `.env.local` (plantilla en `.env.template`): `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `RESEND_API_KEY`, `SUPABASE_DB_PASSWORD`.
- Specs versionados en `specs/` (`01`–`09`); juegos de partida en `references/started-games/`.
- Nuevas rutas van bajo `app/` como carpetas con `page.tsx`; UI compartida en `components/`.
