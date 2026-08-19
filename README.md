# SOVEREIGN — Battle for the Crown

**Alpha v0.7** — Card battler de tres Casas, cada una con su engine

## Novedades v0.7 — Cartas ilustradas

Lions y Wolves ya no son un emoji con números: **las 33 cartas distintas de las dos Casas
tienen su lámina**, más los dos Reyes. 35 ilustraciones en total.

- **En la mano** — cada carta muestra su ilustración recortada, con el nombre y las stats
  debajo. El coste sigue en la esquina, y se pone verde cuando algo te lo abarata.
- **Mantén pulsado** (~380 ms) sobre una carta de la mano, sobre una Unit del tablero o
  sobre tu Rey → se abre **la lámina entera**, con su texto y sus stats impresas.
  Si es una Unit que está en juego, debajo salen además sus stats **actuales**
  (vida real, ATK con buffs, MOV) y su rejilla de movimiento.
- **En el tablero no cambia nada**: las Units siguen siendo el retrato compacto con barra
  de vida y ATK, que es lo que se lee de un vistazo en una casilla.
- **Dragons sigue con sus glyphs** hasta que tenga arte propio.

### Dónde vive el arte

| Carpeta | Qué es | Tamaño |
|---|---|---|
| `art/<clave>.jpg` | lámina completa, 620 px de ancho | ~125 KB · 4,4 MB total |
| `art/s/<clave>.jpg` | solo la ilustración, 200×154, para la mano | ~9 KB · 317 KB total |

Las imágenes se cargan bajo demanda (`loading="lazy"`), así que una mano de 7 cartas
son unos 60 KB. Para añadir arte a una carta nueva basta con dejar los dos JPEG con el
nombre de su clave en `DB` y añadir esa clave al conjunto `ART` dentro de `index.html`.

### Servidor local

`serve.js` levanta el juego por HTTP, que es lo que hace falta para que el icono de iOS
y el manifest funcionen (con `file://` no se aplican):

```
node serve.js     →  http://localhost:8777
```

## Novedades v0.6.1 — Identidad

- **Logo oficial** como icono de app (`icon.png` 512×512) y en la pantalla de arranque.
- **Pantalla de carga** de ~1.7 s con el logo, barra de progreso y mensajes. Se salta tocando.
  El logo va incrustado como data URI (JPEG 160 KB aplanado sobre el fondo del juego,
  4× más ligero que un PNG con alfa y sin borde visible).
- **Modo app en iOS**: pantalla completa, barra de estado oscura, nombre "SOVEREIGN".

## Novedades v0.6 — Casas y engines

Las facciones ya no son "Red / Black / Green". El color sigue siendo el sistema de maná,
pero cada color es una **Casa** con identidad, criaturas y engine propios.

| Casa | Maná | Engine |
|------|------|--------|
| 🦁 **House of Lions** | Red | DEPLOY → FORMATION → RALLY → ADVANCE → BREAKTHROUGH |
| 🐺 **House of Wolves** | Black | BURY → GRAVEYARD → DEATH → RECLAIM → PAYOFF |
| 🐉 **House of Dragons** | Green | RAMP → EGG → HATCH |

### 🦁 House of Lions — 40 cartas (24 units · 7 fast · 6 slow · 3 field)

Inspirado en los decks tipo Six Samurai: sueltos son soldados normales, juntos desbloquean efectos.

- **Formation** — una Lion tiene al menos otra Lion aliada **ortogonalmente** adyacente.
  La diagonal NO cuenta. En el tablero se marca con un aro dorado.
- **Rally** — se activa al desplegar otra Lion desde tu mano.
- **Advance** — se activa la primera vez que esa Unit entra al Mid.
- **Rey: Marching Order** 🔴1 — una Unit aliada +1 MOV este turno.

Cartas clave: Standard Bearer (aura +1 ATK a Lions adyacentes), Lion Commander (+1/+1 en
Formation), Grand Marshal (el primer Rally del turno se activa dos veces), Lionheart Titan
(en Formation su ATK no puede ser reducido), Reinforcements (despliega dentro del Mid,
rompiendo a propósito la regla de "solo desde Base").

### 🐺 House of Wolves — 40 cartas (22 units · 7 fast · 8 slow · 3 field)

