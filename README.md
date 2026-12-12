# Sudoku

Sudoku clásico 9×9 en cuatro niveles: del Gatito, con casi todos los números puestos, al Gato sabio, y un gato que te anima. Sin anuncios. Se instala como app (PWA) y funciona sin conexión.

Juega en: https://acejudo.github.io/sudoku-pwa/

## Cómo se juega

Siempre es el sudoku clásico de 9×9. Toca una casilla vacía y luego un número. En cada fila, en cada columna y en cada cuadrado tiene que estar cada número una sola vez.

| Nivel | Huecos | Cómo se piensa |
|---|---|---|
| Gatito | 12 → 20 | Cada casilla es la única que falta en su fila, columna o cuadrado |
| Gato | 26 → 38 | Además: «¿dónde puede ir el 5 en este cuadrado?» |
| Gato listo | 40 → 48 | Además: «¿qué número cabe en esta casilla?» |
| Gato sabio | 50 → 54 | Lo mismo, con muchos menos números de ayuda |

Cada nivel tiene sudokus numerados (el nº 1, el nº 2…) que son iguales en todos los dispositivos y van poniéndose un poco más difíciles.

## Instalar en el móvil

- **iPhone / iPad**: abre la página en Safari → Compartir → Añadir a pantalla de inicio.
- **Android**: abre la página en Chrome → ⋮ → Instalar app.

## Detalles

- El progreso se guarda en el navegador. No hay anuncios, analítica ni peticiones a terceros.
- Fuente: [Baloo 2](https://fonts.google.com/specimen/Baloo+2) (SIL Open Font License, ver `OFL-Baloo2.txt`), alojada en el propio repositorio.

## Actualizar

Antes de cada publicación ejecuta `node herramientas/preparar-publicacion.mjs`: recalcula la Content-Security-Policy (que autoriza el script y el CSS de `index.html` por hash) y sube la versión de `CACHE` en `sw.js` para que los móviles descarguen la nueva versión. Mientras desarrollas, tras cambiar el script o el CSS basta con `node herramientas/actualizar-csp.mjs`.
