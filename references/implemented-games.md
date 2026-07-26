# Juegos implementados — Arcade Vault

Registro de los juegos que existen en la tabla `games` de Supabase y están jugables en la plataforma. Cada juego tiene su componente canvas en `components/games/`, su play-page específica en `app/games/<id>/play/` y guarda puntuaciones en la tabla `scores`.

> Datos consultados desde Supabase el 2026-07-26. Los recuentos de puntuaciones cambian con el uso.

## Resumen

| # | ID         | Título    | Categoría | Portada        | Color   | Play-page                     | Componente                              |
| - | ---------- | --------- | --------- | -------------- | ------- | ----------------------------- | --------------------------------------- |
| 1 | `asteroids`| ASTEROIDS | SHOOTER   | `cover-rocas`  | yellow  | `app/games/asteroids/play/`   | `components/games/AsteroidsGame.tsx`     |
| 2 | `tetris`   | TETRIS    | PUZZLE    | `cover-tetro`  | cyan    | `app/games/tetris/play/`      | `components/games/TetrisGame.tsx`        |
| 3 | `arkanoid` | ARKANOID  | ARCADE    | `cover-bricks` | cyan    | `app/games/arkanoid/play/`    | `components/games/ArkanoidGame.tsx`      |
| 4 | `snake`    | SNAKE     | ARCADE    | `cover-snake`  | green   | `app/games/snake/play/`       | `components/games/SnakeGame.tsx`         |

---

## 1. Asteroids

- **ID / slug:** `asteroids`
- **Categoría:** SHOOTER
- **Portada (CSS):** `cover-rocas` · **Color:** yellow
- **Corto:** Pulveriza rocas en gravedad cero.
- **Largo:** Tu nave triangular flota en vacío absoluto. Dispara y rota para dividir rocas en fragmentos cada vez más pequeños. Supera niveles y acumula puntos antes de que los asteroides te alcancen.
- **Alta en BD:** 2026-07-24
- **Puntuaciones registradas:** 0 · **Mejor score:** 0
- **Spec:** `specs/05-asteroids-game.md`

## 2. Tetris

- **ID / slug:** `tetris`
- **Categoría:** PUZZLE
- **Portada (CSS):** `cover-tetro` · **Color:** cyan
- **Corto:** Apila piezas y borra líneas antes de que el tablero se llene.
- **Largo:** Siete tipos de piezas caen sin parar. Rota y desliza para completar líneas horizontales y hacerlas desaparecer. Cada nivel acelera la caída y multiplica el puntaje. Sobrevive el mayor tiempo posible.
- **Alta en BD:** 2026-07-25
- **Puntuaciones registradas:** 1 · **Mejor score:** 1.798
- **Spec:** `specs/07-tetris-game.md`

## 3. Arkanoid

- **ID / slug:** `arkanoid`
- **Categoría:** ARCADE
- **Portada (CSS):** `cover-bricks` · **Color:** cyan
- **Corto:** Rompe todos los bloques antes de perder tus 3 vidas.
- **Largo:** Controla la paleta y rebota la pelota para destruir todos los bloques. Cinco niveles con patrones distintos y velocidad creciente ponen a prueba tus reflejos. Completa el nivel 5 sin agotar tus vidas para ganar.
- **Alta en BD:** 2026-07-26
- **Puntuaciones registradas:** 0 · **Mejor score:** 0
- **Spec:** `specs/08-arkanoid-game.md`

## 4. Snake

- **ID / slug:** `snake`
- **Categoría:** ARCADE
- **Portada (CSS):** `cover-snake` · **Color:** green
- **Corto:** Come frutas, crece y no te muerdas la cola.
- **Largo:** Guía a la serpiente por el tablero comiendo frutas que aparecen aleatoriamente. Cada fruta que comes hace crecer tu cuerpo y sube tu puntuación. La partida termina si chocas contra una pared o contra ti mismo.
- **Alta en BD:** 2026-07-26
- **Puntuaciones registradas:** 0 · **Mejor score:** 0
- **Spec:** `specs/09-snake-game.md`
