# SOVEREIGN — Battle for the Crown

**Alpha v0.5** — Three-faction card battler CCG

## Novedades v0.5

- **🗺️ Tablero 8×5** — 40 tiles. Fila 1 Base P1 · 2-3 territorio P1 · **4-5 MID** ·
  6-7 territorio P2 · 8 Base P2. Cada jugador tiene 3 filas propias y hay 2 filas de Mid.
- **🌍 Mid Location** — al empezar cada match sale 1 de 6 al azar. La genera el juego (no el deck),
  dura toda la partida y afecta solo las 10 casillas del Mid:

  | Location | Efecto |
  |---|---|
  | ☠️ Withered Lands | Units en Mid: −1 ATK / −1 HP |
  | ⚔️ War Grounds | Units en Mid: +2 ATK |
  | 📜 Hall of Knowledge | 1+ Unit en Mid → robas 1 carta extra |
  | 💎 Mana Wells | 2+ Units en Mid → +1 maná ese turno |
  | 🔇 Silent Grounds | Texto de carta desactivado mientras esté en Mid |
  | 🏰 Merchant's Crossing | 2+ Units en Mid → tus cartas cuestan −1 |

- **👣 MOV por coste** — 1-3 maná → MOV 1 · 4-6 → MOV 2 · 7+ → MOV 3. MOV pasa a ser
  predecible mirando el coste. Las cartas rompen la regla con **Swift** (+1 MOV):
  Ash Runner, Ember Hound, War Beast y River Stag lo tienen. Dragon Egg (0) y
  Ancient Dragon (3) llevan valor fijo.
- **🌎 Fields independientes** — cada jugador puede tener el suyo activo a la vez.
  Jugar otro reemplaza **solo el tuyo**. Ya no destruye el del rival.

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

## Notas de balance (medido con el simulador, v0.5)

Round-robin completo bot vs bot: cada par jugado por ambos lados, 80 partidas por lado.

| Mazo | Victorias | Decididas | Winrate v0.5 | Winrate v0.4 |
|------|----------:|----------:|-------------:|-------------:|
| **ONSLAUGHT** | 206 | 301 | **68.4%** | 78.0% |
| GRAVEBOUND    | 134 | 294 | 45.6% | 33.7% |
| AWAKENING     | 114 | 313 | 36.4% | 37.6% |

El tablero de 8 filas y el MOV por coste **acercaron mucho el balance**: Onslaught
baja de 78% a 68%, y Gravebound sube de 34% a 46%. La razón es directa — con MOV
derivado del coste, las Units caras de Gravebound (Grave Warden, Necromancer,
Death Titan, todas de MOV 1 antes) ahora mueven 2 y llegan a cruzar el tablero.

En el duelo directo Onslaught vs Gravebound se nota: era 75/22, ahora **59/49**.

**Sigue pendiente:** Onslaught al 68% y Awakening al 36%. Awakening no se benefició
del cambio porque ya tenía sus Units caras bien posicionadas — su problema es otro.

Para probar otro valor del Rey, abre la consola del navegador y escribe `KING_ATK=2`.

---

**Feedback & Contributions:** Test the game, report balance issues, suggest mechanics!
