# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Juego de bloques que caen, hecho en JavaScript vanilla + HTML5 Canvas. Sin dependencias, sin `package.json`, sin proceso de build, sin tests y sin linter. El README y todos los textos visibles para el usuario están en español; los textos nuevos de la interfaz también deben ir en español.

## Ejecución

Abrir `index.html` directamente en el navegador, o servir la carpeta con un servidor estático (recomendado):

```bash
python -m http.server 8000   # luego abrir http://localhost:8000
```

No hay suite de tests; los cambios se verifican jugando en el navegador.

## Arquitectura

Tres archivos: `index.html` (DOM: canvas del tablero, panel lateral, overlay), `style.css` (tema oscuro) y `game.js` (toda la lógica, cargado como script normal, no como módulo, con estado global).

Puntos clave de `game.js`:

- **Un mismo entero significa tres cosas.** El índice de tipo de una pieza (1–7) es también el valor guardado en las celdas de su matriz en `PIECES`, el valor que se escribe en `board` al fijarla y el índice en `COLORS`. `0` significa vacío. Para añadir o reordenar piezas hay que mantener `PIECES` y `COLORS` alineados, y `randomPiece()` tiene `* 7` fijo en el código.
- **El estado del juego son variables `let` a nivel de módulo** (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, `dropAccum`, `animId`, ...), todas reiniciadas en `init()`, que también es el handler del botón de reinicio.
- **Ciclo de vida de una pieza:** `spawn()` convierte `next` en `current` y llama a `endGame()` si la pieza nueva colisiona al aparecer. Al aterrizar siempre se pasa por `lockPiece()` → `merge()` → `clearLines()` → `spawn()`, ya sea por gravedad en `loop()`, por `softDrop()` o por `hardDrop()`.
- **`collide(shape, x, y)`** es la única fuente de verdad sobre qué posiciones son válidas (movimientos, rotación con wall kicks en `tryRotate`, proyección de la pieza fantasma en `ghostY`). Se permiten celdas con `y < 0` (por encima del tablero).
- **Bucle:** `requestAnimationFrame` acumula `dt` en `dropAccum` y aplica la gravedad cuando supera `dropInterval`. La pausa y el game over lo detienen con `cancelAnimationFrame(animId)`; al reanudar se reinicia llamando a `loop()` directamente.
- **Puntuación y niveles** están en `clearLines()`: `LINE_SCORES[cleared] * level`, nivel = `floor(lines / 10) + 1`, `dropInterval = max(100, 1000 - (level - 1) * 90)`. El soft drop da +1 por fila y el hard drop +2 por fila.
- **Renderizado:** el tablero completo se redibuja en cada frame (`draw()`). La vista previa de la siguiente pieza (`drawNext()`) solo se redibuja en `spawn()`. El marcador (`updateHUD()`) se actualiza tras cada pulsación de tecla y al eliminar líneas.

## Constantes acopladas

Si cambian `COLS`, `ROWS` o `BLOCK`, hay que actualizar `width`/`height` del `<canvas id="board">` en `index.html` a `COLS*BLOCK` × `ROWS*BLOCK` (actualmente 300×600). El canvas de vista previa (120×120) asume una cuadrícula de 4×4 a 30px.
