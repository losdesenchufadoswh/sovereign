# SOVEREIGN — Battle for the Crown

**Alpha v0.4** — Three-faction card battler CCG

## Novedades v0.4

- **👑 El Rey se defiende** — 3 ATK, sin HP. Golpea a quien intente entrar en su casilla:
  si la Unit queda a 0 HP, el asalto se repele. Solo entra quien sobreviva al golpe.
  Defenderse lo revela.
- **👑 El Rey se desplaza** — 1 casilla a izquierda o derecha por turno, sin salir nunca
  de su fila de Base. Toca su casilla para seleccionarlo.
- **🪦 Cementerios** — uno en la esquina de cada jugador. Toca para ver el descarte.
- **📱 Móvil** — todo entra en pantalla hasta 320px de ancho. Sin scroll lateral.

> **Balance:** `KING_ATK` es ajustable desde la consola (`KING_ATK=2`) para probar.
> A 3 el bot deja ~50% de partidas sin resolver en 60 turnos; a 2 baja a ~28%.
> Ver "Notas de balance" abajo.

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

Lotes de 120 partidas bot vs bot, Onslaught vs Gravebound, variando `KING_ATK`:

| KING_ATK | Gana P1 | Gana P2 | Sin resolver (60 turnos) |
|---------:|--------:|--------:|-------------------------:|
| 0 (v0.3) |      73 |      42 |                    5 (4%) |
| 1        |      50 |      48 |                  22 (18%) |
| 2        |      46 |      41 |                  33 (28%) |
| **3**    |  **32** |  **24** |              **64 (53%)** |
| 4        |      20 |      17 |                  83 (69%) |

Dos lecturas:

1. **El Rey defensor arregla la ventaja del que empieza.** En v0.3 el jugador 1 ganaba
   el 63% de las partidas. Con el Rey defendiéndose queda casi 50/50.
2. **A 3 de ataque cuesta mucho cerrar.** Cuántas Units de cada mazo sobreviven el golpe
   y por tanto pueden ganar la partida:

   | Mazo | Pueden cerrar | No pueden |
   |------|--------------:|----------:|
   | ONSLAUGHT  |  6 |  17 |
   | GRAVEBOUND | 12 |  10 |
   | AWAKENING  | 14 |  10 |

   Onslaught es el mazo agresivo y solo 6 de sus 23 Units pueden rematar — su plan
   entero (unidades baratas y rápidas) deja de poder ganar. Por eso sus duelos se
   estancan (46% sin resolver contra Gravebound).

Para probar otro valor, abre la consola del navegador y escribe `KING_ATK=2`.

---

**Feedback & Contributions:** Test the game, report balance issues, suggest mechanics!
