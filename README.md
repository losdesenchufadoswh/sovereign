# SOVEREIGN — Battle for the Crown

**Alpha v0.4** — Three-faction card battler CCG

## Novedades v0.4

- **👑 El Rey ataca** — 3 ATK y **sin HP**. No aguanta nada: si una Unit enemiga llega a su
  casilla, pierdes en el acto. Pero por turno puede **atacar** a una Unit enemiga adyacente
  (3 de daño) sin abandonar su casilla — mata sin ocupar el tile del muerto. Atacar lo revela.
- **👑 El Rey se desplaza** — 1 casilla a izquierda o derecha por turno, sin salir nunca
  de su fila de Base. Atacar y moverse son independientes: puede hacer las dos en el mismo turno.
- **🪦 Cementerios** — uno en la esquina de cada jugador. Toca para ver el descarte.
- **📱 Móvil** — todo entra en pantalla hasta 320px de ancho. Sin scroll lateral.

> `KING_ATK` es ajustable desde la consola del navegador (`KING_ATK=2`) para balancear.

## Quick Start

1. Abre `index.html` en tu navegador (Chrome/Safari/Firefox)
2. Elige modo (humano vs bot, humano vs humano, bot vs bot)
3. Selecciona facción para cada jugador
4. ¡A jugar!

## Game Rules

**Victory:** Move a Unit onto opponent's King tile.

**Mechanics:**
- Free movement (1 move per unit per turn, costs MOV to move distance)
- Mana ramp: burn 1 card/turn → +1 permanent mana of that color
- Terrain: Mountain (blocks ground), River (costs 2 MOV to enter)
- **Dragon Egg:** Hatch 3 counter → 8/10/3 Flying Ancient Dragon
- **Fields:** One active field per player; new ones destroy opponent's
- **Mana Token:** Player 2 has it (one-time use, +1 universal mana)

## Three Factions

🔴 **ONSLAUGHT (Red)** — Aggro, extra movement, Burning Lands field
- Cards: Ash Runner, Infernal Charger, Flame Berserker, Final Assault
- King: War March (+1 MOV)

⚫ **GRAVEBOUND (Black)** — Sacrifice, tokens, Decay field
- Cards: Necromancer, Death Titan, Skeleton spawns, Soul Tax
- King: Raise the Fallen (spawn Skeleton)

🟢 **AWAKENING (Green)** — Healing, River Stag, Dragon Egg, Living Earth
- Cards: Dragon Egg, Worldroot Titan, River Stag (river cost -1)
- King: Renewal (heal 2)

## Features

- **Hotseat mode** for 2 players on same device (each sees own King hidden)
- **Bot AI** with threat evaluation, positioning, spell priority
- **Batch simulation** — run 200 bot matches to analyze balance
- **Responsive UI** — works on mobile, tablet, desktop
- **Full game log** — every action tracked and displayed

## For Testing

- **Bot vs Bot:** Simulates for balance testing
- **Human vs Bot:** Play against AI at SPEED (520ms)
- **Human vs Human:** Hotseat on same device

## File Structure

- `index.html` — Complete game (HTML + CSS + JS in one file)
- `README.md` — This file

No dependencies, no build step. Just open in browser.

## Notas de balance (medido con el simulador, v0.4)

Round-robin completo bot vs bot: cada par jugado por ambos lados, 80 partidas por lado.

| Mazo | Victorias | Partidas decididas | Winrate |
|------|----------:|-------------------:|--------:|
| **ONSLAUGHT**  | 231 | 296 | **78.0%** |
| AWAKENING      | 114 | 303 | 37.6% |
| GRAVEBOUND     |  94 | 279 | 33.7% |

**Onslaught está sobrecargado.** Gana ~78% contra cualquiera, y lo hace juegue de
primero o de segundo — no es ventaja de turno:

| Duelo | Gana P1 | Gana P2 |
|-------|--------:|--------:|
| Onslaught (P1) vs Gravebound (P2) | 75 | 22 |
| Gravebound (P1) vs Onslaught (P2) | 26 | 71 |

Onslaught gana en las dos direcciones. El orden de turno en cambio está sano: el
espejo Awakening vs Awakening da **55 / 50**, así que el 🪙 Mana Token compensa bien
al segundo jugador.

Efecto del ataque del Rey sobre la duración (Onslaught vs Gravebound, 120 partidas):

| KING_ATK | Sin resolver a 60 turnos | Turno medio |
|---------:|-------------------------:|------------:|
| 0        |                    2 (2%) | 17.3 |
| 2        |                  15 (13%) | 17.9 |
| **3**    |              **17 (14%)** | 17.1 |
| 4        |                  23 (19%) | 17.7 |

El Rey atacante frena algo el remate pero no estanca la partida. A 3 está bien.

Para probar otro valor, abre la consola del navegador y escribe `KING_ATK=2`.

---

**Feedback & Contributions:** Test the game, report balance issues, suggest mechanics!
