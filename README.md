# SOVEREIGN — Battle for the Crown

**Alpha v0.3** — Three-faction card battler CCG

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

---

**Feedback & Contributions:** Test the game, report balance issues, suggest mechanics!
