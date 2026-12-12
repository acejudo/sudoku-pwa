# Sudoku: contexto del proyecto

Sudoku clásico 9×9 en cuatro niveles (Gatito, Gato, Gato listo, Gato sabio) que se diferencian en los huecos y el razonamiento necesario, pensado para una niña de 6 años muy espabilada que nunca ha completado un sudoku. Proyecto personal **sin anuncios, sin dependencias y sin paso de compilación**. Se publica en GitHub Pages y se instala como PWA. Los nombres de los niveles siguen los de parejas-pwa.

## Principios (no romperlos)

- **Simple**: HTML + CSS + JS plano en un único `index.html`. Sin frameworks, sin npm, sin bundler.
- **Táctil primero**: móvil, vertical, una sola pantalla sin scroll, áreas táctiles de 44 px.
- **Funciona solo**: `index.html` funciona aunque se abra sin el resto de archivos. El resto sirve para la PWA y la fuente.
- **Sin anuncios, analítica ni peticiones a terceros.**
- Textos de la interfaz en **español**.
- **Sin pistas** (decisión del usuario: "si no, le dará siempre y no aprenderá"). Tampoco notas ni resaltar números iguales, por ahora.
- Por defecto: deshacer, mascota y sonido activados; "Marcar repetidos" desactivado (solo afecta a Gato listo y Gato sabio).
- **Sudokus deterministas**: el nº n de cada nivel es el mismo en cualquier dispositivo (`mulberry32` con semilla nivel+n).

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Todo el juego: CSP, estilos, marcado y lógica. Al final del script registra el service worker. |
| `baloo2-latin.woff2`, `OFL-Baloo2.txt` | Fuente Baloo 2 alojada (títulos, números, botón grande) y su licencia. |
| `sw.js` | Service worker: caché para jugar sin conexión. Constante `CACHE` con la versión. |
| `manifest.webmanifest` | Manifiesto PWA. |
| `icon.svg`, `icon-192.png`, `icon-512.png` | Iconos (un 4×4 estilizado: un 9×9 no se lee a 192 px). Los PNG se generan desde el SVG con `scripts/iconos.mjs` de la skill `juego-web-pwa`. |
| `herramientas/actualizar-csp.mjs` | Recalcula la CSP de `index.html`. |
| `herramientas/preparar-publicacion.mjs` | Antes de publicar: LF, CSP, `FILES` y subida de `CACHE` si hace falta. |
| `.gitattributes`, `.gitignore` | LF obligatorio (hashes de la CSP) y archivos locales ignorados. |

**Antes de publicar: `node herramientas/preparar-publicacion.mjs`** (sube `CACHE` en `sw.js` solo si hace falta; no editarla a mano). Si se añade un archivo, inclúyelo en `FILES`. La instalación usa `cache: 'reload'`; no quitarlo. Al activarse borra solo las cachés con su prefijo `sudoku-`: el almacén de cachés lo comparten todos los juegos de `usuario.github.io`.

## Seguridad: Content-Security-Policy por hash

- **Después de cualquier cambio en el `<script>` o el `<style>`: `node herramientas/actualizar-csp.mjs`** (y `--comprobar` antes de un commit). Si no, el juego sale en blanco.
- Solo un `<script>` y un `<style>` en línea. Nada de `onclick=`, `style="…"` ni HTML como texto: `createElement`, `textContent` y `el.style` / `style.setProperty`.
- Saltos de línea LF siempre.
- Lo que se carga de `localStorage` se valida en `check()` y se reconstruye (lo comparten todas las páginas de `usuario.github.io`).
- Todo lo que cambie `S` empieza con `if(busy)return;`.
- Live Server: su recarga automática queda bloqueada por la CSP; recargar a mano.

## Estructura de `index.html`