Quieres que tus propias cartas lleguen al Graveyard porque muchas ganan valor allí.

- **Bury N** — manda las N cartas superiores de tu Deck al Graveyard.
- **Death** — se dispara al morir la Unit.
- **Corrupt** — un tile pierde los efectos de Field y de Mid Location hasta tu próximo turno.
- **Rey: Raise the Fallen** ⚫2 — Skeleton 1/1 en tu Base (Token, fuera de las 40).

Cartas clave: Bone Howler (si lo entierras desde el Deck, sale un Skeleton), Grave Stalker
(+1/+1 con 5+ en el Graveyard), Deathfang Alpha (+1 ATK por cada 5, máx +3), Rot Shaman
(Corrupt), Fenrir (destierra hasta 5 del Graveyard: +1/+1 por cada 2, máx +2/+2).

### 🪦 El Graveyard es una zona jugable

Los efectos que actúan desde el Graveyard se resuelven **desde ahí**: Gravecaller, Reclaim
the Fallen, Call of the Pack y Fenrir abren un selector con el contenido real del cementerio,
filtrado por lo que cada carta permite. El cementerio de cada jugador está en su esquina del
tablero con contador, y se puede abrir en cualquier momento.

### 🌍 Mid Location visible

- **Anuncio a pantalla completa** al empezar el match, con el icono grande y el efecto.
- **Etiqueta permanente** sobre la banda del Mid; se toca para releer el efecto.
- Las 10 casillas del Mid se tiñen con el color de la Location activa.

### 🎨 Visual

Units rediseñadas como retrato enmarcado: marco por dueño, barra de vida, ATK en caja
inferior izquierda, crest de Casa arriba a la izquierda, marcador de habilidad arriba a la
derecha, badge de terreno abajo a la derecha, y flechas de movimiento en la Unit seleccionada.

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

## 📱 Instalar en el iPhone (pantalla de inicio)

El icono y el modo app **solo funcionan servido por HTTP(S)**, no abriendo el archivo
directamente. Con el repo publicado (GitHub Pages o cualquier host):

1. Abre la URL en **Safari** (Chrome en iOS no instala iconos).
2. Botón **Compartir** → **Añadir a pantalla de inicio**.
3. Queda como app con el logo, a pantalla completa y sin barra de Safari.

Archivos que lo hacen posible: `icon.png` (512×512) y `manifest.webmanifest`.
Deben viajar siempre junto a `index.html`.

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

- `index.html` — el juego entero (HTML + CSS + JS)
- `art/`, `art/s/` — las 35 láminas de Lions y Wolves (completa y miniatura)
- `icon.png`, `manifest.webmanifest` — icono y modo app en iOS
- `serve.js` — servidor estático para probarlo por HTTP
- `README.md` — este archivo

Sin dependencias ni build. Se abre en el navegador; el arte va en carpeta aparte
porque incrustarlo en el HTML lo dejaría en más de 4 MB de base64.

## Pendiente

- **House of Dragons** sigue sin engine propio y sin arte — es el mazo de v0.5 con
  nombre nuevo, y se nota en el winrate (~37%).
- **Dos costes no cuadran** entre la lámina y el código, sin tocar por ahora para no
  mover el balance a ciegas: `Call of the Pack` (lámina 3, juego 5) y
  `Grave Mist` (lámina 2, juego 3).

## Notas de balance (v0.6)

400 partidas bot vs bot con las Casas nuevas, cada duelo por ambos lados:

| Duelo | Gana P1 | Gana P2 | Tablas |
|-------|--------:|--------:|-------:|
| Lions (P1) vs Wolves (P2) | 62 | 45 | 13 |
| Wolves (P1) vs Lions (P2) | 58 | 50 | 12 |
| Lions vs Dragons | 52 | 28 | 0 |
| Wolves vs Dragons | 44 | 33 | 3 |

**Lions y Wolves quedaron casi parejos** (~50% vs ~46% sumando ambos lados). El rediseño
resolvió la dominancia del rojo que arrastrábamos: antes Onslaught ganaba el 78%.

**Dragons es ahora la Casa floja** — pierde contra las dos. Es el deck que no se rediseñó:
sigue siendo el Awakening de v0.5 con nombre nuevo. Le toca su propio engine.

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