- **Marcado**: cabecera (título, nº de sudoku, gato, Deshacer/Reiniciar/Ajustes), fila `.levels` con los 4 niveles, `main` con `#bwrap > #board` y `#pad` (teclado de números + borrar), tarjetas `#win` y `#set`.
- **constantes**: `LV` (nombre, `tag` fácil/normal…, tamaño `N`, cuadrado `bw`×`bh`, `mode` de razonamiento y `holes(n)`, huecos según el nº de sudoku).
- **reglas** (puras): `mulberry32`, `geo(L)` (unidades: N filas, N columnas, N cuadrados; `kind` 0/1/2; `cu[i]`), `mask`, `logic(g,G,mode)` (¿se resuelve solo con ese razonamiento?), `fill` (solución al azar con vuelta atrás), `puzzle(l,n)` (con caché `PZ`), `conflicts`, `unitDone`.
- **estado y guardado**: `S = {lvl, games[4], done[4], opts}`; cada partida `{n, vals, hist, fin, t}`. `vals` solo guarda lo que pone el jugador (los dados salen de `puzzle()`); `hist` son pares `[casilla, valor anterior]` (máx. 300); `fin` evita contar dos veces un sudoku resuelto. Cada nivel conserva su partida al cambiar de nivel. `check()` regenera el sudoku para comprobar que no se ha escrito encima de un número dado.
- **dibujo**: `build()` crea casillas y teclado una vez por sudoku (`built`); `render()` solo cambia texto y clases (`g` dado, `h` fila/columna/cuadrado de la elegida, `sel`, `bad` repetido) para no cortar las animaciones `pop`/`fl`. `layout()` calcula `--s` (lado de casilla) para que quepa en `#bwrap`, con tope por nivel.
- **interacción**: `select` → `input(d)` (tocar el mismo número lo quita; 0 = borrar) → `react()` con prioridad: resuelto > lleno con repetidos > repetido (si se marca) > fila/columna/cuadrado completo > "¡Solo queda uno!" > "¡Ya vas por la mitad!" (≥12 huecos) > ánimo. `finish()` → `win()`. Teclado de ordenador: números, borrar y flechas.
- **tiempo** (`tick`, `fmtTime`), **victoria**, **ajustes**, **mascota** (frases en `PH`), **sonido** (`sndNote`: cada número su nota pentatónica), **arranque**.

## Probar

- Local: Live Server o abrir `index.html`. El service worker solo se registra en https.
- Caso más apretado: cualquier nivel (todos 9×9) a 360×640: casillas de 34 px, teclado en dos filas, sin scroll.
- Partida completa en headless: la solución del sudoku nº n se obtiene en Node copiando las funciones de reglas (el script del juego está en un bloque y no las expone).
- Generador: unos 3 ms por sudoku en Gato sabio (54 huecos); todos los niveles llegan a sus huecos salvo algún caso suelto de 54.

## Despliegue

Repositorio `sudoku-pwa` en GitHub, Pages desde `main` en la raíz: `https://acejudo.github.io/sudoku-pwa/`.

## Decisiones tomadas

- Todo con números, también en Gatito (el usuario descartó dibujos).
- **Todo 9×9** (2026-12-12): el 4×4 resultó demasiado fácil; el usuario prefirió el sudoku original con más o menos números. `geo()`/`layout()` siguen admitiendo otros tamaños.
- **Dificultad por razonamiento**, no solo por huecos: se vacían casillas mientras `logic()` lo siga resolviendo con el modo del nivel. Gatito (`mode 0`): cada casilla es la única vacía de su fila, columna o cuadrado; con esto no se pasa de ~20 huecos, así que va de 12 (nº 1) a 20. Gato (`mode 1`): además, número que solo cabe en un sitio de su fila/columna/cuadrado (lo más natural para un niño); 26→38. Gato listo (`mode 2`): además, casilla donde solo cabe un número; 40→48. Gato sabio (`mode 2`): 50→54 (por encima de ~55 casi nunca se llega con esta lógica). Si `logic()` resuelve, la solución es única.
- **Repetidos en rojo**: en Gatito y Gato siempre, y el gato explica dónde ("¡Uy! Ya hay un 4 en esta fila"); en Gato listo y Gato sabio solo con "Marcar repetidos". Con el tablero lleno se marcan siempre.
- "Fila/columna/cuadrado completo" solo mira dentro de esa unidad, para no delatar repetidos en los niveles sin marcas.
- Primer sudoku del Gatito (nada resuelto aún): el gato guía ("Toca una casilla vacía" → "Ahora toca un número de abajo").
- Tras 5, 10… resueltos en un nivel sin haber probado el siguiente, la tarjeta de victoria propone subir.
- **Tiempo**: no hay reloj a la vista (no meter prisa); el tiempo jugado sale solo en la tarjeta de victoria (`fmtTime`: "8 s", "4 min 12 s", "1 h 3 min"). Se guarda en `games[l].t` (ms) y lo suma `tick()` en cada `pointerdown`/`keydown` (máx. 5 min entre toques); se pausa con la app oculta (`visibilitychange`). Reiniciar lo pone a cero. Partidas guardadas sin `t` lo ocultan.
- El bocadillo del gato puede ocupar dos líneas; `fit()` limita su ancho al sitio que queda a la derecha.

## Ideas pendientes

- Notas (lápiz) para Gato listo y Gato sabio.
- Resaltar números iguales al tocar uno.
- Estrellas por sudoku (sin errores, sin deshacer…).
- Pistas limitadas (p. ej., una por sudoku) si más adelante se quiere.
